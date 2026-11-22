# olala-p2-q8safe / py-parens / seed 42 / naked

## Prompt

Write a Python function `is_balanced(s)` returning True if the brackets `()`, `[]` and `{}` in the string are balanced and correctly nested, else False. Other characters are ignored; the empty string is balanced. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: SyntaxError: closing parenthesis '}' does not match opening parenthesis '(')

- 98 tokens in 1.4s, finish: stop

```python
def is_balanced(s):
    stack=[]
    mapping={')':'(', ']':'[', '}':'{'}; mapping.update({']':'[', '}':'{'}});
    for c in s:
        if c in '({[':
            stack.append(c)
        elif c in ')}]':
            if not stack or stack[-1] != mapping[c]:
                return False
            stack.pop()
    return not stack
```
