# Beta-Binomial Lab

An interactive study guide for §4.6.1–4.6.2 of Kevin P. Murphy, *Probabilistic Machine Learning: An Introduction*
(conjugate priors and the beta-binomial model: Bernoulli and binomial likelihoods, the beta prior, posterior updating by pseudo counts, MAP, posterior mean and variance, the posterior predictive, the marginal likelihood and mixtures of conjugate priors).

**Live:** https://isaackrallison.github.io/beta-binomial/

Every section has an **Explain it** box at four levels (Kid, High school, Undergrad, Grad / MLE), switchable globally from the top bar.

- **4.6–4.6.1 Conjugate priors:** Bayes' rule (Eq. 4.107) on a 2,001-point grid vs the closed-form beta update. Switch to "Draw your own" and paint any prior with the mouse: the grid posterior is still computed, but no beta matches it any more.
- **4.6.2.1 Bernoulli likelihood:** flip a coin with a hidden bias, hover to multiply the likelihood factor by factor, and shuffle the order to see that only N₁ and N₀ matter (Eq. 4.109). Linear or log scale.
- **4.6.2.2 Binomial likelihood:** Bin(y | N, θ) as bars over y next to the same numbers as a curve in θ. Drag θ; rescale both curves to area 1 and the binomial and Bernoulli likelihoods coincide (Eq. 4.110).
- **4.6.2.3 Beta prior:** shape Beta(a, b) with sliders or presets (uniform, Beta(2, 2), Jeffreys, Beta(20, 20), Beta(30, 10), …), with mean, mode, sd, equivalent sample size and the pseudo counts drawn as coins.
- **4.6.2.4 Posterior:** sequential updating one flip at a time. Earlier posteriors fade behind the current one, a stacked bar shows pseudo vs observed counts, and the chain Beta(a, b) →H→ Beta(a + 1, b) matches the batch update (Eqs. 4.112–4.114).
- **4.6.2.5 Example:** Fig. 4.10 rebuilt: Beta(2, 2) and uniform priors with N₁ = 4, N₀ = 1, likelihood on its own right axis, and an overlay showing the uniform-prior posterior is the rescaled likelihood (factor 1/p(D) = 30).
- **4.6.2.6 MAP:** log prior + log likelihood = log posterior (Eq. 4.118) with the argmax, the posterior with MAP, mean and MLE, and presets for add-one smoothing, MAP = MLE, the black swan (N₁ = 0) and three heads in a row.
- **4.6.2.7 Posterior mean:** a tug-of-war rope showing E[θ | D] = λm + (1 − λ)θ̂_mle (Eq. 4.124), plus the shrinkage path as N grows.
- **4.6.2.8 Posterior variance:** flip 10, 100 or 1,000 coins and watch the ±2 se band shrink; se vs N on log-log axes against the slope −½ approximation (Eqs. 4.126–4.128), and se vs θ̂.
- **4.6.2.9 Posterior predictive:** Fig. 4.11's tree of Laplace's rule of succession, walked flip by flip with the product of predictives, and Fig. 4.12: beta-binomial vs plug-in predictive for M future tosses, with a Monte Carlo check (sample θ, then y) and the three-heads black-swan case.
- **4.6.2.10 Marginal likelihood:** the area under prior × likelihood computed numerically and by Eq. 4.143, Bernoulli vs binomial, the chain-rule product of sequential predictives, and a clickable map of log p(D | a, b) over priors.
- **4.6.2.11 Mixtures of conjugate priors:** Fig. 4.13's casino coin, 0.5 Beta(20, 20) + 0.5 Beta(30, 10). Posterior mixing weights 0.346 / 0.654 (Eq. 4.148) and Pr(θ > 0.5 | D) = 0.9604 vs 0.8858 for a single Beta(20, 20) (Eq. 4.149), live as you add heads and tails.
- A 55-question quiz tagged by level and a cheat sheet.

Single self-contained `index.html`, no build step. Loads Google Fonts and MathJax from cdnjs. Every density, beta function (Lanczos log-gamma), incomplete beta (continued fraction), grid posterior, coin flip and Monte Carlo draw is computed live in the browser from seeded generators.
