# olala-p2-cpu / py-parens / seed 43 / naked

## Prompt

Write a Python function `is_balanced(s)` returning True if the brackets `()`, `[]` and `{}` in the string are balanced and correctly nested, else False. Other characters are ignored; the empty string is balanced. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: AssertionError)

- 89 tokens in 2.1s, finish: stop

```python
def is_balanced(s):
    mapping = {')': '(', ']': '[', '}': '{'}
    stack = []
    for c in s:
        if c in '([{':
            stack.append(c)
        elif c in ')]}':
            if not stack or stack.pop() not in '([{':
                return False
        else:
            continue
    return not stack
```
