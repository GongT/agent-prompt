# rules

When multiple approaches are valid, choose the clearer and more idiomatic modern Go approach.

Go functions should simple and self-explanatory, avoid complex logic in single function.

Only allow one `type ... struct{}` with methods in a single file. `func`, `interface` and struct without methods does not have this restriction.

Only allow one `func init()` at package level, and it should be in a dedicated file, typically named `init.go`.

Private APIs is prefer to be placed inside a `internal` package.

Prefer using Builder pattern for constructing strings, bytes and other similar data structures. When designing functions that produce such data, prefer output argument for a Builder instance rather than returning a string.
- Prefer: `func createSomething(bs *strings.Builder, ...) { ... }`
- Avoid: `func createSomething(...) string { return "" }` or even `func createSomething(...) string { sb := &strings.Builder{}; ...; return sb.String() }`
- Especially when a function is constructing sequences from multiple other functions or sources. `source1() + source2() + source3()` is strictly discouraged. `source1(sb); source2(sb); source3(sb)` is preferred.




# testing

- Use `require` and `assert` in `github.com/stretchr/testify` for testing, avoid directly calling `t.Xxx`.
- Use same package name for test files as the package being tested, not `<package>_test`.
- Always write comments in test file, explaining the purpose for each block of test (not every assert).
- Break tests into functions when it improves clarity. Break into multiple files when it goes too large. (eg. 1000+ lines of code)

# comments

Package public APIs should have one line description, argument and return value description. for example:
```go
// ExampleFunction 一行简短说明
//
// 如果函数非常复杂，在此说明
//   - arg1: 复杂参数说明
//
// 返回文件是否存在
func ExampleFunction(arg1 some_type, override bool) (bool, error) {}
```

Private APIs may not require the same level of documentation as public APIs.

# errors

When formatting errors, avoid `%s` or `%v`, use `%w`.

# code resuse

- shared types: `github.com/gongt/go/x/types`
- error creation: `github.com/gongt/go/x/errors`
- path utils: fpath `github.com/gongt/go/x/system/path`
- file read write: `github.com/gongt/go/x/system/fsys` `github.com/gongt/go/x/system/fio`
