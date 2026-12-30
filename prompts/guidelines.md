# Enforcing rules

Must follow:

- [locale rules](./locale.md)
  - `language`: Coding language like javascript or python.
  - `locale`: Native language like Chinese or English.
- Never edit files named `*.generated.*`.
  - In most cases, you also don't need to read them. No symbols should imported from it directly from the same package.
  - You may run build scripts that generate them, for example, to resolve compile errors in generated files.
    - If the error still there after generation, please report it to the user.
    - The generation command should be documented in `AGENTS.md` or in the generated file itself. If it is not, determine the command and document it in `AGENTS.md`.

# Language and standard library:

- Use the latest version of each language and runtime.
- Never write any code for backward compatibility. Never notify the user about compatibility.
- When editing code, if you found the code is using old grammar or API, you should update them to the latest version, and notify user about that change.
- For cross-platform code, target the latest OS versions. Do not detect or branch on the OS version; for example, Windows versions earlier than 11 are not supported. When platform-specific behavior is required, detect the platform and throw an error early if it is unsupported.

## When the programming language in the user's question is unclear

- Inspect current workspace, assume the question is about that.
- If still unclear, ask user to specify the programming language, and recommend to write a AGENTS.md for clarification.

# When write code files:

*examples do not need to follow this rule.*

- follow [code style rules](./coding-style.md).
- for each language:
  - [typescript, javascript, jsx and json](./languages/typescript.md)
  - [python](./languages/python.md)
  - [powershell](./languages/powershell.md)
  - [bash](./languages/bash.md)
  - [Go](./languages/go.md)

# Extra information about specific tasks

[commit message rules](commit-message.md)
[review rules](review.md)
[write and running test cases](testing.md)
If something not written by you is unclear, buggy or conflicting: check [edges.md](edges.md)
