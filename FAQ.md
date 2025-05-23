# Caffeine/PRIF FAQ

## PRIF Questions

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

### What is the use case for the `cdata` argument to `prif_co_reduce`?

The short answer is that if your code generation has no need for context information, then you can simply pass a null pointer for `cdata`.

The `cdata`argument is entirely for your own use (as the compiler writer and client of PRIF), and the contents are entirely up to you. The `prif_co_reduce` call accepts `cdata` which is an arbitrary 64-bit value that is entirely opaque to the PRIF library. The PRIF library is the one that later invokes the `operation_wrapper` callback while computing the reduction, and the PRIF library will pass the same `cdata` value back to your generated code as the fourth argument to that `operation_wrapper` invocation when the corresponding reduction operation callback needs to be invoked. The value is associated with a particular image's current invocation of `prif_co_reduce`. So for example if you needed to pass a pointer to a compiler-generated stack frame closure or other metadata from the code around the user's call to `CO_REDUCE` into the code which marshals the invocation of the user-provided operation callback, you could pass that pointer in the `cdata` argument. The second example in the `prif_co_reduce` section of the PRIF 0.5 specification shows how that could be used to support a user-provided operation over a (non-interoperable) derived type with length type parameters.

As another example, if the user-provided operation is known to be an interoperable procedure (or the compilers knows it can safely create a usable procedure pointer to it with a 64-bit representation), then you could pass that pointer in the `cdata` argument and invoke it from within the generated operation_wrapper.