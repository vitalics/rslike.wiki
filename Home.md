Welcome to the rslike wiki!

here is you find:

1. Installation
2. Adding global functions and classes
3. API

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

## Adding global functions and classes

1. Install [package](#installation)
2. In your entry file write next:

```typescript
// your main file

// add global types in globalThis: Some, None, Option, Result, Ok, Err functions
import '@rslike/std/globals';

// rest your file
```

