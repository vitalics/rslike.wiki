# Overview

> `cmp` package
> 
> from 2.x version

Typescript type for equality comparisons.

`x.equals(y)` can also be written `x == y`, and `x.notEquals(y)` can be written `x != y`. We use the easier-to-read infix notation in the remainder of this documentation.

This type allows for partial equality, for types that do not have a full equivalence relation. For example, in floating point numbers `NaN != NaN`, so floating point types implement `PartialEq` but not `Eq`. Formally speaking, when `Rhs == Self`, this type corresponds to a partial equivalence relation.

Implementations must ensure that `equals` and `notEquals` are consistent with each other:

`a != b` if and only if `!(a == b)`.
The equality relation == must satisfy the following conditions (for all a, b, c of type A, B, C):

- **Symmetric**: if A: `PartialEq<B>` and B: `PartialEq<A>`, then `a == b` implies `b == a`; and

- **Transitive**: if A: `PartialEq<B>` and B: `PartialEq<C>` and A: `PartialEq<C>`, then `a == b` and `b == c` implies `a == c`.

**Note** that the B: `PartialEq<A>` (symmetric) and A: `PartialEq<C>` (transitive) implies are not forced to exist, but these requirements apply whenever they do exist.

## How can I implement `PartialEq`?

``` ts

class Book implements Eq<Book> {
  isbn: number,
  partialEquals(other: Book):boolean {
    return this.isbn == other.isbn;
  }
  notEquals(other: Book){
    return !this.partialEq(other);
  }
}
```
