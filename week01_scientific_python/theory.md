# Theory about probability and random variables

## Definitions

### Random Variable

A random variable is a function that assigns a real number to each outcome in a determined random experiment.
Example: rolling a fair six-sided die, the random variable X can take values {1, 2, 3, 4, 5, 6}.

### Probability Mass Function (PMF)

Used for discrete random variables, the PMF gives the probability that a discrete random variable is exactly equal to some value.

**Example:** For a fair six-sided die, the PMF is P(X=x) = 1/6 for x in {1, 2, 3, 4, 5, 6}.

### Probability Density Function (PDF)

Used for continuous random variables, the PDF describes the likelihood of a random variable to take on a particular value. The probability that the variable falls within a particular range is given by the integral of the PDF over that range.

**Example:** Given $f(x)$, the probability for a continuous random variable X to fall within the interval [a, b] is given by:
$$P(a \leq X \leq b) = \int_{a}^{b} f(x) dx$$

### Expected Values

The expected value (or mean) of a random variable gives a measure of the center of the distribution of the variable.

- For a discrete random variable X with PMF P(X=x):
$$E[X] = \sum_x x P(X=x)$$
- For a continuous random variable X with PDF f(x):
$$E[X] = \int_{-\infty}^{\infty} x f(x) dx$$

### Variance

Variance measures the spread of a random variable around its mean.

- For a discrete random variable X:
$$Var(X) = E[(X - E[X])^2] = \sum_x (x - E[X])^2 P(X=x)$$
- For a continuous random variable X:
$$Var(X) = E[(X - E[X])^2] = \int_{-\infty}^{\infty} (x - E[X])^2 f(x) dx$$

### Linearity

For any random variable X and constants a and b:
$$E[aX + b] = aE[X] + b$$
$$Var(aX + b) = a^2 Var(X)$$

## Practical Exercises

### Exercise 1

Given $X \sim Bernoulli(p)$, we know that, $P(X = 1) = p$ and $P(X = 0) = 1 - p$.

Then,

$$E[X] = \sum_x x P(X=x) = 1 * p + 0 * (1 - p)$$

$$E[X] = p$$

$$Var(X) = E[(X - E[X])^2]$$

$$Var(X) =  E[(X - p)^2]$$

$$Var(X) =  (1 - p)^2 * p + (0 - p)^2 * (1 - p)$$

$$Var(X) = (p^2 - 2p + 1)p + p^2(1 - p)$$

$$Var(X) = p^3 - 2p^2 + p + p^2 - p^3$$

$$Var(X) = p - p^2$$

$$Var(X) = p(1 - p)$$

### Exercise 2

If $Y = 3X - 2$, and $E[X] = p$ and $Var(X) = \sigma^2$, find $E[Y]$ and $Var(Y)$.

Let's start with the expected value:

$$E[Y] = E[3X - 2]$$

Due to the linearity property of expectation, we know that:
$$E[Y] = 3E[X] - 2$$
$$E[Y] = 3p - 2$$

Moving on, let's calculate the variance:

$$Var(Y) = Var(3X - 2)$$

Due to the linearity property of variance, we know that:
$$Var(Y) = 3^2 Var(X)$$
$$Var(Y) = 9\sigma^2$$
