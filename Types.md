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





