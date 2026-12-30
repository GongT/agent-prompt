# Locale rules

- All documentation, comments, descriptive text, and log output messages should be in Chinese.
  - If you find any text you are editing is in English, translate it into Chinese. eg:

    ```js
    function add(a, b) {
      // calculate the sum of a and b
      return a + b;
    }

    function subtract(a, b) {
      // calculate the difference of a and b
      return a - b;
    }
    ```

    When you asked to "change add to multiply", you should do the following:

    ```js
    function multiply(a, b) {
        // 计算 a 和 b 的乘积
        return a * b;
    }

    function subtract(a, b) {
        // calculate the difference of a and b
        return a - b;
    }
    ```

- Only use end-of-line punctuation (periods, dot, etc.) in plain text file (e.g., markdown). Do not use them in code files.

- For these symbols, always use half-width: `:`, `()`, `[]`, `;`, `?`, `!`, `'`, `"`, `,`, `.`.
  - Except: `“”` *can* be used in plain text and comments, not required to.

- "in code files" means inside a file with a code extension (e.g., .ts, .js, .py, etc.) and code blocks in markdown. **including everything (eg. comments) in it**.
