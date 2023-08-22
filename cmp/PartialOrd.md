# Overview

> `cmp` package
> 
> from 2.x version

Typescript type for types that form a partial order.

The `lt`, `le`, `gt`, and `ge` methods of this type cannot be called using the `<`, `<=`, `>`, and `>=` operators.

The methods of this type must be consistent with each other and with those of `PartialEq`. The following conditions must hold:

- `a == b` if and only if `partialCompare(a, b) == Some(Equal)`.
- `a < b` if and only if `partialCompare(a, b) == Some(Less)`
- `a > b` if and only if `partialCompare(a, b) == Some(Greater)`
- `a <= b` if and only if `a < b || a == b`
- `a >= b` if and only if `a > b || a == b`
- `a != b` if and only if `!(a == b)`.
Conditions 2–5 above are ensured by the default implementation. Condition 6 is already ensured by PartialEq.

If `Ord` is also implemented for this and `T`, it must also be consistent with `partialCompare` (see the documentation of that type for the exact requirements). It’s easy to accidentally make them disagree by deriving some of the traits and manually implementing others.

The comparison must satisfy, for all a, b and c:

- **transitivity**: `a < b` and `b < c` implies `a < c`. The same must hold for both `==` and `>`.
duality: `a < b` if and only if `b > a`.

## Corollaries

The following corollaries follow from the above requirements:

- **irreflexivity** of `<` and `>`: `!(a < a)`, `!(a > a)`
- **transitivity** of `>`: if `a > b` and `b > c` then `a > c`
- **duality** of `partialCompare`: `partialCompare(a, b) == partialCompare(b, a).map((ord) => ord.reverse())`

## Example

``` ts
class Person implements PartialOrd {
  id: number;
  name: string;
  height: number;

  partialCompare(other: unknown){
    return Some(this.compare(other))
  }
}

```
