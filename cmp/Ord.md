# Overview

> `cmp` package
> 
> from 2.x version

Typescript type for types that form a total order.

Implementations must be consistent with the

[`PartialOrd`](./PartialOrd.md) implementation, and ensure `max`, `min`, and `clamp` are consistent with compare:

- `partialCompare(a, b) == Some(compare(a, b))`.
- `max(a, b) == maxBy(a, b, compare)` (ensured by the default implementation).
- `min(a, b) == minBy(a, b, compare)` (ensured by the default implementation). For `a.clamp(min, max)`, see the method docs (ensured by the default implementation). 

It’s easy to accidentally make `compare` and `partialCompare` disagree by deriving some of the types and manually implementing others.

## Example

``` ts
import {type Ord} from '@rslike/cmp';

class MyArr<number> implements Ord<number>{
  compare(other:number) {
    return new Ordering(this.currentIndex - other);
  }
}
```
