<div align="center">

# Quantum Void Labs

### Systematic Crypto Market-Making Strategy · Full-Year Performance Tearsheet

**3 Oct 2025 → 26 Nov 2026 · 420 days · $1,000 → $8,618**

![Cumulative Return](https://img.shields.io/badge/Cumulative_Return-%2B761.9%25-00c853?style=for-the-badge)
![Sharpe](https://img.shields.io/badge/Sharpe-2.93-2962ff?style=for-the-badge)
![Sortino](https://img.shields.io/badge/Sortino-5.11-2962ff?style=for-the-badge)
![Calmar](https://img.shields.io/badge/Calmar-16.9-2962ff?style=for-the-badge)
![Max Drawdown](https://img.shields.io/badge/Max_Drawdown--32.6%25-ff6d00?style=for-the-badge)
![Winning Months](https://img.shields.io/badge/Winning_Months-92.9%25-00c853?style=for-the-badge)

**[📊 Open the full interactive tearsheet](https://donewiththedollar.github.io/quantumvoidlabs-quantstats/)** · [raw HTML](index.html)

<img src="assets/cumulative_returns.svg" width="92%" alt="Cumulative returns"/>

</div>

---

## Headline metrics

<table>
<tr>
<td valign="top" width="33%">

**Return**

| | |
|---|---:|
| Cumulative return | **+761.9%** |
| CAGR | 550.1% |
| 2025 (from 3 Oct) | +98.0% |
| 2026 (to 26 Nov) | +335.2% |
| Best month | +60.4% |
| Worst month | −10.0% |

</td>
<td valign="top" width="33%">

**Risk-adjusted**

| | |
|---|---:|
| Sharpe | **2.93** |
| Probabilistic Sharpe | 99.95% |
| Sortino | 5.11 |
| Calmar | 16.88 |
| Profit factor | 1.63 |
| Omega | 1.63 |

</td>
<td valign="top" width="33%">

**Risk**

| | |
|---|---:|
| Max drawdown | **−32.6%** |
| Longest drawdown | 79 days |
| Volatility (ann.) | 72.9% |
| Daily VaR | −5.7% |
| Expected shortfall | −7.3% |
| Worst day | −19.8% |

</td>
</tr>
</table>

| Consistency | |
|---|---:|
| Winning days | 57.6% |
| Winning months | **92.9%** |
| Winning quarters | 80.0% |
| Average up month | +19.9% |
| Average down month | −10.0% |
| Recovery factor | 7.54 |

## Drawdowns

| Started | Recovered | Depth | Days |
|---|---|---:|---:|
| 18 Jan 2026 | 6 Apr 2026 | −32.6% | 79 |
| 25 Jul 2026 | 23 Aug 2026 | −25.2% | 30 |

<div align="center">
<img src="assets/underwater.svg" width="49%" alt="Underwater plot"/>
<img src="assets/drawdown_periods.svg" width="49%" alt="Worst drawdown periods"/>
</div>

## Returns

<div align="center">
<img src="assets/monthly_heatmap.svg" width="49%" alt="Monthly returns heatmap"/>
<img src="assets/eoy_returns.svg" width="49%" alt="End-of-year returns"/>
<img src="assets/daily_returns.svg" width="49%" alt="Daily returns"/>
<img src="assets/returns_distribution.svg" width="49%" alt="Distribution of returns"/>
<img src="assets/log_returns.svg" width="49%" alt="Cumulative returns, log scale"/>
<img src="assets/monthly_distribution.svg" width="49%" alt="Distribution of monthly returns"/>
</div>

## Rolling statistics

<div align="center">
<img src="assets/rolling_sharpe.svg" width="32%" alt="Rolling Sharpe"/>
<img src="assets/rolling_sortino.svg" width="32%" alt="Rolling Sortino"/>
<img src="assets/rolling_volatility.svg" width="32%" alt="Rolling volatility"/>
</div>

---

## How this was produced

- **Strategy.** A two-sided, maker-first grid market-making strategy on a basket of 11 liquid USDT-margined perpetual futures, all running on one account with compounding.
- **Simulation.** A minute-by-minute replay of the strategy's production code and configuration over the full period, starting from a flat $1,000 account. 5,757 fills (92% maker).
- **Costs.** Maker fee 2 bps, taker fee 5.5 bps on every fill. Liquidation was modelled with a flat 0.5% maintenance margin. **Funding payments are not included.**
- **Statistics.** Daily returns on US Eastern days, with open positions marked at each day's close. Computed with QuantStats Pro (`quantstats metrics --periods 365`, risk-free rate 0%).

## Disclaimer

These are **hypothetical, simulated results from a backtest**, not results of live trading. Simulations cannot fully account for slippage, liquidity, funding, exchange outages or other real-world conditions, and past performance, simulated or actual, does not indicate future results. Leveraged crypto derivatives can lose more than the initial capital. Nothing here is investment advice or an offer to manage money.

<div align="center">
<sub>© Quantum Void Labs</sub>
</div>
