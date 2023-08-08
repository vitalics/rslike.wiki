`Result<T, E>` is the type used for returning and propagating errors. It is an enum with the variants, `Ok(T)`, representing success and containing a value, and `Err(E)`, representing error and containing an error value.

## Functions

### Ok(T)

Represents success with `T` value.

### Err(E)

Represents fail with some error inside.

## Static members

### bind

Bind function and return a new callable function.

function result will be mapped into `Result<T,E>`

``` ts
const fn = (a: number) => a + 2;
const newFn = Result.bind(fn);

const res = newFn(1);
res.unwrap() // 3
newFn(10).unwrap() // 12

const thrower = () => {throw new Error('shit happens :)')};
const func = Result.bind(thrower);
func().isErr() // true
const err = func().unwrapErr();
console.log(err) // {message: 'shit happens :)'}
err instanceof Error // true

// async example
const asyncFn = () => Promise.resolve(123);
const fn = Result.bind(asyncFn);

const r = await fn();

r.isOk() // true
r.unwrap() // 123
```

### Ok

Represents success

### Err

Represents error

## Methods

### expect

Returns the contained `Ok` value, consuming the self value.

Because this function may throws, its use is generally discouraged. Call `unwrapOr`, `unwrapOrElse`.

Panics if the value is an `Err`, with a message including the passed message, and the content of the `Err`.

``` ts
const x: Result<number, string> = Err("emergency failure");
x.expect("Testing expect"); // `Testing expect`, cause: emergency failure
```

### unwrap

Returns the contained `Ok` value, consuming the self value.

Because this function may throws, its use is generally discouraged. Instead, call `unwrapOr`, `unwrapOrElse`.

``` ts
const x: Result<number, string> = Ok(2);
x.unwrap() === 2;
```

### unwrapOr

eturns the contained `Ok` value or a provided default.

Arguments passed to `unwrapOr` are eagerly evaluated; if you are passing the result of a function call, it is recommended to use `unwrapOrElse`, which is lazily evaluated.

``` ts
const fallback = 2;
const x = Ok(9);
x.unwrapOr(fallback) === 9; // true

cosnt x: Result<number, string> = Err("error");
x.unwrapOr(fallback) === fallback; // true
```

### isOk

Returns `true` if the result is `Ok`.

``` ts

const x: Result<number, string> = Ok(-3);
x.isOk() // true
// another example
let x: Result<number, string> = Err("Some error message");
x.isOk() // false
```

### isOkAnd

Returns `true` if the result is `Ok` and the value inside of it matches a predicate.

``` ts

const x: Result<number, string> = Ok(2);
console.assert(x.isOkAnd(x => x > 1) === true);
// another example
const x: Result<number, string> = Ok(0);
console.assert(x.isOkAnd(x => x > 1) === false);
// another example
const x: Result<number, string> = Err("hey");
console.assert(x.isOkAnd(x => x > 1) === false);
```

### isErr

Returns `true` if the result is `Err`.

``` ts

const x: Result<number, string> = Ok(-3);
console.assert(x.isErr() === false);
// another example
const x: Result<number, string> = Err("Some error message");
console.assert(x.isErr() === true);
```

### isErrAnd

Returns `true` if the result is `Err` and the value inside of it matches a predicate.

``` ts
const x: Result<number, Error> = Err(new Error("not found"));
x.isErrAnd(e => e.message === 'not found') // true;
// another example
const x: Result<number, Error> = Err(new Error('permission denied'));
x.isErrAnd(x => x.name === 'TypeError') // false
// another example
const x: Result<number, Error> = Ok(123);
x.isErrAnd(e => e.name == 'Error'); // false
```

### ok

Converts self into an `Option<T>`, consuming self, and discarding the error, if any.

``` ts

const x: Result<number, string> = Ok(2);
x.ok() === Some(2); // true
// another example
const x: Result<number, string> = Err("Nothing here");
x.ok() === None(); // true
```

### err

Converts self into an `Option<E>`, consuming self, and discarding the success value, if any.

``` ts
const x: Result<number, string> = Ok(2);
x.err() === None(); // true

const x: Result<number, string> = Err("Nothing here");
x.err() === Some("Nothing here"); // true
```

### map

Maps a `Result<T, E>` to `Result<U, E>` by applying a function to a contained Ok value, leaving an `Err` value untouched.

This function can be used to compose the results of two functions.

``` ts
const x = Ok(1);
x.map(v => v * 2) === Ok(2) // true
```

### mapOr

Returns the provided default (if `Err`), or applies a function to the contained value (if `Ok`),

Arguments passed to `mapOr` are eagerly evaluated; if you are passing the result of a function call, it is recommended to use `mapOrElse`, which is lazily evaluated.

``` ts
const x: Result<string, string> = Ok("foo");
x.mapOr(42, v => v.length) // result is 3
// another example
const x: Result<number, string> = Err("bar");
x.mapOr(42, v => v.length) // 42
```

### mapOrElse

Maps a `Result<T, E>` to `U` by applying fallback function default to a contained `Err` value, or function `f` to a contained `Ok` value.

This function can be used to unpack a successful result while handling an error.

``` ts
let k = 21;

const x: Result<string, string> = Ok("foo");
x.mapOrElse(err => k * 2, v => v.length); // 3

const y : Result<string, string> = Err("bar");
y.mapOrElse(e => k * 2, v => v.length) // 42
```

### mapErr

Maps a `Result<T, E>` to `Result<T, F>` by applying a function to a contained Err value, leaving an `Ok` value untouched.

This function can be used to pass through a successful result while handling an error.

``` ts
const stringify = (x: number) => `error code: ${x}`

const x: Result<number, number> = Ok(2);
x.mapErr(stringify) === Ok(2) // true

const y: Result<number, number> = Err(13);
y.mapErr(stringify) === Err("error code: 13");
```

### expectErr

Returns the contained `Err` value, consuming the self value.

``` ts

const x: Result<number, string> = Ok(10);
x.expectErr("Testing expectErr"); // throws `Testing expectErr; cause: 10`
```

### unwrapErr

Returns the contained `Err` value, consuming the self value.

``` ts

const x: Result<number, string> = Err("emergency failure");
x.unwrapErr() === "emergency failure";
```

### unwrapOrElse

Returns the contained `Ok` value or computes it from a closure.

``` ts

const count = (x: string) => x.length;

Ok(2).unwrapOrElse(count) === 2 // true
Err("foo").unwrapOrElse(count) === 3; // true
```

### and

Returns res if the result is Ok, otherwise returns the Err value of self.

Arguments passed to and are eagerly evaluated; if you are passing the result of a function call, it is recommended to use andThen, which is lazily evaluated.

``` ts

const x: Result<number, string> = Ok(2);
const y: Result<string, string> = Err("late error");
x.and(y) === Err("late error"); // true
// another example
const x: Result<number, string> = Err("early error");
const y: Result<string, string> = Ok("foo");
x.and(y) === Err("early error"); // true
// another example
const x: Result<number, string> = Err("not a 2");
const y: Result<string, string> = Err("late error");
x.and(y) === Err("not a 2"); // true
// another example
const x: Result<number, string> = Ok(2);
const y: Result<string, string> = Ok("different result type");
x.and(y) === Ok("different result type"); // true
```

### andThen

Calls op if the result is `Ok`, otherwise returns the `Err` value of self.

This function can be used for control flow based on `Result` values.

``` ts

const sqThenToString = (x: number) => {
    return Ok(x * x).map(sq => sq.toString())
}

Ok(2).andThen(sqThenToString) === Ok(4.toString())); // true
Err("not a number").andThen(sqThenToString) === Err("not a number"); // true
```

### or

Returns res if the result is Err, otherwise returns the Ok value of self.

Arguments passed to or are eagerly evaluated; if you are passing the result of a function call, it is recommended to use orElse, which is lazily evaluated.

``` ts

const x: Result<number, string> = Ok(2);
const y: Result<number, string> = Err("late error");
x.or(y) === Ok(2); // true
// another example
const x: Result<number, string> = Err("early error");
const y: Result<number, string> = Ok(2);
x.or(y) === Ok(2); // true
// another example
const x: Result<number, string> = Err("not a 2");
const y: Result<number, string> = Err("late error");
x.or(y) === Err("late error"); // true
// another example
const x: Result<number, string> = Ok(2);
const y: Result<number, string> = Ok(100);
x.or(y) === Ok(2); // true
```

### orElse

Calls fn if the result is `Err`, otherwise returns the `Ok` value of self.

This function can be used for control flow based on result values.

```ts
const sq = (x: number) =>  Ok(x * x);
const err = (x: number) => Err(x);

Ok(2).orElse(sq).orElse(sq) === Ok(2); // true
Ok(2).orElse(err).orElse(sq) === Ok(2); // true
Err(3).orElse(sq).orElse(err) === Ok(9); // true
Err(3).orElse(err).orElse(err) === Err(3); // true
```

### flatten

Converts from `Result<Result<T, E>, E>` to `Result<T, E>`

``` ts

const x: Result<Result<string, number>, number> = Ok(Ok("hello"));
Ok("hello") === x.flatten() // true

const x: Result<Result<string, number>, number> = Ok(Err(6));
Err(6) === x.flatten(); // true

const x: Result<Result<string, number>, number> = Err(6);
Err(6) === x.flatten(); // true
```

### Boolean Operators

These methods treat the `Result` as a boolean value, where `Ok` acts like true and `Err` acts like false. There are two categories of these methods: ones that take a `Result` as input, and ones that take a function as input (to be lazily evaluated).

The and and or methods take another `Result` as input, and produce a `Result` as output. The and method can produce a `Result<U, E>` value having a different inner type `U` than `Result<T, E>`. The or method can produce a `Result<T, F>` value having a different error type `F` than `Result<T, E>`.

| method | self   | input     | output |
|--------|--------|-----------|--------|
| `and`  | Err(e) | (ignored) | Err(e) |
| `and`  | Ok(x)  | Err(d)    | Err(d) |
| `and`  | Ok(x)  | Ok(y)     | Ok(y)  |
| `or`   | Err(e) | Err(d)    | Err(d) |
| `or`   | Err(e) | Ok(y)     | Ok(y)  |
| `or`   | Ok(x)  | (ignored) | Ok(x)  |

The `andThen` and `orElse` methods take a function as input, and only evaluate the function when they need to produce a new value. The `andThen` method can produce a `Result<U, E>` value having a different inner type `U` than `Result<T, E>`. The `orElse` method can produce a `Result<T, F>` value having a different error type `F` than `Result<T, E>`.

| method    | self   | function       input | function  result | output |
|-----------|--------|----------------------|------------------|--------|
| `andThen` | Err(e) | (not provided)       | (not evaluated)  | Err(e) |
| `andThen` | Ok(x)  | x                    | Err(d)           | Err(d) |
| `andThen` | Ok(x)  | x                    | Ok(y)            | Ok(y)  |
| `orElse`  | Err(e) | e                    | Err(d)           | Err(d) |
| `orElse`  | Err(e) | e                    | Ok(y)            | Ok(y)  |
| `orElse`  | Ok(x)  | (not provided)       | (not evaluated)  | Ok(x)  |
