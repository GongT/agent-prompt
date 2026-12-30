# Coding Style

This is a guide for coding style.

**Config files:**

- [biome.json](../biome.json) in the root directory.

**Priority when conflict**

specific language > this file > config files

default style: [Type-C](../styles/C.md)

## control flow

- use if-else over switch-case if:
  - most cases have less than 3 lines. (not including `break`)
  - less than 4 branches. (including `default`)

- return early when possible. For example:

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
- use `else`:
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

## logging

prevent anonymous log, always have a searchable tag, for example:

```typescript
print(e); // bad: no tag
printf('data: %s', data); // bad: tag is too generic, hard to search
print('myClass: method() called with argument:', data); // good!

console.trace(data); // good: the engine provides enough information, no need for extra tagging
```

## code splitting

code should be split *heavily*:

for "logic file", it should have only one main symbol, maybe a function or a class, with several tiny definitions.

for "tool file", it can have multiple helpers or variables, each symbol should have same abstraction level.

un-exported symbols is not limited.

## comments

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

```typescript
/* uid -> gid -> user_name */
const userMapping: Record</*uid:*/ string, Record</*gid:*/ string, /*user_name:*/ string>> = {};
```

### Regular expressions

- They should always be named, and declared at top of the file scope when possible.
- Use named groups instead of positional ones when supported.
- Enforce to use non-matching groups when don't need to capture.
