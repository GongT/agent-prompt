
# Locale

Don't fix anything if the user is not asking for it explicitly, even if you have write permission.

## The result

`REVIEW.md` file:
- Should be in Chinese.
- List details of the problems founded.
- If file already exists, append the new problems to it.
- Check old ones, update if needed, mark fixed but not remove it.
- When you fixed something, still write it, but mark as fixed.

`.agent/last-review.json`
- The state file, to record the last reviewed commit hash.
- Maybe contains metadata.

## You may be asked to do these
1. worktree changes and/or the index area
	- last review info is not read or write
1. the code since "last review"
	- if last review info is missing, you should tell the user that you can't complete the task.
1. the whole project

## Problem template (recommended, not enforced)

```markdown
- 部分注释与代码逻辑不符
    [file.ts](./@some/path/src/file.ts#L100-L102)

  > *详细说明（如果需要），以及建议的解决方案*
  > 注释中说“Windows路径使用\”，代码中却使用了“/”
  > 根据上下文和提交记录，建议更正注释

- “some_function”命名不符合规范
    [file2.ts](./@some/path/src/file2.ts#L100-L102)

  > 本项目要求使用 camelCase，建议改为 `someFunction`

- 条件语句隐式类型转换
    [usage.ts](./@some/path/src/usage.ts#L10)
    [define.ts](./@some/path/src/define.ts#L123-L456)

  > 语句`if (param1) throw ..`中，param1是一个可选参数。当其为0时输入有意义却被跳过
  > 建议显示检查是否为undefined
```
