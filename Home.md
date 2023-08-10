Welcome to the rslike wiki!

![Audi_RS_logo](https://github.com/vitalics/rslike/assets/8816260/7d3a075c-43a3-4753-88bc-8d59982e26ba)

here is you find:

1. [Installation](#installation)
2. [Adding global functions and classes](#globals)
3. API

## Reasons to install @rsLike/std?

1. Less undefined behavior, when using Option and Result.
2. Well tested. 100% test coverage
3. JSDoc with examples.
4. Typescript ready - d.ts types are generated with tsc.
5. first-class `CJS` and `ESM` support.
6. Zero dependencies.
7. `2kB` for min+gzip and `7.6kB` for minified. See in [bundlefobia](https://bundlephobia.com/package/@rslike/std@1.4.2).
8. Deno?

## Installation

NPM:

```bash
npm i @rslike/std
```

YARN/PNPM:

```bash
yarn add @rslike/std
# or
pnpm add @rslike/std
```

## globals

1. Install [package](#installation)
2. In your entry file write next:

```typescript
// your main file

// add global types in globalThis: Some, None, Option, Result, Ok, Err functions
import '@rslike/std/globals';

// rest your file
```

## Option

`Option` is the same as for [rust `Option` object](https://doc.rust-lang.org/std/option/enum.Option.html) 

You can find the `Option` API here: https://github.com/vitalics/rslike/wiki/Option

## Result

`Result<T,E>` is a same as for [rust `Result` object](https://doc.rust-lang.org/std/result/index.html)

You can find API here: https://github.com/vitalics/rslike/wiki/Result

## Bind

Wraps function call into `Result<Option<T>, E>`. Easily to combine with match function

You can find API and examples here: https://github.com/vitalics/rslike/wiki/Bind

## Match

unwraps `Option` or `Result` and execute one of 2 callbacks depending on result.

If result is `Ok` or `Some` - 1 callback will be executed

If result is `Err` or `None` - 2 callback will be executed

You can find API and examples here: https://github.com/vitalics/rslike/wiki/Match
