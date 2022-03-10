Coarray Memory Allocation
=========================

The compiler is responsible for 
* Allocating any nonallocatable coarrays upon program initiation
* Deallocating any allocatable, local coarrays upon exiting a procedure or `block` construct

Behaviors required for coarray memory allocations
-------------------------------------------------
* Symmetric and asymmetric shared objects
* We will provide the memory segment and the allocator adheres to the provided bounds

Capabilities we will have to build
----------------------------------
* We need the ability to implicitly free objects at `end team` statements.

