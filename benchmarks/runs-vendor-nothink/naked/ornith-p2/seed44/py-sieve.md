# ornith-p2 / py-sieve / seed 44 / naked

## Prompt

Write a Python function `count_primes(n)` returning how many prime numbers are <= n (n may be 0 or 1). It is tested with n = 3,000,000, so trial division is too slow. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: AssertionError)

- 119 tokens in 3.2s, finish: stop

```python
def count_primes(n):
    if n < 2:
        return 0
    sieve = bytearray([1]) * (n // 2)
    sieve[0] = 0
    for i in range(3, int(n ** 0.5) + 1, 2):
        if sieve[i // 2]:
            for j in range(i * i // 2, len(sieve), i):
                sieve[j] = 0
    return sum(sieve) + 1
```
