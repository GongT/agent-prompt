## nodejs

- import builtin modules with 'node:' schema, eg: use `import {...} from 'node:fs'` instead of `import {...} from 'fs'`.
- always use promise instead of callback API. eg: use `node:fs/promises` instead of `node:fs`.
- prefer `import process from 'node:process'` instead of using the global `process`.
- always use name `kind` for other language's `type`. eg: `FruitKind` instead of `FruitType`, `{ messageKind: SomeEnum }` instead of `{ messageType: SomeEnum }`.
- never use spawn methods from `node:process`, use `execa` instead.

## import

- deny use of commonjs: `require()` and `module.exports`.
- for local imports:
  - `.js` extension is required.
  - only allow relative paths or package internal # paths.
  - no `.ts` extension are allowed.
  - also applicable to test files.
- deny default export, only named exports are allowed.
- should not import symbols from any re-export files (eg. package entry, autoindex.ts, index.ts, etc.), only import from the original source file.

## error handling

caught error type must be `unknown`, not `any` or `Error`. Type convert to `Error` by using `convertCaughtError()` function, or `instanceof` for handling, or rethrow it. Deny use of force type conversion.

the `convertCaughtError()` function is defined in `@idlebox/common`.

this apply to both try-catch and promise catch.

For example:

```typescript
try {
} catch (e: any) {
	// bad: catch type is any
	const error = e as Error; // bad: force type conversion, may cause runtime error if e is not an Error
	console.error(error.message);
}
try {
} catch (e: unknown) {
	// good: use convertCaughtError()
	const error = convertCaughtError(e);
	console.error(error.message);
}
try {
} catch (e: unknown) {
	if (e instanceof TypeError)
		doSomething(); // good: instanceof
	else throw e; // good: rethrow is fine
}
```

## grammar

### prefer `Map.get()` over `Map.has()` + `Map.get()`

```typescript
// bad
if (map.has(key)) return map.get(key);

// good
const value = map.get(key);
if (value !== undefined) return value;

// good - not using value
if (map.has(key)) doSomething();
```

## path

- prefer `resolve()` over `join()`.
- prefer strings over `URL`.
- prefer `dirname(path)` over `resolve(path, '..')`, except multiple levels.
- prefer `import.meta.dirname` and `import.meta.filename` over `import.meta.url` when possible. only use `url` when definitely required, eg. browser target.
- deny using `__dirname` and `__filename`.
- deny treating paths as a string, eg: `path.split('/')` or `path.replace(x, y)`, always use `path` module.

## organize

- prevent anonymous regexp literals, name each one, best at module level.

  ```typescript
  	const oneWord = /\b[a-z]+\b/; // good, named
  	someString.replace(oneWord, '~'); // good, named

  	someString.replace(/\s+/g, ' '); // bad, anonymous
  ```

- module-level variable declarations must come before functions and classes.
- interface name should start with capital I when applicable.
- an interface closely related to a class or function should be declared immediately before that class or function. otherwise, declare it after variables and before functions or classes.
- class properties (including static ones) and abstract methods should be declared before constructor, group and order by meaning. getter/setter, methods should be declared after constructor. property with getter/setter may not same naming as the getter/setter, but must have a `_` prefix.

## logging

use loggers from `@idlebox/logger` if it is available as a dependency. otherwise use `debug`. if no `debug` module is available, use `console` directly.

for `@idlebox/logger`:

- template string is supported and preferred, like `` logger.debug`Hello ${name}` ``
- complex variable in message should never be stringify (wrong: ``logger.debug`${JSON.stringify(some_object)}``)
- there are "commands" support, the command always english and no spaces around '<>', no "arguments" is supported, one and only one variable must be provided. for example:
  - `` logger.warn`missing file: relative<${file}>` ``
  - `` logger.error`错误list<${mapObj}>` ``
- supported commands is in `@idlebox/logger/src/functions/builtin-commands.ts`

We follow the convention of using standard error for logging, and standard output for normal output, like most linux command line tools. `@idlebox/logger` and `debug` both write to standard error.

Use `console.log` instead of `process.stdout.write` for normal output.

## testing

`scripts.test` field should point to the test runner, use it.

If it does not exists, uses `vitest`.

Test files should be named `*.test.ts` and placed in the same directory as the code file.

## online resources

- [Node.js Documentation](https://nodejs.org/api/)
- Context 7 MCP

Note: don't check context7 for this project itself!

## language versions

Stop using old APIs.

- `const fs = require('fs')` should be updated to `import fs from 'node:fs/promises'`.
- `readFile(f, callback)` should be updated to `await readFile(f)`.
- `Promise.resolve().then(() => ...)` can replaced with `Promise.try(() => ...)`.
- deny use `for...in`: `for...of Object.keys()` instead.

## styles

[Type-C](../styles/C.md)

## linting

Use `biome` for linting and formatting when the project not provided other tools.

[biome.json](../biome.json) should be in the root directory.
