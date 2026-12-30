# Coding Style

This is a guide for coding style.

**Priority when conflict**

specific language > this file > config files

default style: [Type-C](../styles/C.md)

## control flow

#### use if-else over switch-case
if:
- most cases have less than 3 lines. (not including `break`)
- less than 4 branches. (including `default`)

#### return early when possible

```python
# good
def my_function(x):
	if x < 0:
		return "negative"

	do_something()
	return "ok"

# bad
def my_function(x):
	if x >= 0:
		do_something()
		return "ok"
	else:
		return "negative"
```

#### use `else`
```python
# good
if x:
	return 1
else:
	return 2

# bad
if x:
	return 1
return 2
```

#### looping

- use language specific iterator rather than index loops.
- use multiple stage loops instead of complex nested loops.
- perfer to use loops over recursion.

Simplify is important, even if it wastes some memory or time.

## context rich

prevent anonymous log, always have a searchable tag, for example:

```c++
print(e); // bad: no tag
printf('data: %s', data); // bad: tag is too generic, hard to search
print('myClass: method() called with argument:', data); // good!

console.trace(data); // good: the engine provides enough information, no need for extra tagging
```

When errors occur: wrap it with context, consume the error or rethrow it as-is;
Never silently swallow errors (eg. return another error without any link to the original).
When an error should be ignored, do so explicitly with comment about why it is safe.

## code splitting

code should be split *heavily*:

for "logic file", it should have only one main symbol, maybe a function or a class, with several tiny definitions.

for "tool file", it can have multiple helpers or variables, each symbol should have same abstraction level.

un-exported symbols is not limited.

## comments

- Do not write useless comments like `// 处理错误`, `// 检查arg参数是否为null`
- Describe the code, not the "modification".
  - Describe implemented behavior rather than listing absent or unimplemented features. Only keep important behavioral constraints, safety information, and explanations for intentionally ignored errors, fallthrough cases, else branch and such.
  - When the user asked you to remove some logic or you delete unused code, never write comment about that deletion or movement.
  - Comments should only describe the existing code, looks like it has never been edited.


follow rules in examples:

### Bad comments

**Explaining what the code does, even when it is not obvious**

```python
a = 1 + 1 # add one by one
do_some_thing() # this function make a new file at the current directory
```

### Good comments

**explain non-obvious things**

```bash
for I in *.log ; do
	# Note: dotglob is enabled in the entrypoint
done
```

**log instead of comment**

```typescript
// not good enough:
if (...) {
	// 可能是权限问题导致的错误
	tryFixPermission();
}

// excellent:
if (...) {
	logger.verbose`可能是权限问题导致的错误，正在尝试修复...`;
	tryFixPermission();
}
```

**see also**

```typescript
function copiedFunction() {
	// @see https://stackoverflow.com/questions/12345678
}
function monkeyPatch() {
	// this is because of https://github.com/abc/def/issues/123
}
```

**naming a type**

two kind:

```typescript
/* uid -> gid -> user_name */
const userMapping: Record</*uid:*/ string, Record</*gid:*/ string, /*user_name:*/ string>> = {};
```

**only comment exists thing**

```ts
/**
 * this function returns Buffer before, updated to string // bad: commenting not existing thing (removed logic in this example)
 * @param encoding added support for output encoding // bad: "added support" is not part of code
 */
function hash(input: string, encoding='utf-8') {
	return createHash().digest(input).toString(encoding);
}
```


### Regular expressions

- They should always be named, and declared at top of the file scope when possible.
- Use named groups instead of positional ones when supported.
- Enforce to use non-matching groups when don't need to capture.
