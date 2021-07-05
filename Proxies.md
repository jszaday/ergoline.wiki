Any instantiable user-level type with a constructor tagged with `@entry` can be _proxified_ and used as a chare-type. Note, once instantiated, proxy-types can also be cast to proxified abstract base types (see [fib.erg](https://github.com/jszaday/ergoline/blob/main/examples/fib.erg)). Proxies provide access to all of their base's (accessible) `@entry` methods.

Types can be proxified using a suffix starting with `@`, these are listed below:
* `@` or `@chare` — Enables instantiating a class as a singleton chare. (`@` may be deprecated moving forward.)
* `@array[1-6]d` — Enables instantiating a class as a chare-array, e.g., `foo@array1d`.
* `@[node?]group` — Enables instantiating a class as a chare-group or chare-nodegroup.

Collectives have designated suffixes for their sections and elements, formed with the `{@}` and `[@]` prefix, respectively. For example, `foo[@]array1d` corresponds to an element of a `foo@array1d` collective.

Within `@entry` methods, proxified classes can access their "self proxy" using `self@`, `self[@]`, or `self{@}`; the latter two are context-sensitive. Looking forward, a major goal is to provide additional syntactic support for handling this context sensitivity. For example, enabling users to specify constraints on `@entry` methods, selectively enabling them for certain types of chare-collectives (e.g., `@entry def bar()` of `foo` may only be accessed through `@array1d` proxies).