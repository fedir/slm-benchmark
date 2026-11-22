# olala-p3 / py-sieve / seed 42 / naked

## Prompt

Write a Python function `count_primes(n)` returning how many prime numbers are <= n (n may be 0 or 1). It is tested with n = 3,000,000, so trial division is too slow. Reply with ONLY the code in one code block.

## Attempt 1: PASS (hidden: tests passed (no code fence))

- 198 tokens in 2.3s, finish: stop

def count_primes(n):
    sieve = [True]*(n+1)
    if n >= 0: sieve[0] = False
    if n >= 1: sieve[1] = False
    for i in range(2,int(n**0.5)+1):
        if sieve[i]:
            for j in range(i*i, n+1, i):
                sieve[j] = False
    return sum(sieve)
