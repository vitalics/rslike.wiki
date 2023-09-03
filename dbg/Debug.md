
# Installation

pnpm:
`pnpm add @rslike/dbg -D`
npm:
`npm i @rslike/dbg -D`
yarn:
`yarn add @rslike/dbg -D`

## `dbg` Usage

```ts
import { dbg } from '@rslike/dbg';
// or import default
import dbg from '@rslike/dbg';


const a = 123;

dbg(() => a); // a: 123
```

## Advanced Usage

It also supports `BigInt`, `Symbol` and `undefined` and `null`.

Example:

```ts
// BigInt
const a = 123n
dbg(() => a) // a: 123n

// Symbol
const b = Symbol('foo')
dbg(() => b) // b: Symbol(foo)

const information = dbg(() => b, {skipConsoleLog: true}) // nothing to print

console.log('variable name: ', information.name) // variable name: b
console.log('type: ', information.type) // type: symbol
```

## Options

`dbg` function is also supports custom options.

- `skipConsoleLog` - do not print information debug information in `console.log`
- `delimiter` - custom delimiter between variable name and it's value. Default is `:(space)`.

## Returns

`dbg` function returns an `object` with the next fields.

- `name` - variable name.
- `value` - variable value.
- `type` - `typeof` result for variable value.
- `message` - message that will be printed into `console.log`.
