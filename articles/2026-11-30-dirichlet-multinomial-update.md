# One Simple Update for Many Categories: The Dirichlet Distribution

Imagine sorting a field sample into three kinds of seeds. You count each kind, but the field’s true composition is unknown. How should you turn those counts into a defensible estimate of the underlying proportions, while retaining uncertainty about the answer?

For a fixed set of mutually exclusive categories, the Dirichlet distribution offers a compact Bayesian model. Its particularly handy feature is conjugacy: after observing category counts under a multinomial model, you update the distribution by adding those counts to its parameters. The arithmetic is short. Understanding what it assumes, and what the result means, takes a little more care.

## A probability vector needs a probability distribution

For three seed categories, write their unknown proportions as

$$
\boldsymbol{p}=(p_1,p_2,p_3), \qquad p_i\geq 0, \qquad p_1+p_2+p_3=1.
$$

A plausible value of $\boldsymbol{p}$ is not three unrelated probabilities. The components must be nonnegative and sum to one. The Dirichlet distribution describes uncertainty over vectors that satisfy those constraints. It has a parameter vector $\boldsymbol{\alpha}=(\alpha_1,\ldots,\alpha_K)$, where every $\alpha_i>0$.

Its density is proportional to

$$
\prod_{i=1}^{K}p_i^{\alpha_i-1},
$$

on the probability simplex, the set of valid probability vectors. The normalization factor makes the density integrate to one. For our purposes, the key summary is $\alpha_0=\sum_i\alpha_i$. The prior mean of component $i$ is $\alpha_i/\alpha_0$.

The parameters are sometimes described as prior counts or pseudo-counts. That language is useful intuition, not a claim that the prior literally contains observations. Its consequences depend on the entire model, including the chosen categories and sampling assumptions.

## Why adding counts works

Suppose each observation independently falls into one of $K$ categories with probabilities $\boldsymbol{p}$. Let $n_i$ be the observed count in category $i$, and let $N=\sum_i n_i$. The multinomial likelihood, apart from its count-dependent coefficient, is

$$
L(\boldsymbol{p})\propto\prod_{i=1}^{K}p_i^{n_i}.
$$

Bayes’ rule multiplies this likelihood by the Dirichlet prior density. The exponents combine category by category:

$$
\left(\prod_i p_i^{\alpha_i-1}\right)
\left(\prod_i p_i^{n_i}\right)
=\prod_i p_i^{\alpha_i+n_i-1}.
$$

That is the kernel of another Dirichlet distribution, so

$$
\boldsymbol{p}\mid\boldsymbol{n}\sim
\operatorname{Dirichlet}(\alpha_1+n_1,\ldots,\alpha_K+n_K).
$$

This is the conjugacy shortcut: the posterior has the same distribution family as the prior, with counts added to its parameters. It avoids numerical integration for this model. It does not mean every Bayesian problem has a similarly simple update.

## A worked seed-count example

Suppose a botanist classifies 25 seeds into three categories. The observed counts are 12, 8, and 5. Before examining this sample, the botanist uses a symmetric prior

$$
\boldsymbol{p}\sim\operatorname{Dirichlet}(2,2,2).
$$

The prior total is $2+2+2=6$, and each category has prior mean $2/6=1/3$. Updating is direct:

$$
\boldsymbol{\alpha}_{\mathrm{post}}=(2+12,2+8,2+5)=(14,10,7).
$$

The posterior parameter total is $14+10+7=31$. Therefore, the posterior means are

$$
\left(\frac{14}{31},\frac{10}{31},\frac{7}{31}\right)
\approx(0.4516,0.3226,0.2258).
$$

They sum to one because $(14+10+7)/31=31/31=1$. These are posterior means for the unknown proportions, not a prediction that the next 31 seeds will have those exact counts. Under the assumed model, the probability that the next seed is in category three is its posterior mean, $7/31\approx0.2258$.

The posterior retains uncertainty, too. Each one-category marginal has a beta distribution. For category three,

$$
p_3\mid\boldsymbol{n}\sim\operatorname{Beta}(7,14+10)
=\operatorname{Beta}(7,24).
$$

Its mean is $7/(7+24)=7/31$, matching the corresponding Dirichlet mean. A credible interval could be calculated from that beta distribution. The mean alone does not say how concentrated the posterior is, nor does it establish that one category truly dominates another.

## Marginals and useful visual checks

For any component $i$ of a Dirichlet vector, the marginal distribution is

$$
p_i\sim\operatorname{Beta}\left(\alpha_i,\sum_{j\ne i}\alpha_j\right).
$$

This gives a convenient route to individual uncertainty summaries, such as credible intervals. But the marginal distributions are not independent: increasing one component leaves less probability available to the others. Looking at three intervals separately does not capture the full joint shape of the posterior on the simplex.

A practical visualization can help communicate observed counts or proportions. For example, a histogram can show the distribution of a numeric measurement, and a scatter plot can show the relationship between two numeric columns. These plots can reveal data-quality problems or patterns worth investigating. They do not, by themselves, display a Dirichlet posterior or perform a Bayesian update. Keep the distinction between a plot of recorded measurements and a plot of modeled uncertainty explicit.

## When the shortcut is appropriate

The update is appropriate when the categories are defined in advance, each observation belongs to exactly one category, and the observations can reasonably be modeled as independent draws with a shared probability vector. The model treats the category probabilities as constant over the observations. It also assumes that the recorded classifications accurately represent the categories of interest.

Those assumptions can fail in ordinary research. Sampling may be clustered, selection may favor some categories, observers may misclassify observations, or the underlying proportions may change over time. Repeated measurements on the same subject are not automatically independent draws. For such data, adding counts may still produce a number, but that number may not answer the scientific question well. A hierarchical, time-varying, or measurement-error model may be more appropriate.

The prior matters as well. A symmetric prior treats categories equally before data arrive, but its total concentration controls how strongly those prior expectations influence the posterior. For a Dirichlet prior, the posterior mean can be written as

$$
\mathbb{E}[p_i\mid\boldsymbol{n}]
=\frac{\alpha_i+n_i}{\alpha_0+N}.
$$

In the example, category one’s posterior mean is $14/31$, a weighted combination of its prior mean $1/3$ and its observed fraction $12/25$. It is not generally identical to the observed fraction. Reporting the prior, counts, posterior parameters, and uncertainty summaries makes this modeling choice easier to inspect and reproduce.

## Common mistakes to avoid

**Treating pseudo-counts as literal observations.** They summarize a prior distribution. Explain their role and justify the prior rather than implying that data were collected when they were not.

**Forgetting the shared total.** A Dirichlet draw is a vector whose entries sum to one. The components cannot vary independently, even though their marginal distributions are beta distributions.

**Confusing a posterior mean with certainty.** A mean is a point summary. Two posteriors can have similar means and different uncertainty. Use an interval or the joint posterior when the question requires uncertainty.

**Applying the model to counts with a different sampling process.** Multinomial conjugacy does not repair biased sampling, dependence, changing probabilities, or ambiguous categories. Those are design and model questions, not arithmetic errors.

**Assuming a convenient prior solves every problem.** Conjugacy is useful because it produces an exact update for this likelihood-prior pair. Many realistic models lack a conjugate prior and need other computational methods, such as numerical approximation or simulation.

## Small exercises, with answers

1. A two-category study uses prior $\operatorname{Dirichlet}(3,1)$ and observes counts $(4,2)$. What is the posterior mean for category one?

   **Answer:** The posterior is $\operatorname{Dirichlet}(7,3)$, so the mean is $7/10$.

2. In the seed example, what is the marginal posterior for category two?

   **Answer:** Its parameter is 10 and the other posterior parameters sum to $14+7=21$, so it is $\operatorname{Beta}(10,21)$.

3. If the seed observations came from several highly connected patches, what should you check before treating all 25 as independent draws?

   **Answer:** Check whether observations within patches are dependent or whether patches were sampled with unequal probabilities. If so, a simple multinomial model may understate uncertainty or misrepresent the sampling process.

The Dirichlet-multinomial update is a small piece of arithmetic with a useful conceptual payoff: it makes explicit how prior information and observed counts combine, while preserving uncertainty about a whole probability vector. Use the shortcut when its assumptions fit, report what went into it, and resist asking a clean formula to compensate for a messy sampling design.

---

Published 2026-11-30.

**Source:** Think Bayes- Bayesian Statistics in Python, 2nd Edition, section **0.10368 Now, we could choose a prior for the prevalences and do a Bayesian**.

This is an original explanatory note; the source book is not redistributed.
