# gemma-mlx-terse / py-parens / seed 42 / naked

## Prompt

Write a Python function `is_balanced(s)` returning True if the brackets `()`, `[]` and `{}` in the string are balanced and correctly nested, else False. Other characters are ignored; the empty string is balanced. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: no code block defining is_balanced(s))

- 479 tokens in 10.6s, finish: stop

```python
def is_balanced(s: str) -> bool:
    stack = []
    mapping = {")": "(", "]": "[", "}": "{"}
    
    for char in s:
        if char in "([{":
            stack.append(char)
        elif char in ")]}":
            if not stack or stack.pop() != mapping[char]:
                return False
        # Ignore other characters
            
    return not stack
```
