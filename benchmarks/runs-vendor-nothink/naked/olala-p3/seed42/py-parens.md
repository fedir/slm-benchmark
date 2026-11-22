# olala-p3 / py-parens / seed 42 / naked

## Prompt

Write a Python function `is_balanced(s)` returning True if the brackets `()`, `[]` and `{}` in the string are balanced and correctly nested, else False. Other characters are ignored; the empty string is balanced. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: SyntaxError: unterminated string literal (detected at line 13) (no code fence))

- 1283 tokens in 13.0s, finish: stop

def is_balanced(s):
    stack = []
    map = {')':'(', ']':'[', '}':'{'}
    for c in s:
        if c in '([':
            stack.append(c)
        elif c in ')]}':
            if not stack: return False
            top = stack.pop()
            if map[c] != top: return False
    return not stack

But wait, the instruction says reply with only the code in one code block. Also, it should be a function that checks balanced brackets only, ignoring other characters. The function should return True or False. The code above does that. However, the code above uses a map and checks each character. Actually, to be more efficient, we can just check the stack. But it's already correct.

Wait, the problem is to check for the brackets. But the code should only return True if all brackets are properly closed. My previous code returns False if a closing bracket is not found in order. It also correctly returns False if stack is empty when encountering a closing bracket.

But the problem says empty string is balanced. In my code, if s is empty, then stack remains empty, returns True? Actually, yes because not stack is True when stack is empty.

But the code above returns True for empty string. Good.

But the code above has a bug: when encountering an opening bracket, it appends. Then, when encountering a closing bracket, it checks if the stack is empty. If stack is not empty, pop and compare. If the top matches the expected opening bracket (map[c]), then proceed. If not, return False. At end, if stack is empty, return True else False.

Yes that's correct.

But to match the requirement "Shortest correct solution" maybe use a simpler approach: use a dictionary for closing to opening, and use a stack (list). Use while loop? Actually the code above is acceptable.

But perhaps there's a shorter way: use a set or a single counter? Not possible for nested brackets. So code is as is.

Given the constraints, I will output:

def is_balanced(s):
    stack = []
    pairs = {')':'(', ']':'[', '}':'{'}
    for c in s:
        if c in pairs.values():
            stack.append(c)
        elif c in pairs.keys():
            if not stack or pairs[c] != stack.pop():
                return False
    return not stack

But this is longer? Actually, we can combine. But the problem says reply with ONLY the code in one code block. So:

def is_balanced(s):
    stack=[]
    d={')':'(','}':'{',']':'['}
    for c in s:
        if c in '({[':
            stack.append(c)
        elif c in ')}]':
            if not stack or stack.pop() != d[c]:
                return False
    return not stack

But this is more code? Actually, the previous code is shorter.

Let me try to make the shortest:

def is_balanced(s):
    s = []
    map={')':'(',']':'[','}':'{'}; for c in s: if c in '({[': stack.append(c); elif c in ')}]': if not stack or stack.pop()!=map[c]: return False; return not stack

Actually, no. Let's not overcomplicate. The code above is correct.

Final code:

def is_balanced(s):
    stack=[]
    m={')':'(',']':'[','}':'{'}; for c in s:
        if c in '([{': stack.append(c)
        elif c in ')]}':
            if not stack or stack.pop()!=m[c]: return False
    return not stack

This is shorter? Actually, using c in '([{' is the same as c in '([' and so on. Let's write:

def is_balanced(s):
    st=[]
    d={')':'(','}':'{',']':'['}
    for c in s:
        if c in '([{': st.append(c)
        elif c in ')]}':
            if not st or st.pop()!=d[c]: return False
    return not st

But "c in '([{'" is faster? Yes.

Let's use this: 

def is_balanced(s):
    st=[]
    d={'}':'{',']':'[',')':'('}
    for c in s:
        if c in '([{': st.append(c)
        elif c in ')]}':
            if not st or st.pop()!=d[c]: return False
    return not st

But wait, I used keys and values wrong? For closing brackets, the key is ']' and value is '['. So d[']'] = '[' and d['}'] = '{'.

Actually, we need:

d = {')':'(',']':'[','}':'{'}

So in code:

d = {')':'(',']':'[','}':'{'}

So in the elif: c in ')]}': if it's a closing bracket, then check if stack not empty and stack.pop() matches d[c].

So correct:

def is_balanced(s):
    stack=[]
    d = {')':'(','}':'{',']':'['}
    for c in s:
        if c in '([{': stack.append(c)
        elif c in ')]}':
            if not stack or stack.pop() != d[c]: return False
    return not stack

Yes.

But wait, in Python, the dictionary keys are as above.

So this function works. Let me test on some cases: "()" -> True; "([)]" -> False; "([])" -> True; "({[})" -> False; empty -> True.

Yes.

Thus, the final code:
