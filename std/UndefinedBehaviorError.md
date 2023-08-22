# Overview

> std package
>
> from 1.x version

`UndefinedBehaviorError` is a common error which you can throw by yourself in case something unexpected happens (e.g. incoming argument type is not that you expected).

It also can throws inside `std` or `cmp` packages in case of argument type is not expected.

## Example

```ts
// filename: some.ts
import { UndefinedBehaviorError } from '@rslike/std';

function some(arg: unknown){
  if(typeof arg === 'number'){
    throw new UndefinedBehaviorError(`numbers are not allowed`, {cause: 'Some cause'});
  }
  // rest code
}
```
