# Task 6: Supplier Risk Review and Tabletop Exercise

## Step 5 – Estimate the money at risk

### Method
I used the six risks in `risks.csv` and followed `review_rules.md`.

- Each risk can happen at most once in a year.
- The loss amount for each risk follows a lognormal distribution.
- The supplied low and high losses were treated as the 5th and 95th percentiles of that distribution.
- For each risk, I simulated whether it happened in each year using its stated annual probability. If it happened, I generated a loss from the calibrated lognormal distribution.
- I simulated **200,000 years** using a fixed random seed (`20261228`) so the results can be reproduced.
- “1-in-20-year loss” is reported as the **95th percentile of annual loss**.

### Results by risk

| Risk   | Chance/year   | Low loss   | High loss   | Average yearly loss (simulation)   | 95th percentile annual loss   |
|:-------|:--------------|:-----------|:------------|:-----------------------------------|:------------------------------|
| R1     | 12%           | ₹600,000   | ₹4,200,000  | ₹229,539                           | ₹1,819,281                    |
| R2     | 35%           | ₹150,000   | ₹1,400,000  | ₹200,636                           | ₹945,302                      |
| R3     | 8%            | ₹2,500,000 | ₹14,000,000 | ₹540,904                           | ₹4,966,112                    |
| R4     | 25%           | ₹50,000    | ₹600,000    | ₹57,993                            | ₹328,996                      |
| R5     | 10%           | ₹400,000   | ₹6,000,000  | ₹221,304                           | ₹1,566,747                    |
| R6     | 20%           | ₹80,000    | ₹900,000    | ₹70,179                            | ₹438,477                      |

### Portfolio result
Across all six risks combined:

- **Average total loss per year:** ₹1,320,554
- **1-in-20-year (95th percentile) total annual loss:** ₹6,383,046

The portfolio result is calculated by adding the simulated annual losses for all six risks in each simulated year, then calculating the average and 95th percentile of those yearly totals.

### Three largest risks by average yearly loss
1. **R3 – Booking system unavailable and backup fails:** highest simulated average yearly loss.
2. **R1 – Sandesh SMS loses message records.**
3. **R5 – CamVaani recorder used to reach the depot network.**

These are the three risks to prioritise for financial exposure. R3 is especially important because its potential loss range is large, even though its annual probability is lower than some other risks.

### Important interpretation
The 95th percentile for an individual risk is not the same as the portfolio 95th percentile. The portfolio figure is calculated from the combined yearly outcomes, including years when more than one risk occurs. Simulation results are estimates and can vary slightly if a different random seed or number of simulated years is used.
