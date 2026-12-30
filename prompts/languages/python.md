## styles

[Type-B](../styles/B.md)

You must write and maintain `__all__` variable in every file, only list symbols should be exported.

## comments

Comment rules can be relaxed for Python files because weak typing and overly complex statements can make code harder to follow. for example:

```python
# good: very long statement may explain by a short comment
x = [i * 2 if i % 2 == 0 and i > 5 else i for i in range(10)] # 这个是做xxxx用的
```

## grammar and versions
- f-string and t-string is the only allowed way, preferred to use f-string now, `"hello {}".format(val)` should be updated to `f"hello {val}"`.
- single line loop is only allowed for single statement and single deep level.

## testing

## linting

Use `black`, `isort` and `autoflake` for linting and formatting when the project not provided other tools.
