# How Does ESG-Focused R&D Influence the Cost of Equity and Debt for Japan's Technology Firms?

Group research project, 2026. Joint work with two co-authors (student IDs 5730935 and 5749621).

## Question

Most existing research treats ESG performance as a direct driver of financing costs. This project asks a narrower question: does ESG-oriented R&D spending specifically, rather than a general ESG score, change how equity and debt investors price a firm, and does the answer differ between the two? Japan is a useful setting because its bank-oriented financing system, where lending relies on close relationship banking rather than public disclosure, gives a reason to expect equity and debt markets to respond differently to the same signal.

## Approach

Two-way fixed effects panel regressions (firm and year fixed effects, standard errors clustered by firm) on Japanese technology and industrial firms, 2010 to 2025: 818 firm-years for the cost of equity model, 351 for cost of debt.

The main empirical challenge is that ESG-reporting firms aren't a random sample, they tend to be larger and older, which could confound the ESG-R&D effect with firm size and maturity. This is addressed in two stages: propensity score matching (1:3 nearest neighbour, 0.05 caliper) as a first pass, followed by entropy balancing as the primary identification strategy, which reweights control firms so their covariate means exactly match the treated group rather than just getting close. Both approaches are reported; entropy balancing is used for the main results since PSM left the debt model's post-matching balance above the standard threshold.

The models also test for a lagged effect, since institutional adoption of ESG signals plausibly takes time, comparing the contemporaneous effect against 1, 2, and 3 year lags. A heterogeneity analysis then decomposes the ESG score into its environmental, social, and governance components to see which one is actually driving any equity effect.

## Result

At baseline, ESG-R&D intensity has no significant effect on either financing cost. The picture changes once lags are introduced: the equity effect turns negative from Lag 1 onward and peaks at the two-year horizon (β = −0.122), a roughly 0.79 percentage point reduction in cost of equity per unit of ESG-R&D intensity relative to the sample mean, though it doesn't clear conventional significance thresholds. The debt effect stays flat, small, and statistically insignificant across every horizon tested. The pattern is consistent with Japan's relationship banks monitoring borrowers directly and having little use for a public ESG signal, while equity investors take roughly two years to price in a signal that only becomes credible once it's backed by sustained R&D spending. Decomposing by pillar, the social component of ESG drives the largest share of the equity effect.

## Repository contents

- `code/` — Stata and R scripts for the PSM matching, entropy balancing, and two-way fixed effects models
- `paper/` — full writeup, including the entropy balancing and propensity score diagnostics in the appendix

## Methods used

Two-way fixed effects, propensity score matching, entropy balancing, lagged panel specifications, heterogeneity analysis by ESG pillar.

## Co-authors

Student IDs 5730935 and 5749621. Uploaded here with their knowledge as a shared group submission.
