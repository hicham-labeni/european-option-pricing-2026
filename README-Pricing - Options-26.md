# European Option Pricing & Implied Volatility

A European call is priced under the Black-Scholes framework using both the closed-form formula and Monte Carlo simulation under the risk-neutral measure. The repository also covers analytical Greeks, implied-volatility inversion, and numerical consistency checks.

The same reference trade is used throughout, so the analytical price, simulation result, risk sensitivities, and recovered volatility can be checked against one another.

## Key features

- Black-Scholes closed-form pricing for a European call
- Monte Carlo pricing under the risk-neutral measure
- Direct simulation of the terminal geometric Brownian motion distribution
- Analytical Delta, Gamma, Vega, and Theta
- Implied-volatility recovery using Brent's method
- Reproducible simulation through a fixed random seed
- Numerical consistency checks between analytical and simulation-based valuations

## Model setup

The reference trade is a European call without dividends. Assumptions: European exercise, constant volatility, a constant continuously compounded risk-free rate, geometric Brownian motion, frictionless markets, and risk-neutral pricing.

| Parameter | Value |
|---|---:|
| Spot \(S_0\) | 100 |
| Strike \(K\) | 100 |
| Maturity \(T\) | 1 year |
| Risk-free rate \(r\) | 5% |
| Volatility \(\sigma\) | 20% |
| Monte Carlo simulations \(M\) | 100,000 |

The Monte Carlo experiment uses seed 42. The payoff at maturity is

$$
(S_T-K)^+=\max(S_T-K,0).
$$

## Black-Scholes valuation

For a European call without dividends,

$$
C_{BS}=S_0\Phi(d_1)-Ke^{-rT}\Phi(d_2),
$$

with

$$
d_1=
\frac{\ln(S_0/K)+(r+\frac{1}{2}\sigma^2)T}
{\sigma\sqrt{T}},
\qquad
d_2=d_1-\sigma\sqrt{T}.
$$

Here, \(\Phi\) denotes the standard normal cumulative distribution function. The closed-form value is also the benchmark for the Monte Carlo estimate.

## Monte Carlo valuation

Under the risk-neutral measure, the terminal underlying price satisfies

$$
S_T=
S_0\exp\left[
\left(r-\frac{1}{2}\sigma^2\right)T
+\sigma\sqrt{T}Z
\right],
\qquad Z\sim\mathcal N(0,1).
$$

The discounted-payoff estimator is

$$
C_{MC}=
e^{-rT}\frac{1}{M}
\sum_{i=1}^{M}(S_T^{(i)}-K)^+.
$$

Since the payoff depends only on \(S_T\), the implementation samples the exact terminal distribution directly rather than discretising full paths.

## Risk sensitivities

The option's local risk is summarized by four analytical Greeks:

- **Delta** measures first-order sensitivity to the underlying price: \(\Delta=\Phi(d_1)\).
- **Gamma** measures the curvature of the price with respect to the underlying: \(\Gamma=\phi(d_1)/(S_0\sigma\sqrt{T})\).
- **Vega** measures sensitivity to volatility: \(Vega=S_0\phi(d_1)\sqrt{T}\).
- **Theta** measures sensitivity to the passage of time:

$$
\Theta=
-\frac{S_0\phi(d_1)\sigma}{2\sqrt{T}}
-rKe^{-rT}\Phi(d_2).
$$

The implemented Vega is \(\partial V/\partial\sigma=37.5240\) for a volatility change of `1.00`. This is **0.3752 per 1 vol point**. Theta is annualised.

## Implied volatility

Implied volatility is obtained by solving

$$
C_{BS}(\sigma)-C_{\text{market}}=0.
$$

The implementation uses Brent's root-finding method through SciPy. For validation, the reference price is generated at \(\sigma=20\%\) and inverted to recover the input volatility.

## Numerical validation

The analytical and numerical components are cross-checked using the fixed reference parameters.

| Quantity | Value |
|---|---:|
| \(d_1\) | 0.35 |
| \(d_2\) | 0.15 |
| Black-Scholes price | 10.4506 |
| Monte Carlo price | 10.4205 |
| Absolute difference | 0.0300 |
| Delta | 0.6368 |
| Gamma | 0.0188 |
| Vega \(\partial V/\partial\sigma\) | 37.5240 |
| Vega per 1 vol point | 0.3752 |
| Annual Theta | -6.4140 |
| Implied volatility | 20.00% |

The consistency checks verify the reference Black-Scholes quantities, agreement between analytical and Monte Carlo valuation within a numerical tolerance, and recovery of the original volatility through implied-volatility inversion.

## Installation and usage

Python 3.10 or later is recommended.

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
```

Run the standalone implementation:

```bash
python3 european_option_pricing.py
```

To work through the executed notebook, install Jupyter and open it locally:

```bash
python3 -m pip install jupyter
jupyter notebook european_option_pricing.ipynb
```

## Repository structure

```text
european-option-pricing/
├── european_option_pricing.ipynb  # Mathematical development and executed results
├── european_option_pricing.py     # Standalone pricing and validation workflow
├── README.md                      # Methodology and usage documentation
├── requirements.txt               # NumPy and SciPy dependencies
└── .gitignore                     # Local files excluded from version control
```

## Scope

The repository uses one non-dividend-paying European call under Black-Scholes, so every pricing, risk, and inversion result refers to the same reference trade.
