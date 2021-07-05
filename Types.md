## All Kinds of Types
Ergoline has three kinds of concrete (instantiable) types, those being:

1. _Structs_ — Classes whose instances are passed by value (by default).
2. _Classes_ — Classes whose instances are passed by reference (by default).
3. _Objects_ — Classes with a singleton instance (one-per-PE).

Furthermore, it has two kinds of abstract types:

1. _Traits_ — May have abstract or concrete methods but cannot have fields. Classes may implement from multiple traits.
2. _Abstract Classes_ — Does not impose restrictions on members, but classes may only extend one abstract class.

All these types are _specializable_ and can be made generic.

Note, certain types (currently) exist in "gray areas" and receive additional language support, those being:
* _Tuples_ — Effectively generic structs with designated syntax.
* _Lambdas_ — Effectively generic classes with designated syntax.
* _Proxies_ — Effectively generic structs with auto-generated methods and designated syntax.

Looking forward, we strive to make these language features more generic, and enable user-types to utilize them as well.

## Native Types
Users may generate wrappers for C/C++ structs/classes into Ergoline as native types via the `@system` annotation (see `libs/ergoline` for examples).

## On Variables and Function Parameters
All variables of reference types are smart pointers to heap-allocated memory; users need not be concerned with memory management. Arguments passed between non-entry methods are passed by modifiable reference; Ergoline has no notion of "const". Arguments of entry methods always have copy semantics. Threads may only communicate with other threads via entry methods or atomic variables, precluding data races.

## On Pupp'ing
Ergoline automatically generates `pup` methods for its object-types, pup'ing all contained fields (and calling the pup'pers of parent classes). This behavior may not always be desired, so users are encouraged to use the `@transient` annotation to exclude fields from auto-pup'ing or, with discretion, manually specify their own `pup` functions.


