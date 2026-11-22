# olala-p1 / py-sieve / seed 42 / naked

## Prompt

Write a Python function `count_primes(n)` returning how many prime numbers are <= n (n may be 0 or 1). It is tested with n = 3,000,000, so trial division is too slow. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: AssertionError)

- 103 tokens in 1.4s, finish: stop

```python
def count_primes(n):
    sieve = [True] * (n+1)
    p = 2
    while p * p <= n:
        if sieve[p]:
            for i in range(p*p, n+1, p):
                sieve[i] = False
        p += 1
    return sum(sieve) - (1 if 0 in sieve else 0) - (1 if 1 in sieve else 0)
```
