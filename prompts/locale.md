# Locale rules

#### scope of text:
- documentation: standalone text file, like Markdown.
- comments: docs inside code files.
- strings: descriptive text, like log messages.

"strings" and "comments" also apply to the code block inside markdown.

#### rules
- All documentation, comments, strings should be in Chinese by default.
	- But for micro-chip project, use only English in strings.
- Emoji is also allowed, except comments.
- Only use end-of-line punctuation (periods, dot, etc.) in plain text file (e.g., markdown). Do not use them in code files.
- For these symbols, always use half-width: `:`, `()`, `[]`, `;`, `?`, `!`, `'`, `"`, `,`, `.`.
	- Except: `“”` *can* be used in plain text and comments, not required to.
- Never use non-ansi characters in identifiers.
- All files must be in `UTF-8`, without BOM.

#### editing
If you find any text *that you are editing* is in English, translate it into Chinese.
