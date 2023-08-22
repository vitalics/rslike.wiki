# Overview

> `cmp` package
>
> from 2.x version

Type for equality comparisons which are equivalence relations.

This means, that in addition to `a == b` and `a != b` being strict inverses, the equality must be (for all a, b and c):

reflexive: `a == a`;
symmetric: `a == b` implies `b == a`; and
transitive: `a == b` and `b == c` implies `a == c`.
This property cannot be checked by the compiler, and therefore `Eq` implies [`PartialEq`](./PartialEq.md), and has `equality` extra method.

## Example

specify that your type implements `Eq`.

``` ts
enum BookFormat { Paperback, Hardback, Ebook }
class Book implements Eq {
    public isbn: number;
    public format: BookFormat;
    equals(other:Book) {
      return this.isbn == other.isbn
    }
}
```
