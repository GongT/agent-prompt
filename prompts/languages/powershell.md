# shebang

For CLI entry point:
```bash
#!/usr/bin/env pwsh
Set-StrictMode -Version latest
$ErrorActionPreference = "Stop"
```

For others:
```bash
#!/usr/bin/env pwsh
```

Note: this is also for Windows.

# version and APIs
- use PowerShell Core. Windows PowerShell 5.1 is not allowed to use. Must NOT write compatible code for it.
- always maintain cross-platform compatibility.
  - detect the platform and throw an error early when writing platform-specific code.
- use sudo.exe on Windows

# styles

- uppercase for constants `$MY_CONSTANT`, camelCase for everything else.
- logical private names start with underscore, for example: `$_dontUseMe`.
- underscore for file and folder names
- follow pwsh conventions, eg. [Approved Verbs](https://learn.microsoft.com/en-us/powershell/scripting/developer/cmdlet/approved-verbs-for-windows-powershell-commands)
