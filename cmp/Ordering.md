# Overview

> `cmp` package
> 
> from 2.x version

An Ordering is the result of a comparison between two values.

NOTE: Constructor is private, you cannot call this instance with new keyword.

## Example

```ts

(1).compare(2) === Ordering.Less;
(2).compare(2) === Ordering.Equal;
(3).compare(2) === Ordering.Greater;
```
