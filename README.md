# Estimating Rare Market Losses with Monte Carlo Simulation

## Research Question

What is the probability that the S&P 500 experiences a drawdown of more than 10% from a previous peak within 20 trading days? Which Monte Carlo method can estimate this probability most efficiently?

## Motivation

Large financial losses are relatively uncommon, making their probabilities difficult to estimate accurately using standard simulation methods.

This project investigates whether variance reduction techniques can improve the precision of financial risk estimates under the same computational budget.

Unlike an analysis based only on final returns, a path-dependent drawdown measure captures temporary losses that may occur before the market recovers.

## Dataset

- S&P 500 historical daily index prices
- Source: Federal Reserve Economic Data (FRED)
- Daily log returns
- Simulation horizon: 20 trading days
- Risk event: drawdown exceeding 10%

[View the dataset](https://fred.stlouisfed.org/series/SP500)

## Methodology

The project considers three simulation approaches:

| Method | Approach |
|---|---|
| Standard Monte Carlo | Simulates independent market paths to estimate the probability of a large drawdown. |
| Antithetic Variables | Uses paired random inputs to investigate whether negatively dependent simulations reduce estimator variance. |
| Importance Sampling | Increases the frequency of rare loss scenarios and applies probability weights to correct for the modified sampling distribution. |

## Evaluation Framework

The comparison focuses on:

- Estimated probability of a large drawdown
- Estimator variance and standard error
- Confidence intervals
- Computational efficiency
- Sensitivity to simulation size
- Performance under equal simulation budgets

## Why It Matters

Estimating rare losses efficiently is relevant to portfolio risk management, stress testing and quantitative finance.

The project also illustrates why variance reduction methods must be evaluated carefully: their effectiveness depends on the structure of the problem and the choice of sampling distribution.

## Tools and Concepts

R, statistical simulation, probability theory, financial mathematics, variance reduction, Monte Carlo integration.

## Project Materials

[View the project presentation (PDF)](./Estimating%20Rare%20Losses%20with%20Monte%20Carlo%20Simulation.pdf)

## Project Context

Collaborative graduate coursework project for STAT 428 at the University of Illinois Urbana-Champaign.

This project is intended for academic research. Its estimates depend on the assumptions of the underlying market model and should not be interpreted as investment forecasts.
