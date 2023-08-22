# Overview

> std package
> 
> from 1.x version

Tries to resolve async value into `Result<Option<T>,E>`.

NOTE: Returned promise will never calls catch function, since `Promise` always resolved as success, whenever error or not.

Promise result will be mapped into `Ok(Some(result))`

undefined will be mapped into `Ok(None())`

See [Bind](./Bind) if you want to bind whole (async or not) function, not a `Promise`.

See [match](./Match) if you would like to unwrap `Result` or `Option` successfully.

## Example

``` ts
function unsafePromise(arg: number){
 return new Promise((res, rej) => {
   if(res % 2 === 0) res(arg);
   rej('Argument should be odd');
 })
}

const result = await Async(unsafePromise(2))
result.unwrap().unwrap() // 2
const resultErr = await Async(unsafePromise(3))
resule.unwrapErr() // Argument should be odd

await Async(undefined) // Ok(None())
await Async(Promise.resolve(undefiend)) // Ok(None())
await Async(Promise.resolve(123)) // Ok(Some(123))

```