# Caffeine/PRIF FAQ

## PRIF Questions
 
### Why don't the PRIF RMA procedures (`prif_put`, `prif_get`, etc) take team arguments?

Fortran has a rich syntax for image selectors that are used in coindexed access. In the fully general case of a coarray with corank > 1, the image selector includes a list of cosubscripts, and can also include zero or more of a team selector (`TEAM=` or `TEAM_NUMBER=`), a notify variable (`NOTIFY=`), or even a stat argument (`STAT=`):

<img width="783" height="391" alt="image" src="https://github.com/user-attachments/assets/2226cec1-d489-45f0-be3d-8913cbcea22f" />

The PRIF RMA put routines include `_notify` variants to handle the notify variable (`NOTIFY=`), because it affects the communication semantics of the coindexed put.  However all the handling of cosubscripts has been factored out of the PRIF RMA subroutines, which only accept an image number relative to the initial team. That image number should be obtained through separate calls to PRIF (usually `prif_initial_team_index`).

<img width="1095" height="213" alt="image" src="https://github.com/user-attachments/assets/b3a51d28-8725-42b9-8933-72e87b76ab15" />

To understand why, first it's important to understand that a cosubscript is not an image number. In general cosubscripts are multi-dimensional and a coarray descriptor may have any arbitrary cobounds (where in particular, the colbounds need not be equal to 1). 

Before any coindexed access can be performed at runtime, the list of cosubscripts must be translated into the corresponding image number in the initial team. The provided cosubscripts must first be interpreted relative to the cobounds in the coarray descriptor, to compute a scalar 1-based image offset. Next, that image offset must be interpreted relative to the correct team, which is either provided explicitly in the image selector (`TEAM=` or `TEAM_NUMBER=`) or otherwise the current team, in order to identify the image number in the initial team for use in communication. This process can entail non-trivial computational overheads. If the prif RMA routines accepted cosubscript and team arguments, then those overheads would be inextricably baked into every coindexed access. 

PRIF encapsulates the conversion of cosubscripts into initial team image index as a separate PRIF call, which enables some compiler optimization of the translation overheads. For example, the compiler could identify repeated use of the same arguments to the coindexed expression and perform the translation once, potentially amortizing the translation overhead across many coindexed accesses. In some cases it may even be possible for a sufficiently powerful analysis to optimize the image translation overheads away entirely (notably for the important special case of corank==1 when the analysis can also statically determine the selected team is the initial team).

### Isn't `prif_num_images()` redundant with `prif_num_images_with_team()`? Why provide both?

This is a deliberate design choice arising from the fact the Fortran standard contains some redundancies.
`prif_num_images()` is technically redundant with `prif_num_images_with_team(prif_get_team())` or `prif_num_images_with_team_number(-1)`, in the analogous way that `NUM_IMAGES()` is technically redundant with `NUM_IMAGES(GET_TEAM())` or `NUM_IMAGES(-1)`.

We felt it was more important to mirror the form of the Fortran intrinsics than to try to remove the minor redundancy, at least where there was little cost to doing so.

There is similar redundancy in every Fortran intrinsic with an optional `TEAM` argument and every PRIF call with a dummy argument declared as:
```
type(prif_team_type), intent(in), optional :: team
```
because omitting the team is technically redundant with passing `prif_get_team()` (aka `GET_TEAM()`, the current team).

Again, the idea was to mirror the Fortran language forms in order to help minimize the translation effort, anywhere there was no good reason to diverge. Also in this case it potentially means one fewer PRIF library crossing at the call point, which potentially helps to reduce runtime overheads for the translated code.

### What is the use case for `prif_alias_{create,destroy}`

These are needed whenever the user invokes a language feature that requires remapping the cobounds of an existing coarray. 

This can optionally happen in a `CHANGE TEAM` construct, if the user included a _coarray-association-list_ in the `CHANGE TEAM` invocation. However not every `CHANGE TEAM` needs this. 

It may also be needed when invoking a procedure with a coarray dummy argument that specifies different cobounds. See F23 15.5.2.9 "Coarray dummy variables":

<img src="https://github.com/user-attachments/assets/5dd9c83f-3083-46fe-aae6-f9c6f5e1d9c4" width="50%"/>

`alias_lcobounds` and `alias_ucobounds` determine the cobounds for the returned `alias_handle`. The alias is not bound to any particular team, although of course later indexing into the alias using `prif_image_index()` will be relative to some team.

### How does one create the coarray for `prif_critical`?

Basically the coarray should be allocated by the initial team using a call analogous to:

```fortran
prif_allocate_coarray(lcobounds=[1], ucobounds=[num_images()], size_in_bytes=sizeof(prif_critical_type) ) 
```

The compiler is free to either create one `prif_critical_type` coarray per `CRITICAL` construct, or take the simpler approach of having exactly one `prif_critical_type` coarray for the whole program and conflating all the `CRITICAL` constructs together (which oversynchronizes, but is still a valid implementation). I'd suggest the latter approach for simplicity in your initial implementation, especially since `CRITICAL` is not a heavily used feature.

### What is the deal with `prif_critical_type`?

<img width="1079" height="381" alt="image" src="https://github.com/user-attachments/assets/1f94d33a-7aa9-4dfb-af3b-bbf53ed4e412" />


PRIF requires the compiler to allocate (at least one) coarray that is appropriately sized for `prif_critical_type` (conservatively, 64-bytes of zero-initialized memory), and pass it to the `prif_(end_)critical` calls:

<img width="1163" height="573" alt="Image" src="https://github.com/user-attachments/assets/994065dc-04bc-4a0b-a439-1c9fb3cc69fd" />

The `critical_coarray` basically serves as a "handle" for the syntactic location of the `CRITICAL` construct (think of it roughly like a mutex, although dynamically allocated and managed through a pointer). The compiler can choose to have one such `critical_coarray` per `CRITICAL` construct in the program, or one `critical_coarray` that conflates all the `CRITICAL` constructs in the program, or anything in between (e.g. one per program unit containing a `CRITICAL` construct); the main requirement is that any given `CRITICAL` construct always passes the same `critical_coarray`. There's no specific requirement on the scope or attributes of this coarray (that's a static property and the library is fully runtime). However because `critical_coarray` must be allocated collectively over the initial team, it makes the most sense to treat it as a `save` coarray and use that same machinery to ensure it's allocated at startup.

The contents of the `prif_critical_type` representation are entirely opaque to the compiler while compiling user code (it's private to the PRIF library implementation), and (unlike some other PRIF types) there is no Fortran-level intrinsic type corresponding to `prif_critical_type`. The PRIF module does declare a `prif::prif_critical_type`, but that might be not visible during compilation of user code. The compiler only ever handles this type at a level of indirection through a `prif_coarray_handle`.

### What is the use case for the `cdata` argument to `prif_co_reduce`?

The short answer is that if your code generation has no need for context information, then you can simply pass a null pointer for `cdata`.

The `cdata`argument is entirely for your own use (as the compiler writer and client of PRIF), and the contents are entirely up to you. The `prif_co_reduce` call accepts `cdata` which is an arbitrary 64-bit value that is entirely opaque to the PRIF library. The PRIF library is the one that later invokes the `operation_wrapper` callback while computing the reduction, and the PRIF library will pass the same `cdata` value back to your generated code as the fourth argument to that `operation_wrapper` invocation when the corresponding reduction operation callback needs to be invoked. The value is associated with a particular image's current invocation of `prif_co_reduce`. So for example if you needed to pass a pointer to a compiler-generated stack frame closure or other metadata from the code around the user's call to `CO_REDUCE` into the code which marshals the invocation of the user-provided operation callback, you could pass that pointer in the `cdata` argument. The second example in the `prif_co_reduce` section of the PRIF 0.5 specification shows how that could be used to support a user-provided operation over a (non-interoperable) derived type with length type parameters.

As another example, if the user-provided operation is known to be an interoperable procedure (or the compilers knows it can safely create a usable procedure pointer to it with a 64-bit representation), then you could pass that pointer in the `cdata` argument and invoke it from within the generated operation_wrapper.

### Why did PRIF 0.5 add `prif_co_{min,max}_character` and modify other collective subroutine procedures?

The short answer is "We made these changes to ensure PRIF can be portably implemented for any Fortran-compliant compiler". We encountered problems in practice when attempting to implement `prif_co_{min,max}` as specified in PRIF 0.4 for character arguments with LLVM flang.

The Fortran-level `CO_MIN` and `CO_MAX` are required to accept arguments of any integer, real, or character type (_including_ any non-interoperable type kind variants). It's worth noting that the actual computational requirements are rather different for value comparison operations between numerical types (which always have a static width, usually 1..8 bytes) and alphabetical comparison between character strings (which can have arbitrary dynamic length).

In PRIF 0.4 we conflated all these argument types together in a single PRIF entry point with a `type(*)` dummy argument, and also included non-interoperable inputs. The main problem with this approach is that Fortran provides no guaranteed portable way for a callee (the PRIF library implementation) to disambiguate the exact underlying type and type parameters (i.e. character string length) once it's been conflated into a `type(*)` dummy argument. This problem becomes even worse if the input is a non-interoperable numerical or non-interoperable character type.

PRIF 0.5 solves this problem via two changes:

1. Constrain argument type for argument `a` to `prif_co_{min,max,sum}` to only accept interoperable types. Compilers are not required to provide non-interoperable numerical or character types, but if they do then `prif_co_reduce` can be called to support any reductions invoked on those. Given the element storage size and `CFI_type_t` code (from a CFI descriptor), this is enough for the PRIF implementation to uniquely disambiguate a matching interoperable numerical type.
2. Statically separate character typed inputs into `prif_co_max_character` and `prif_co_min_character` entry points. This makes it easy for the PRIF implementation of `co_{min,max}` to disambiguate when it's asked to perform alphabetic character comparisons on dynamic-length strings, and should ensure it can correctly infer the character length type parameter by inspecting the CFI descriptor.

PRIF 0.5 also overhauled the interface to `prif_co_reduce`. The problems with the old interface are discussed in [section III-G of our LLVM-HPC paper](https://doi.org/10.25344/S4N017). In a nutshell, the user-provided reduction callback function in general can accept non-interoperable types and might not be `bind(C)`. For both reasons, the user-provided callback cannot be safely/portably invoked from C code in a type-erased manner based on a `type(*)` dummy argument, it must be invoked from Fortran code with properly concretely typed actual arguments. The PRIF interface deliberately omits detailed Fortran-level type information, and the PRIF implementation cannot generate Fortran caller code with argument types matching user-defined derived types, thus the compiler must take on that responsibility.  The new `operation_wrapper` argument ensures the call to the user-provided function is made from Fortran with properly matching concrete actual argument types. We realize this complicates the calling convention for `prif_co_reduce`, but we felt it was important to ensure PRIF implementations can strictly adhere to the Fortran standard.

With these interface changes in place, we believe the C interop features in the Fortran standard guarantee sufficient information so that the PRIF collective subroutines can be portably implemented for any compliant compiler.

### Why does `prif_allocate_coarray`in PRIF 0.7 take final_func as `type(c_funptr)` instead of an optional procedure pointer?

This was basically a design mistake in PRIF revisions through 0.7. PRIF revision 0.8 has overhauled this interface and corrected the mistake.

### Why are there separate dummy arguments for `errmsg` and `errmsg_alloc`?

This is to handle a feature added in Fortran 2023 : 
> A deferred-length allocatable _errmsg-variable_ is allocated by the processor to the length of the explanatory message.

The `errmsg` argument to PRIF procedures handles the case where the user set `ERRMSG=nonallocatable_string` where the PRIF library just fills in the error message. The `errmsg_alloc` argument handles the case where the user set `ERRMSG=allocatable_string`, and the library needs to allocate space for the character string and then fill it in. It's not possible to declare a Fortran interface that handles both cases with a single INTENT(OUT) argument.

