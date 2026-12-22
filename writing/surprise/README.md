# Information Theory: Defining Surprise

Let's say you lived in Chicago and woke up to find snow outside your bedroom window. If you had not checked a forecast, you would likely be surprised to see it there, given that only [~8%](https://currentresults.com/Weather/Illinois/Places/chicago-snowfall-totals-snow-accumulation-averages.php) of days in Chicago annually have fresh snowfall. Let's now say you lived in San Francisco and woke up to find snow. Then, you would truly be surprised since it hasn't snowed since [1976](https://www.wunderground.com/cat6/how-rare-snowfall-sea-level-california). It sort of seems from this silly example, that we can define some numerical function to tell us how surprised we should be given some event that has occurred.

Let's think about what sort of properties we want this function to have and then build up to trying to find the function. A surprise function $I(x)$, for any event with probability $x$, should abide by these properties:

1. Surprise should be non-negative. Indeed, in all these examples it's impossible for us to be negatively surprised. Even if something was completely expected, like a light turning on when flipping a switch, we at least have $0$ surprise.

2. The lower the probability for a particular event, the higher our surprise should be at witnessing it.

3. If two independent events occur, our total surprise at witnessing them should be equivalent to the sum of witnessing each individually. I.e. if the events have probabilities $x$ and $y$, both occur with probability $xy$, so

   $$
   I(xy) = I(x) + I(y).
   $$

   Let's try to motivate this. Us waking up to snow (event $A$) and our toothpaste running out this morning (event $B$) are statistically independent events. Indeed, ${P(A \mid B)} = P(A)$, ${P(B \mid A)} = P(B)$ (if $P(A)$ and $P(B)$ are positive, either one of these implies the other), and $P(A \cap B) = P(A)P(B).$ Thus, when we witness the first event of snow it doesn't increase or decrease the probability of the second event, so witnessing the second brings new, fresh surprise.

Let's start by focusing on point (3), that gives the most insight into the structure of the function we want to create. We seek to create a continuous function of the form $I : (0,1] \to \mathbb{R}$ s.t.

$$
I(xy) = I(x) + I(y).
$$

We can (arbitrarily for now) similarly define

$$
f(x) = I(e^{-x}).
$$

Since $e^{-x}$ must lie in $(0,1]$, the domain of $f$ is $[0,\infty)$, and since we don't know the form of $I$ the only bound we can give to the range is $\mathbb{R}$.

Note that $f(x)$ has the linearity property that we can play with that $I(x)$ does not. Namely,

$$
\begin{aligned}
f(x + y) &= I(e^{-x-y}) \\
&= I(e^{-x} e^{-y}) \\
&= I(e^{-x}) + I(e^{-y}) \\
&= f(x) + f(y).
\end{aligned}
$$

Now consider the set of all coefficients that give $f(x)$ the scalar linearity property i.e. the set

$$
S = \{a \in [0,\infty) \ \text{ s.t. } \ f(ax) = af(x) \ \text{ for all } x \in [0,\infty)\}.
$$

We note that $1 \in S$ and that $0 \in S$ since

$$
f(0) = I(1) = 0
$$

since an event that's completely expected should have no surprise.

Next, we seek to prove by induction that all natural numbers are in $S$, i.e. $\mathbb{N} \subset S$.

Suppose the case for $n$ holds, i.e. it's true that for $n \in \mathbb{N}$

$$
f(nx) = nf(x).
$$

Then, note that

$$
\begin{aligned}
f((n + 1)x) &= f(nx + x) \\
&= f(nx) + f(x) \\
&= nf(x) + f(x) \\
&= (n+1)f(x),
\end{aligned}
$$

which by induction implies that this must hold for all natural numbers.

Using similar arguments, we can show that this not only holds for natural numbers but for all positive rationals as well ($\mathbb{Q}^+$) (for $a,b \in S$ with $b \neq 0$

$$
\begin{aligned}
f\left(\frac{a}{b}x\right) &= f\left(a \cdot \frac{x}{b}\right) \\
&= a f\left(\frac{1}{b}x\right) \\
&= \frac{a}{b} f(x)).
\end{aligned}
$$

Next, we extend this to all real $x \in [0,\infty)$. Suppose we fix a constant $c = f(1)$. Then, for any positive rational $q$,

$$
f(q) = f(q \cdot 1) = qf(1) = cq.
$$

Now take a sequence of positive rationals $q_n \to x$. Since $I$ is continuous, $f$ is as well, so

$$
f(x) = \lim_{n \to \infty} f(q_n) = \lim_{n \to \infty} cq_n = cx,
$$

so we have that $f(x) = cx$ for all $x \in [0,\infty)$.

So, if it holds for all $x \in [0,\infty)$ this must also hold for $-\ln x$ with $x \in (0,1]$, since then $-\ln x \geq 0$. Then, we have

$$
f(-\ln x) = -c \ln x
$$

and note that

$$
f(-\ln x) = I(e^{\ln x}) = I(x).
$$

Thus, $I(x)$ takes the form $-c \ln x$. Here $c = f(1) = I(e^{-1}) > 0$, since an event with probability $e^{-1}$ is less likely than a certain one and so must be more surprising. The constant $c$ just sets the base of the logarithm, so we can take $c = 1$ to get $I(x) = -\ln x$.

The graph of $-\ln(x)$ intuitively has what we desire:

![Plot of I(x) = -ln(x): surprise is large for events with probability near 0 and falls to 0 at probability 1.](assets/surprise.png)

As something grows more likely, its surprise decreases, the graph is non-negative everywhere, and we showed its additive property. We will later use this proof of information as a means of motivating cross entropy loss, KL-divergence, their relation and its relation to maximum likelihood estimation.
