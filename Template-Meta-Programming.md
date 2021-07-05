Ergoline features a full suite of template meta-programming features enabling it to manipulate types in sophisticated ways.

# Relational Constraints

Ergoline borrows Scala's upper-bound (`<:`) and lower-bound (`>:`) operators.

    class birds_only<A <: bird> { ... }

    trait bird { ... }

    class duck with bird { ... }

    class squid ...

    ...

    birds_only<squid> // WILL FAIL
    birds_only<duck>  // OK!

# Where-Clauses
Like C# and Swift, Ergoline has a `where` keyword for selectively enabling specializables depending on a specialization's type parameters. This functionality closely relates to C++'s `std::enable_if`.

# Constants
Like C++, Ergoline can also use "facades" to represent constants as types. For example, a class may have an `int` as one of its type parameters.

    class foo<N : int> where N > 0 { ... }
 
    foo<0> // WILL FAIL
    foo<1> // OK!

# Tuple Multiplication
Ergoline can form tuple types using the `.*` operator, for example `(int) .* 3` corresponds to `(int, int, int)`.
