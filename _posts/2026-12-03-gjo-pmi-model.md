---
title: "Forecasting Purchasing Managers' Indices"
date: 2026-12-03
permalink: /posts/2026/12/gjo-pmi-model/
excerpt: "A model and reasoning to answer Good Judgment Open's PMI questions."
mathjax: true
tags:
  - forecasting
  - time series
  - R
---

The academic political science literature I have been exposed to (and am attempting to contribute to) during my time in a PhD is quite focused on causal inference. Scholars scan current events looking for plausible shocks or run experiments to test their hypotheses.

That said, the analytical skills I've picked up in graduate school can help me develop and test predictions, which sounds quite a bit more useful in just about any other setting besides academic research. I read Philip Tetlock's Superforecasting and decided to try my hand at some questions on Good Judgment Open. The website poses a variety of questions, most of which ask forecasters to assign probabilities to an exhaustive list of outcomes. I like the idea of keeping a record of predictions and being able to adjust them as new information comes in. Also, I appreciate not needing to put money on the line, given my PhD stipend-level income. Instead, performances are evaluated using a Brier Score, which is effectively the difference between the probabilities I assign and what happens squared (so both high and low errors are captured). Lower values mean probabilities were more accurate.

The first questions I answered came from the Purchasing Managers' Indices (PMI) Challenge. The table below shows, for each question, the country, end date, and PMI category. I'll go into more detail later, but manufacturing combines new orders, output, employment, delivery times, and inventories, while services tracks only the volume of business activity.

| Country        | PMI                     | Reference month | Question closes   |
|------------------|-------------------|------------------|------------------|
| Australia      | Manufacturing, Services | January 2027    | January 31, 2027  |
| Brazil         | Manufacturing, Services | February 2027   | February 28, 2027 |
| Canada         | Manufacturing, Services | January 2027    | January 31, 2027  |
| France         | Manufacturing, Services | March 2027      | March 31, 2027    |
| Germany        | Manufacturing, Services | March 2027      | March 31, 2027    |
| Italy          | Manufacturing, Services | January 2027    | January 31, 2027  |
| Japan          | Manufacturing, Services | February 2027   | February 28, 2027 |
| Mexico         | Manufacturing           | February 2027   | February 28, 2027 |
| South Korea    | Manufacturing           | February 2027   | February 28, 2027 |
| Spain          | Manufacturing, Services | February 2027   | February 28, 2027 |
| United Kingdom | Manufacturing, Services | February 2027   | February 28, 2027 |
| Vietnam        | Manufacturing           | January 2027    | January 31, 2027  |

## What a PMI is and how it's measured

To correctly predict a PMI, one must first understand the components that produce it. The PMI comes from S&P and is a continuous variable that ranges from 0-100, where below 50 signals contraction, above 50 signals expansion, and 50 is neutral [(S&P Global 2026)](https://www.spglobal.com/market-intelligence/en/solutions/products/pmi). Each index is the percentage of firms reporting an increase over the previous month plus half the percentage reporting no change, so a reading of 50 means as many firms reported an increase as a decrease.

The PMI comes from surveys of senior purchasing executives, which are processed by economists at S&P. After processing the surveys, S&P builds headline indices for manufacturing and services PMIs. These PMIs have different components. The manufacturing PMI is a weighted average of the following five indices:

| Index | Weight |
|-------------------------------------------------|-----------------------|
| New orders | 30% |
| Output | 25% |
| Employment | 20% |
| Suppliers' delivery times (inverted: longer delivery times raise the index) | 15% |
| Stocks of purchases | 10% |

Source: [S&P Mexico Manufacturing PMI November 2026](https://www.pmi.spglobal.com/Public/Home/PressRelease/f7a8a464af554531ae7e75884a00aa02)

The index covers both present (output, employment) and future (new orders) production, so predicting it requires considering both. In normal times, slower deliveries signal suppliers stretched by strong demand, which is why S&P counts them as a positive. Shipping disruptions also slow deliveries, though, and can lift the PMI even when demand is weak.

The services PMI is derived from a single question about the volume of business activity compared to the previous month.

## How predictions are built

I proceed with an inside/outside view framework developed in Philip Tetlock's Superforecasting. The outside view accounts for historical, base-rate style thinking to set a baseline view for each prediction. The inside view takes this baseline and adds case-specific measures that I think would help inform a prediction. A corollary to this thinking is that the outside view develops a prior in a Bayesian setting, whereas the inside view adds information to develop a posterior.

A natural starting place for PMIs, which are repeated measures taken over time, is an autoregression. Autoregression basically uses previous data as the starting point to predict future events, and allows for different previous time periods to be weighted differently in the final prediction. Formally, I treat each month's index as a deviation from the long-run average that decays over time. If a given country's index is $$x_t$$ for a month and the long-run average is $$\mu$$, the forecast $$h$$ months ahead is

$$
\hat x_{t+ h} = \mu + b_h(x_t - \mu)
$$

Where $$b_h$$ is the share of today's deviation that survives $$h$$ months.

Most economic forecasts, including PMIs, start with a first-order autoregression, where each month keeps a fixed share $$\phi$$ of the previous month's deviation. A study conducted by mathematicians at Imperial College London found that first-order autoregressions were best, even compared to sophisticated alternative specifications (Nason and Wei 2022, 1785). However, because I'm building these models to predict outcomes 3-5 months in advance, I estimate $$b_h$$ directly for each country at each month, allowing for $$h$$ to shift by month based on the data itself. Overlapping country and month windows can yield serial correlation, so I correct for that using Newey-West standard errors with $$h$$ lags (Newey and West 1987).

The estimate for each country and PMI type is based on many overlapping windows over time and across countries. I use partial pooling to balance treating each country-period as unique and treating all the data as coming from one data generating process. To implement this, I build a random-effects model on a panel across countries over time with PMI data from as far back as 2008. The model estimates how much the PMI varies empirically, so that each country's estimate moves towards the panel mean as a function of its own uncertainty. In short, a country with a precise $$b_h$$ coefficient will keep most of it, while a country with an imprecise series will revert to the panel-wide $$b_h$$.

## Manufacturing PMIs are more persistent than services PMIs

Compiling these estimates, I first noticed that deviations of manufacturing PMIs persist in the model much longer than services PMIs. Specifically, 93% of a country's manufacturing PMI deviation at $$t+1$$ persists from time $$t$$, while 76% of a services PMI deviation holds. So, in concrete terms, if a manufacturing PMI is 2 points above average, the model expects it to be 1.9 points above average one month later, while a 2-point deviation in services PMI would yield an expectation of 1.5 points above. The graph shows a much more rapid decay of services PMI over time.

<figure><img src="/images/posts/gjo-pmi-model/persistence.png" alt="Line chart: the share of a PMI deviation remaining after one to five months falls from 93 to 67 percent for manufacturing and from 76 to 21 percent for services." width="100%"/></figure>

On an economic theory level, this makes some sense. Manufacturing businesses are slower moving and slower to respond than services businesses, and some of the components of the manufacturing measure like delivery times and stocks of purchases would be expected to be rather stable. One would also expect more stability in a measure that is derived from more components, like the manufacturing PMI is.

## Candidate measures I didn't include in the final outside models

I considered the following measures as possible predictors, but they failed to add much to the random-effects model using historical PMIs:

- Interest rates: Using US data, changes in short-term rates lead the manufacturing PMI by about 11 months (Joseph, Larrain, and Turner 2011, 215). However, country-level interest rates did not meaningfully affect the accuracy of PMI predictions during the panel.

- Seasonality: The PMI series are already seasonally adjusted, and extra adjustments did not produce any inferences of note.

- Business and/or consumer confidence surveys: The services PMI tracks closely to business and consumer confidence surveys in the same month, but they do not improve forecasts 4 or 5 months into the future, except for a small improvement in Brazil.

## The inside view

Each country's report includes information that is difficult to measure and add to a statistical model. This information usually falls into two types. First, it flags cases where long delivery times inflate manufacturing PMIs, as one would expect backlogs to ease and PMIs to subsequently decrease. In that case, inside information would shift future expectations downward.

Second, geopolitical and other country-specific risks are added. This information is gathered by scanning a variety of news sources for stories about conflict or trade negotiations that could reasonably influence manufacturing or services PMIs.

Inside information enters into the model as a single scalar that moves the mean yielded by the random-effects model up or down.

## Building uncertainty bounds

I needed to build a full distribution of potential PMIs to answer the binned probability question posed by GJO. To do this, I use a Student's $$t$$ distribution, which modifies the standard normal distribution to have fatter tails, weighting extreme events as more likely to account for the uncertainty associated with complicated economic phenomena. I use the forecast's mean as the center of a Student's $$t$$ distribution with 5 degrees of freedom, modify its standard deviation to match the model's, and derive each bin's probability as the area under the curve of each bin's bounds.

<figure><img src="/images/posts/gjo-pmi-model/t-example-1.png" alt="A t distribution centered at 49.3 split into two-point bins, with the probability of each bin printed above it; the 48 to 50 bin holds 45 percent." width="100%"/></figure>

A perfectly calibrated model assigns a probability of each event happening exactly the proportion of that event taking place, i.e. an event with a 20% forecast happens 20% of the time, an event with a 40% forecast happens 40% of the time, etc.

<figure><img src="/images/posts/gjo-pmi-model/calibration-1.png" alt="Calibration plot: observed against predicted bin probabilities for manufacturing and services, both close to the 45-degree line." width="100%"/></figure>

I backtest by refitting the model with one year removed, forecasting, for each month of that year, three to five months ahead. I did this for each year from 2016 to 2026, except for the COVID years of 2020 and 2021. In doing so, I found my model for services PMI to be overconfident, predicting PMIs within the 50% confidence interval just 41% of the time. So, I added a 1.2x spread to widen the predicted values.

## Workflow

Each question is contained in a folder, which includes the country's PMI history and current events. There is a shared model file that each country's report draws from, so that a model adjustment immediately changes the analysis of all other countries. When new PMIs are released, which takes place early in every month, I append the new data and reanalyze. I also have LLMs periodically scour news sources for information to adjust the inside view.

I set up this workflow with Claude Code, which automates the code writing and information gathering process. I was the final decision maker for each analysis step and found the assistant helpful in increasing the scale of my work.

## Why predicting PMIs matters

PMIs are a widely used measure of business health. A well-calibrated model that predicts PMIs can help one anticipate related indicators like GDP and identify when a released PMI significantly differs from expectations. The second point matters because US stock markets move based on unexpected shifts in macroeconomic variables [(Brenner, Pasquariello, and Subrahmanyam 2009)](https://pages.stern.nyu.edu/~mbrenner/research/brenner_pasquariello_subrahmanyam_jfqa.pdf). Because S&P uses the same method to build PMIs in each country, forecasting them well can give insight into which countries are gaining and losing economic momentum in the coming months.
