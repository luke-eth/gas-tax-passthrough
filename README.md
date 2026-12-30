# gas-tax-passthrough
How much of Canada's 2025 carbon tax cut reached gas prices in Ontario, using Quebec as a comparison. 
# How much of the 2025 carbon tax cut reached drivers?

On April 1, 2025, Canada removed the consumer carbon price. This project estimates how much of that cut showed up in Ontario gas prices, using Montreal as a comparison because Quebec's prices were not directly affected by the change.

## Headline result
Using January to June 2025, Ontario prices fell about **17.9¢/L relative to Montreal** (95% CI: 15.2 to 20.5). Compared with a full pass-through benchmark of 19.9¢ (17.6¢ plus 13% HST), that is about **90% pass-through** (76% to 103%).

![Weekly gas prices](chart.png)

## Data
Natural Resources Canada weekly average retail prices for regular gasoline, 2024 and 2025, for Toronto, Ottawa and Montreal.

## Method
Difference-in-differences: `price ~ ontario * after`, with heteroskedasticity-robust (HC1) standard errors. The interaction term is the estimated effect of the cut. The week ending April 1, 2025 is counted as before the cut, since only one of its days came after.

## Robustness
| Check | Effect (¢/L) |
|---|---|
| Jan to Jun 2025 (headline) | -17.9 |
| All of 2024 and 2025 | -13.4 |
| Toronto vs Montreal, Jan to Jun 2025 | -17.3 |
| Ottawa vs Montreal, Jan to Jun 2025 | -18.4 |
| Fake cut in October 2024 (should be 0) | +5.0 |

## Limitations
- The fake-date test is not zero (95% CI: 1.5 to 8.6), so the Ontario-Montreal gap was not stable before the cut.
- The estimate depends on the time window.
- There is only one comparison city.
- Weekly prices are correlated over time, which HC1 errors ignore, so the confidence intervals are probably too narrow.
