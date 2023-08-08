Function decorator.

Wraps function and return new function with binded context.

Result of this function will be mapped into `Result<Option<T>,E>`.

Function `result` will be mapped into `Ok(Some(result))`.

`undefined` function result will mapped into `Ok(None())`.

## Examples
``` ts
const fn = (a: number) => a + 2;
const newFn = bind(fn);

const res = newFn(1);
res.unwrap().unwrap() // 3
newFn(10).unwrap().unwrap() // 12

const thrower = () => {throw new Error('shit happens :)')};
const func = bind(thrower);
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