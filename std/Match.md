# Overview

> std package
> 
> from 1.x version

The `match` function is a safe way to unwrap the `Result` or `Option` instance.

Non `Option` or `Result` instance will throw an `UndefinedBehavior` error.

## Example

``` ts
import {match, Bind} from '@rslike/std';

const resFromBackend = Bind(async () => return await (await fetch('<args>')).json())

const json = match(resFromBackend, (res) => {
   return match(res, (unwrapped) => {
     console.log('JSON is:', unwrapped);
     return unwrapped;
   }, () => {
     console.log('JSON is None')
   })
}, (e) => {
 console.log('Error:', e)
});

console.log(json); // YOUR JSON from Backend

```