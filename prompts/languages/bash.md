# shebang

For CLI entry point:
```bash
#!/usr/bin/env bash
# 开启 (E)errtrace、(e)errexit、(u)nounset 和 pipefail | inherit_errexit - subshell 继承 errexit | extglob nullglob globstar dotglob: 启用扩展模式、空匹配、递归和隐藏文件 | lastpipe: 在管道中最后一个命令在当前shell中执行 | shift_verbose: 参数shift越界报错
set -Eeuo pipefail
shopt -s inherit_errexit extglob nullglob globstar dotglob lastpipe shift_verbose
```

For others:
```bash
#!/usr/bin/env bash
```

## styles

[Type-A](../styles/A.md)


## rules

Use `mapfile` when possible, instead of loops for reading lines.

Always use `[[ ... ]]` for conditions. Prefer `(( ... ))` for arithmetic.

When using variable in strings, quote it with `${}` is required.

Use `<(command)` instead of named temporary files when possible.

Always declare variables with `local`, `declare` or `export` before using it
	- Declare numeric and boolean variables with `-i`
	- For most variable, always set variables when declaring them, eg `declare X=`

Receive output in separate assignment, no set for this kind of variable:
```bash
declare output other_var=
output=$(command)
```

Never use `echo` directly for messaging, each project or file must have a function (eg. `debug`) wrapped around `printf >&2`, all messages should go through it.
