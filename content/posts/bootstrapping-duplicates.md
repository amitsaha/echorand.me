## Setup

You have `n` rows and make `n` independent draws, each uniformly over the `n` rows. Focus on one particular row, say row 5.

## Probability row 5 is *missed*

- One draw misses row 5 with probability `(n-1)/n`.
- Draws are independent, so over all `n` draws:

$$P(\text{row 5 never drawn}) = \left(\frac{n-1}{n}\right)^n = \left(1 - \frac{1}{n}\right)^n$$

- By the standard limit $\lim_{n\to\infty}(1 - 1/n)^n = e^{-1}$:

$$P(\text{missed}) \to \frac{1}{e} \approx 0.368$$

## Flip it around

By symmetry this is the same for every row, so:

$$P(\text{a row appears at least once}) \to 1 - \frac{1}{e} \approx 0.632$$

and the expected number of distinct rows in a draw is

$$E[\text{distinct}] = n\left(1 - \frac{1}{n}\right)^n \to \left(1 - \frac{1}{e}\right) n \approx 0.632\,n$$

That's where the "about 63% distinct rows" figure comes from. The flip side: the expected number of *duplicate* observations (draws that copy a row already present) is $n - 0.632n = n/e \approx 0.368n$.

## The distribution of copy counts (nice bonus)

The number of copies of a given row is $\text{Binomial}(n, 1/n)$ — you get on average exactly 1 copy (n draws spread over n rows), and as $n \to \infty$ this converges to $\text{Poisson}(1)$:

$$P(\text{exactly } k \text{ copies}) \to \frac{e^{-1}}{k!}$$

so roughly: 37% of rows appear 0 times, 37% appear 1 time, 18% appear 2 times, 9% appear 3 times, and so on.

## Quick concrete check

For `n = 1000`: $(0.999)^{1000} \approx e^{-1.0005} \approx 0.368$ — so a draw contains ~632 distinct rows, ~368 duplicate observations, and the limit is already essentially reached. The approximation is excellent even for `n = 100` ($0.99^{100} \approx 0.366$).

One implication worth noting for your file: even though ~37% of rows are absent from any given draw, each draw still has *exactly* `n` rows total — the missing mass is replaced by duplicates. That's why each draw is a full-size pseudo-dataset rather than a random subset.

