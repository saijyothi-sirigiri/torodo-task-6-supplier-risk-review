# Task 6: Supplier Risk Review and Tabletop Exercise

## Step 6 – Select security measures within the first-year budget

### Budget decision
The first-year budget is **₹12,00,000**. I selected measures **F2, F3, F4, F5 and F6**.

- **Total selected cost:** ₹1,160,000
- **Budget remaining:** ₹40,000
- The selection covers all six listed risks.
- No selected measure exceeds the budget.

### Selected measures

| ID   | Selected measure                                             | First-year cost   | Risk      | Estimated effect   | Time     |
|:-----|:-------------------------------------------------------------|:------------------|:----------|:-------------------|:---------|
| F2   | CloudKuteer restore test twice a year                        | ₹350,000          | R3        | 60%                | 6 weeks  |
| F3   | Separate recorder network; remote access only when requested | ₹420,000          | R5        | 80%                | 8 weeks  |
| F4   | Safe file sharing for audit and salary files                 | ₹90,000           | R4        | 75%                | 3 weeks  |
| F5   | Shorter message storage through contract change              | ₹60,000           | R1        | 50%                | 12 weeks |
| F6   | Second step for Booking Console                              | ₹240,000          | R2 and R6 | 60%                | 6 weeks  |

### Expected effect on the risks

The baseline expected yearly loss values below use the simple calculation required in the task: annual chance × midpoint of low and high loss. Where a measure affects a risk, its stated percentage reduction is applied to that risk's expected loss.

| Risk   | Description                                     | Baseline expected yearly loss   | Measure effect   | Expected loss reduction   | Residual expected yearly loss   |
|:-------|:------------------------------------------------|:--------------------------------|:-----------------|:--------------------------|:--------------------------------|
| R1     | Sandesh SMS message-record loss                 | ₹288,000                        | 50%              | ₹144,000                  | ₹144,000                        |
| R2     | Shared Ghar Helpdesk login                      | ₹271,250                        | 60%              | ₹162,750                  | ₹108,500                        |
| R3     | Booking outage and failed backup                | ₹660,000                        | 60%              | ₹396,000                  | ₹264,000                        |
| R4     | Salary files sent to wrong person               | ₹81,250                         | 75%              | ₹60,938                   | ₹20,312                         |
| R5     | CamVaani recorder used to reach depot network   | ₹320,000                        | 80%              | ₹256,000                  | ₹64,000                         |
| R6     | Marketing-mail password used in Booking Console | ₹98,000                         | 60%              | ₹58,800                   | ₹39,200                         |

- **Baseline expected yearly loss across all risks:** ₹1,718,500
- **Estimated yearly loss reduction:** ₹1,078,488
- **Estimated residual expected yearly loss after selected measures:** ₹640,012

### Why these measures were selected
- **F2** addresses the untested CloudKuteer restore process and reduces the booking outage/backup-failure risk (R3).
- **F3** isolates the CamVaani recorder network and limits remote access, addressing R5.
- **F4** replaces unsafe email handling for salary and audit files, addressing R4.
- **F5** shortens Sandesh SMS message retention through a contract change, addressing R1.
- **F6** adds a second step to Booking Console and addresses both shared/helpdesk access and password-reuse risks (R2 and R6).

This is a strong budget fit because it covers every risk and has the largest estimated reduction among the combinations of the listed measures that fit within ₹12,00,000, using the supplied risk probabilities, loss midpoints and measure-effect percentages.

### Why the other measures were not selected
- **F1 – Own login and second step for each helpdesk agent:** Not selected because F6 already reduces R2 and also covers R6. F1 could further reduce R2, but its additional benefit does not beat the chosen portfolio under the fixed budget.
- **F7 – New security monitoring product:** Not selected because its ₹24,00,000 cost alone exceeds the entire first-year budget.
- **F8 – Yearly supplier review:** Not selected because its 15% effect on R1 and R5 is weaker than the selected targeted controls F5 and F3. The budget is better used on controls for the other risks as well.

### Assumptions and implementation note
The measure-effect percentages are treated as reductions in the expected loss for the risks they address. F6's 60% effect is applied separately to R2 and R6. No two selected measures overlap on the same risk, so no combined-effect multiplication is needed in this selected portfolio. Costs and delivery times are taken from `measures.csv`; confirm final scope and dates with the owners before purchase or implementation.
