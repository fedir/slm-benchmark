# bonsai-p2 / py-parens / seed 43 / naked

## Prompt

Write a Python function `is_balanced(s)` returning True if the brackets `()`, `[]` and `{}` in the string are balanced and correctly nested, else False. Other characters are ignored; the empty string is balanced. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: SyntaxError: unmatched ')')

- 76 tokens in 1.6s, finish: stop

```python
def is_balanced(s):
    stack = []
    for c in s:
        if c in '([{':
            stack.append(c)
        elif c in ')]}':
            if not stack or stack.pop() != '{[('.index(c) // 2):
                return False
    return not stack
```
