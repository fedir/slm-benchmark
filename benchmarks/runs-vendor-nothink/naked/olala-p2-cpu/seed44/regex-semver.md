# olala-p2-cpu / regex-semver / seed 44 / naked

## Prompt

Write a single regular expression (Python `re` syntax, to be used with re.fullmatch) that matches a version `MAJOR.MINOR.PATCH` where each part is a non-negative integer without leading zeros (so `0` is allowed, `01` is not). Reply with ONLY the regex in a code block, no explanation.

## Attempt 1: FAIL (hidden: regex '^([1-9]\\d*\\.?){2}\\d+$'; wrong on ['0.0.0', '100.0.1', '!1.2.03'])

- 1784 tokens in 23.0s, finish: stop

```python
r'^([1-9]\d*\.?){2}\d+$'
```

Wait, need to correct. The correct regex is:

`^([1-9]\d*|0)\.([1-9]\d*|0)\.([1-9]\d*|0)$` but that's complicated.

Actually, each part must be non-negative integer without leading zeros, so:

- The major part: [1-9]\d* or 0? 0 is allowed. So major can be 0? Yes. So [0-9] but without leading zeros, so if it's 0, allowed. So major can be 0 or [1-9]\d*. So major: ^([1-9]\d*|\d)$? But no leading zeros for numbers like 0? Actually 0 is allowed. So major can be '0' or numbers starting with non-zero.

Better regex: ^([1-9]\d*|0)(\.(?=[1-9]\d*|0))?([1-9]\d*|0)(\.(?=[1-9]\d*|0))?([1-9]\d*|0)$

But simpler: ^([1-9]\d*|0)\.([1-9]\d*|0)\.([1-9]\d*|0)$

But each part must not have leading zeros: if part is "0", okay. Else must start with non-zero digit.

So regex: ^([1-9][0-9]*|0)\.([1-9][0-9]*|0)\.([1-9][0-9]*|0)$

But need fullmatch so ^... $.

Better: ^([1-9]\d*|0)\.([1-9]\d*|0)\.([1-9]\d*|0)$

Yes. Each group: optional 0 or start with non-zero? Actually 0 is allowed. So:

^([1-9]\d*|0)\.([1-9]\d*|0)\.([1-9]\d*|0)$

But need to allow 0 as major: yes.

Thus the regex: ^([1-9]\d*|0)\.([1-9]\d*|0)\.([1-9]\d*|0)$

But using re.fullmatch: r'^(?:[1-9]\d*|0)\. (?: [1-9]\d* | 0) \. (?: [1-9]\d* | 0) $' Not correct.

Let's test: major part: [1-9]\d* includes digits starting with non-zero and optional more digits. 0 is not in [1-9]\d*, but we have separate or 0.

Thus regex: ^([1-9]\d*|0)(\.(?1-9]\d*|0)\.(?1-9]\d*|0)$ Not exactly.

Actually a correct regex: ^([1-9]\d*|0)(\.(?1-9]\d*|0))(\.(?1-9]\d*|0))(\.(?1-9]\d*|0))$? Hmm.

Better approach: each part: either '0' or [1-9]\d*. So major: ([0-9]|[1-9]\d*?) Not.

Simplify: major: either 0 or starts with non-zero digit: ^(?:0|([1-9]\d*))$

So regex: ^(?:0|([1-9]\d*))\.(?:0|([1-9]\d*))\.(?:0|([1-9]\d*))$.

But Python regex: r'^0|([1-9]\d*)\.(?0|([1-9]\d*))\.(?0|([1-9]\d*))$' Not working.

Better: ^((?:0|[1-9]\d*))\.(?:(?:0|[1-9]\d*))\.(?:0|[1-9]\d*)$.

Actually: ^((?:0|[1-9]\d*))\.(?:(?:0|[1-9]\d*))\.(?:(?:0|[1-9]\d*))$ is not correct because the third part doesn't have an optional zero.

Better: ^((?:0|[1-9]\d*))\.(?:(?:0|[1-9]\d*))\.(?:(?:0|[1-9]\d*))$ but need to allow leading zeros in minor and patch? The regex must not allow leading zeros, so major: [0-9] but not leading zeros. So major: 0 or non-zero.

Thus regex: ^([1-9]\d*|0)\.([1-9]\d*|0)\.([1-9]\d*|0)$.

But the minor part: ([1-9]\d*|0). Actually minor must not start with zero except if it's 0. So [1-9]\d* allows digits starting non-zero. 0 is allowed but only as the value zero. So regex: ^([1-9]\d*|0)\.([1-9]\d*|0)\.([1-9]\d*|0)$.

Now we have three parts. So regex: ^([1-9]\d*|0)\.([1-9]\d*|0)\.([1-9]\d*|0)$.

Testing: "1.0.0": major "1", minor "0", patch "0": major: [1-9]d* includes 1? Yes. minor: 0 is allowed. So ok.

Testing "1.01.0": minor "01" has leading zero not allowed. So regex will not match.

Testing "0.1.0": major "0" allowed. ok.

Testing "0.0.0": major "0", minor "0", patch "0": allowed.

Testing "1.2.3": matches.

Testing "12.34.5": matches.

Testing "01.2.3": major "01" not allowed.

Thus regex matches.

But need to escape backslashes? In Python raw string, so r'^([1-9]\d*|0)\.([1-9]\d*|0)\.([1-9]\d*|0)$'.

Yes.

But we can simplify: ^([1-9]\d*|0)\.([1-9]\d*|0)\.([1-9]\d*|0)$.

One issue: The minor part has [1-9]\d*|0, but 0 as minor is allowed. Minor part must be either [1-9]\d* (non-leading zero) or 0.

Thus regex: ^([1-9]\d*|0)\.([1-9]\d*|0)\.([1-9]\d*|0)$

Thus answer: r'^([1-9]\d*|0)\.([1-9]\d*|0)\.([1-9]\d*|0)$'

Now, need to ensure it's correct. Let's check:

"001.0.0" would have major part "001" which fails because [1-9]d* starts with non-zero, not zero.

Thus okay.

Thus final answer: r'^([1-9]\d*|0)\.([1-9]\d*|0)\.([1-9]\d*|0)$'

But note: Python raw string with r'...'.

Thus I will output code block with that regex.

One nuance: use non-capturing groups? Not needed.

Thus final regex: r'^([1-9]\d*|0)\.([1-9]\d*|0)\.([1-9]\d*|0)$'

Yes.

Thus code block:
