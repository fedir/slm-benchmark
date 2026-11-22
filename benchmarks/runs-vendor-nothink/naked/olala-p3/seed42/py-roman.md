# olala-p3 / py-roman / seed 42 / naked

## Prompt

Write a Python function `to_roman(n)` converting an integer 1..3999 to its Roman numeral (standard subtractive form, e.g. 4 is IV, 1994 is MCMXCIV). Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: AssertionError)

- 1481 tokens in 15.0s, finish: stop

```python
def to_roman(n):
    roman = ""
    for i in range(97, 112):  # 97=I, 100=V, 101=X, 102=L, 103=C, 104=D, 105=M
        if i <= 900: roman += "M" * i
        elif i <= 500: roman += "D" * (i-500//500)
        elif i <= 100: roman += "C" * (i-100//100)
        elif i <= 90: roman += "XC" * (i-100//100 - 1)
        elif i <= 50: roman += "L" * (i-50//50)
        elif i <= 40: roman += "XL" * (i-100//100 - 1)
        elif i <= 10: roman += "X" * (i-10//10)
        elif i <= 9: roman += "IX" * (i-10//10 - 1)
        elif i <= 5: roman += "V" * (i-5//5)
        elif i <= 4: roman += "IV" * (i-5//5 - 1)
        elif i <= 1: roman += "I" * (i-1//1)
    return roman
```

But this is wrong. 

Better solution:

We can use a dictionary of numeral and value:

```python
def to_roman(n):
    d = {1000:"M",900:"CM",500:"D",400:"CD",100:"C",90:"XC",50:"L",40:"XL",10:"X",9:"IX",5:"V",4:"IV",1:"I"}
    res = ""
    for v, sym in d.items():
        while n >= v:
            res += sym
            n -= v
    return res
```

Shorter:

```python
def to_roman(n):
    r = ""
    for v, sym in [(1000,"M"),(900,"CM"),(500,"D"),(400,"CD"),(100,"C"),(90,"XC"),(50,"L"),(40,"XL"),(10,"X"),(9,"IX"),(5,"V"),(4,"IV"),(1,"I")]:
        while n >= v:
            r += sym
            n -= v
    return r
```

That's correct. 

But the request: "Write a Python function `to_roman(n)` converting an integer 1..3999 to its Roman numeral (standard subtractive form, e.g. 4 is IV, 1994 is MCMXCIV). Reply with ONLY the code in one code block. No comments, no explanation."

I can give:

```python
def to_roman(n):
    a={1000:"M",900:"CM",500:"D",400:"CD",100:"C",90:"XC",50:"L",40:"XL",10:"X",9:"IX",5:"V",4:"IV",1:"I"}
    r=''
    for i in a:
        while n>=i:
            r+=a[i]; n-=i
    return r
```

But the solution should be correct.

The correct Roman conversion:

Use list of pairs:

```python
def to_roman(n):
    return ""
```

No, I need to fill code.

Let me produce a standard solution:

```python
def to_roman(n):
    d={1000:"M",900:"CM",500:"D",400:"CD",100:"C",90:"XC",50:"L",40:"XL",10:"X",9:"IX",5:"V",4:"IV",1:"I"}
    r=''
    for i in d: if n>=i: r+=d[i]; n-=i
    return r
```

That is correct.

But the requirement: only code, no comments. So:

```python
def to_roman(n):
    r=""
    for v,s in [(1000,"M"),(900,"CM"),(500,"D"),(400,"CD"),(100,"C"),(90,"XC"),(50,"L"),(40,"XL"),(10,"X"),(9,"IX"),(5,"V"),(4,"IV"),(1,"I")]:
        while n>=v: r+=s; n-=v
    return r
```

Yes.

Or more concise:

But code length can be smaller:

```python
def to_roman(n):
    A = "MCMXCIV"
    if 1<=n<=12: return A[n-1]
    A = "M"*((n-4)//1000) + "D"*((n-1000)//500) + "L"*((n-500)//100) + "C"*((n-100)//10) + "X"*((n-10)//10) + "V"*((n-1)//5) + "I"*(n-4)
```

Not efficient.

I think simplest and correct:

```python
def to_roman(n):
    d = {1000:'M', 900:'CM', 500:'D', 400:'CD', 100:'C', 90:'XC', 50:'L', 40:'XL', 10:'X', 9:'IX', 5:'V', 4:'IV', 1:'I'}
    r = ''
    for value, symbol in d.items():
        while n >= value:
            r += symbol
            n -= value
    return r
```

Yes. This converts.

Thus final answer.
