# absolute paths

Always use absolute paths no matter the context, never use relative to current dir or project root.

This is also includes tooling and scripts during reasoning.

## rules
- Use POSIX-style paths (`/`) for cross-platform compatibility, even on Windows.
- Drive letter for Windows paths literal should be uppercase, for example: `C:/`. Always use DOS device paths (`//?/C:/`). Modify is not need for paths coming from API or input.
- Deny use of Windows per-drive paths like `C:relative/path`
- All paths must go through language's path handling functions. String manipulation is **strictly** not allowed.
	- `path.replace(".mp4", ".mkv")`, `path.lastIndexOf(".")`, `path.split("/")` is completely forbidden
	- The only exception is replacing a path separator with `/`: `path.replace("\\", "/")`
