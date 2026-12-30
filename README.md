# Real Buyers or Day Traders? Delivery Volume and Stock Returns in India

NSE reports how much of each stock's daily volume ends in delivery (shares kept) rather than being closed out the same day. This paper tests whether unusually high delivery predicts higher returns, and whether the effect survives trading costs.

**Status:** Rules fixed on 30 December 2026. No results calculated yet.

## Design

| | |
|---|---|
| Main test period | January 2003 to June 2019 |
| Later period | 2020 to 2026, reported separately because an earlier project used this data |
| Stocks | 300 most traded NSE stocks, re-selected every month, including those later delisted |
| Main tests | Weekly portfolio sorts and Fama-MacBeth regressions |
| Pass mark | t-statistic of at least 3 in both tests |
| Costs | 0.20% per side in the main case |

The hypotheses, tests and pass marks were written before looking at any result: [RESEARCH_RULES.md](RESEARCH_RULES.md). Results will be reported whether they support the idea or not.

## Related work

The idea comes from [NSE Alpha](https://github.com/sachin23-an/nse-alpha-signal), where delivery data improved a market-neutral signal. The rules file was first committed there on 30 December 2026 and then moved here.

## Author

Sachin Kumar, B.S. in Data Science and Applications, IIT Madras
