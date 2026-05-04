---
title: Random Variable
created: 2026-05-04
updated: 2026-05-04
type: concept
tags: [concept/random-variable, concept/foundational]
sources: [raw/papers/wasserman-all-of-statistics-2004.txt]
---

# Random Variable

A **random variable (RV)** is a function that assigns a real number to each outcome in a sample space.

## Definition

Formally, a random variable X is a measurable function from a sample space Ω to the real numbers ℝ.

## Types

- **Discrete random variable:** Takes countable values (e.g., Bernoulli, Binomial, Poisson)
- **Continuous random variable:** Takes values in an interval (e.g., Normal, Exponential)

## Distribution

The distribution of a random variable describes the probabilities of its possible values. For discrete RVs, this is given by a probability mass function (PMF). For continuous RVs, it's given by a probability density function (PDF).

## Important Examples

- **Bernoulli:** X ~ Bernoulli(p), P(X=1)=p, P(X=0)=1-p
- **Binomial:** X ~ Binomial(n,p)
- **Normal:** X ~ N(μ,σ²)

## Related Concepts

- [[Probability Distribution]]
- [[Expectation]]
- [[Variance]]
- [[Probability Density Function]]

^[raw/papers/wasserman-all-of-statistics-2004.txt]
