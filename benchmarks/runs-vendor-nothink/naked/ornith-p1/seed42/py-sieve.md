# ornith-p1 / py-sieve / seed 42 / naked

## Prompt

Write a Python function `count_primes(n)` returning how many prime numbers are <= n (n may be 0 or 1). It is tested with n = 3,000,000, so trial division is too slow. Reply with ONLY the code in one code block.

## Attempt 1: FAIL (hidden: AssertionError)

- 121 tokens in 3.1s, finish: stop

```python
def count_primes(n):
    if n < 2:
        return 0
    sieve = bytearray([1]) * (n // 2 + 1)
    sieve[0] = 0  # 0 is not prime
    for i in range(3, int(n ** 0.5) + 1, 2):
        if sieve[i // 2]:
            sieve[i*i//2::i] = bytearray(len(sieve[i*i//2::i]))
    return sum(sieve)
```
