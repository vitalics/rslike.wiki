# Cmp Utilities

## maxBy

Returns the maximum of two values with respect to the specified comparison function.

Returns the second argument if the comparison determines them more or equal.

### Throws

[`UndefinedBehaviorError`](../std/UndefinedBehaviorError.md) - if compare argument is not a function or function not returns Ordering instance or number.

```ts
maxBy(-2, 1,(x,y) => x-y > 0 ? Ordering.Greater : Ordering.Less) // 1
maxBy(-2, 1,(x,y) => x-y) // 1
```

## minBy

Returns the minimum of two values with respect to the specified comparison function.

Returns the first argument if the comparison determines them less or equal.

### Throws

[`UndefinedBehaviorError`](../std/UndefinedBehaviorError.md) - if compare argument is not a function or funciton not returns `Ordering` instance or number.

```ts

minBy(-2, 1,(x,y) => x-y > 0 ? Ordering.Less : Ordering.Greater) // -2
minBy(-2, 1,(x,y) => x-y) // -2
minBy(2, 1,() => 1) // 2
```

## isOrd

Returns does incoming argument is a implements `Ord` type

## isPartialOrd

Returns does incoming argument is a implements `PartialOrd` type

## isEquals

Returns does incoming argument is a implements `Eq` type

## isPartialEquals

Returns does incoming argument is a implements `PartialEq` type
