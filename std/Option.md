# Overview

> std package
>
> from 1.x version

Type `Option` represents an optional value: every `Option` is either `Some` and contains a value, or `None`, and does not. `Option` have a number of uses:

- Initial values
- Return values for functions that are not defined over their entire input range (partial functions)
- Return value for otherwise reporting simple errors, where `None` is returned on error
- `Optional` struct fields
- `Optional` function arguments
- Nullish(null or undefined) value.
- Swapping things out of difficult situations
- Options are commonly paired with pattern matching to query the presence of a value and take action, always accounting for the `None` case.

## Functions

### Some(T)

represents Some value

### None

Represents nullish(`null` or `undefiend`) value

## Static members

### Some

represents Some value

### None

Represents nullish(`null` or `undefiend`) value

## Methods

### expect

Returns the contained `Some` value, consuming the self value.

```typescript

const x = Some("value");
x.expect("fruits are healthy") === "value"; // true

const y: Option<string> = None();
y.expect("fruits are healthy"); // throws with `fruits are healthy`
```

### unwrap

Returns the contained `Some` value, consuming the self value.

Because this function may throws, its use is generally discouraged. Instead, prefer to use pattern matching and handle the None case explicitly, or call `unwrapOr`, `unwrapOrElse`, or `unwrapOrDefault`.

Throws an error when value is `None`

``` typescript
const x = Some("air");
x.unwrap() === "air";

const x: Option<string> = None();
x.unwrap() // fails
```

### unwrapOr

Returns the contained `Some` value or a provided default.

```typescript
const x = Some("air");
x.unwrapOr("another") === "air";

const x: Option<string> = None();
x.unwrapOr("another") === 'another'
```

### unwrapOrElse

Returns the contained Some value or computes it from a closure.

``` typescript

const k = 10;
Some(4).unwrapOrElse(() => 2 * k) === 4
None().unwrapOrElse(() => 2 * k) === 20
```

### map

Maps an `Option<T>` to `Option<U>` by applying a function to a contained value (if `Some`) or returns None (if `None`).

``` typescript
const maybeSomeString = Some("Hello, World!");
const maybeSomeLen = maybeSomeString.map(s => s.length);
maybeSomeLen === Some(13));

const x: Option<string> = None();
x.map(s => s.length) === None();
```

### mapOr

Returns the provided default result (if `none`), or applies a function to the contained value (if any).

Arguments passed to mapOr are eagerly evaluated; if you are passing the result of a function call, it is recommended to use `mapOrElse`, which is lazily evaluated.

``` typescript

const x = Some("foo");
x.mapOr(42, v => v.length) === 3;

const x: Option<string> = None();
x.mapOr(42, v => v.len()) === 42;
```

### mapOrElse

Computes a default function result (if `none`), or applies a different function to the contained value (if any).

``` typescript
const k = 21;

const x = Some("foo");
x.mapOrElse(() => 2 * k, v => v.length) === 3;

const x: Option<string> = None();
x.mapOrElse(() => 2 * k, v => v.length) === 42;
```

### okOr

Transforms the `Option<T>` into a `Result<T, E>`, mapping `Some(v)` to `Ok(v)` and `None` to `Err(err)`.

Arguments passed to `okOr` are eagerly evaluated; if you are passing the result of a function call, it is recommended to use `okOrElse`, which is lazily evaluated.

``` typescript
const x = Some("foo");
String(x.okOr(0)) === String(Ok("foo"));

const y: Option<string> = None();
y.okOr(0) === Err(0);
```

### okOrElse

Transforms the `Option<T>` into a `Result<T, E>`, mapping `Some(v)` to `Ok(v)` and None to `Err(err())`.

``` typescript
const x = Some("foo");
console.assert(x.okOrElse(() => 0) === Ok("foo"));

let y: Option<string> = None();
console.assert(y.okOrElse(() => 0) === Err(0));
```

### and

Returns `None` if the option is `None`, otherwise returns `optb`.

Arguments passed to and are eagerly evaluated; if you are passing the result of a function call, it is recommended to use `andThen`, which is lazily evaluated.

``` typescript
const x = Some(2);
const y: Option<string> = None();
console.assert(x.and(y) === None());
// another example
let x: Option<number> = None();
let y = Some("foo");
console.assert(x.and(y) === None());
// another example
let x = Some(2);
let y = Some("foo");
console.assert(x.and(y) === Some("foo"));
// another example
let x: Option<number> = None();
let y: Option<string> = None();
console.assert(x.and(y) === None());
```

### andThen

Returns `None` if the option is `None`, otherwise calls f with the wrapped value and returns the result.

Some languages call this operation flatmap.

``` typescript
function toString(x: number): Option<string> {
 return Some(String(x));
}
console.assert(Some(2).andThen(toString) === Some(2.toString()));
console.assert(None().andThen(toString) === None());
```

### filter

Returns `None` if the option is `None`, otherwise calls predicate with the wrapped value and returns:

`Some(t)` if predicate returns true (where t is the wrapped value), an
`None` if predicate returns false

``` typescript
function isEven(n: number): boolean {
 return n % 2 == 0
}
console.assert(None().filter(isEven) === None());
console.assert(Some(3).filter(isEven) === None());
console.assert(Some(4).filter(isEven) === Some(4));
```

### xor

Returns `Some` if exactly one of self, `optb` is `Some`, otherwise returns `None`.

### insert

Inserts value into the option, then returns a mutable reference to it.

If the option already contains a value, the old value is dropped.

See also `getOrInsert`, which doesn’t update the value if the option already contains `Some`.

``` typescript
const opt = None();
const val = opt.insert(1);
console.assert(val === 1);
console.assert(opt.unwrap() === 1);
// another example
const val = opt.insert(2);
console.assert(val === 2);
```

### replace

Replaces the actual value in the option by the value given in parameter, returning the old value if present, leaving a `Some` in its place without deinitializing either one.

``` ts
const x = Some(2);
const old = x.replace(5);
console.assert(x === Some(5));
console.assert(old === Some(2));
// another example
const x = None();
const old = x.replace(3);
console.assert(x === Some(3));
console.assert(old === None());
```

### zip

Zips self with another `Option`.

If self is `Some(s)` and other is `Some(o)`, this method returns `Some((s, o))`. Otherwise, `None` is returned.

``` ts
const x = Some(1);
const y = Some("hi");
const z = None<number>();

x.zip(y) === Some((1, "hi"));
x.zip(z) === None();
```

### zipWith

Zips self and another `Option` with function `f`.

If self is `Some(s)` and other is `Some(o)`, this method returns `Some(f(s, o))`. Otherwise, `None` is returned.

``` ts
class Point {
  constructor (readonly x: number, readonly y: number){}
  static create(x:number, y: number){
    return new Point(x,y);
  }
}
const x = Some(17.5);
const y = Some(42.7);

x.zipWith(y, Point.create) === Some({ x: 17.5, y: 42.7 })
```

### unzip

Unzips an option containing a tuple of two options.

If self is `Some((a, b))` this method returns `(Some(a), Some(b))`. Otherwise, `(None, None)` is returned.

``` ts
const x = Some([1, "hi"]);
const y = None<[number, number]>();
console.assert(x.unzip() === [Some(1), Some("hi")]);
console.assert(y.unzip() === [None(), None()]);
```

### flatten

Converts from `Option<Option<T>>` to `Option<T>`.

``` ts
const x: Option<Option<number>> = Some(Some(6));
Some(6) === x.flatten();

const x: Option<Option<number>> = Some(None());
None() === x.flatten();

const x: Option<Option<number>> = None();
None() === x.flatten()
```

### isSome

Returns `true` if the option is a `Some` value.

``` ts
const x: Option<number> = Some(2);
x.isSome() === true // true

const x: Option<number> = None();
x.isSome() === false // true
```

### isNone

Returns true if the option is a `None` value.

### isSomeAnd

Returns `true` if the option is a `Some` and the value inside of it matches a predicate.

``` ts
const x: Option<number> = Some(2);
x.isSomeAnd(x => x > 1) === true // true

const x: Option<number> = Some(0);
x.isSomeAnd(x => x > 1 ) === false // true

const x: Option<number> = None();
x.isSomeAnd(x => x > 1 ) === false // true
```

### getOrInsert

Inserts value into the option if it is `None`, then returns a mutable reference to the contained value.

See also `insert`, which updates the value even if the option already contains `Some`.

``` ts
const x = None<number>();
const y = x.getOrInsert(7);

y === 7 // true
```

### getOrInsertWith

Inserts a value computed from `f` into the option if it is `None`, then returns the contained value.

``` ts
const x = None<number>();
const y = x.getOrInsertWith(() => 5);

y === 5 // true
```

### or

Returns the `Option` if it contains a value, otherwise returns `optb`. Arguments passed to or are eagerly evaluated; if you are passing the result of a function call, it is recommended to use `orElse`, which is lazily evaluated.

``` ts
const x = Some(2);
const y = None();
console.assert(x.or(y) === Some(2));
// another example
const x = None();
const y = Some(100);
console.assert(x.or(y) === Some(100));
// another example
let x = Some(2)
let y = Some(100)
console.assert(x.or(y) === Some(2));
// another example
const x: Option<number> = None();
const y = None();
console.assert(x.or(y) === None());
```

### orElse

Returns the `Option` if it contains a value, otherwise calls `f` and returns the result.

``` ts
function nobody(): Option<string> { return None() }
function vikings(): Option<string> { return Some("vikings") }

Some("barbarians").orElse(vikings) === Some("barbarians"); // true
None().orElse(vikings) === Some("vikings"); // true
None().orElse(nobody) === None(); // true
```

### Boolean Operators

These methods treat the `Option` as a boolean value, where `Some` acts like true and `None` acts like false. There are two categories of these methods: ones that take an `Option` as input, and ones that take a function as input (to be lazily evaluated).

The `and`, `or`, and `xor` methods take another Option as input and produce an `Option` as output. Only the and method can produce an `Option<U>` value having a different inner type U than `Option<T>`.

| method | self    | input     | output  |
|--------|---------|-----------|---------|
| and    | None    | (ignored) | None    |
| and    | Some(x) | None      | None    |
| and    | Some(x) | Some(y)   | Some(y) |
| or     | None    | None      | None    |
| or     | None    | Some(y)   | Some(y) |
| or     | Some(x) | (ignored) | Some(x) |
| xor    | None    | None      | None    |
| xor    | None    | Some(y)   | Some(y) |
| xor    | Some    | None      | Some(x) |
| xor    | Some(x) | Some(y)   | None    |

The `andThen` and `orElse` methods take a function as input and only evaluate the function when they need to produce a new value. Only the `andThen` method can produce an `Option<U>` value having a different inner type `U` then `Option<T>`.

| method    | self    | function input | function result | output  |
|-----------|---------|----------------|-----------------|---------|
| `andThen` | None    | (not provided) | (not evaluated) | None    |
| `andThen` | Some(x) | x              | None            | None    |
| `andThen` | Some(x) | x              | Some(y)         | Some(y) |
| `orElse`  | None    | (not provided) | None            | None    |
| `orElse`  | None    | (not provided) | Some(y)         | Some(y) |
| `orElse`  | Some(x) | (not provided) | (not evaluated) | Some(x) |

This is an example of using methods like `andThen` and or in a pipeline of method calls. Early stages of the pipeline pass failure values (`None`) through unchanged, and continue processing on success values (`Some`). Toward the end, or substitutes an error message if it receives `None`.
