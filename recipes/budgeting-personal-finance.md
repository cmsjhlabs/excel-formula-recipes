# Budgeting & personal finance

Budgets, loans, savings goals and net worth. Each recipe links to a longer guide on the JH Labs site. Cell references are examples; adjust them to your sheet.

### How do I total spending for each budget category?

Keep one row per transaction and let SUMIFS add up each category, so the summary updates when you paste in new rows.

```
=SUMIFS(Transactions!$C$2:$C$500, Transactions!$B$2:$B$500, A3)
```

| Category (B) | Amount (C) | Result for A3 = "Food" |
|---|---|---|
| Food | 42.50 |  |
| Fuel | 60.00 |  |
| Food | 18.25 |  |
| Food | 30.00 | **90.75** |

Full guide: <https://cmsjhlabs.github.io/posts/monthly-budget-excel-track-spending.html>

### How much is left to budget after my fixed costs?

Subtract the sum of fixed costs from income. What remains is what you can allocate to flexible categories and savings.

```
=B1-SUM(B4:B10)
```

| Income (B1) | Fixed costs (B4:B10) | Left to budget |
|---|---|---|
| 4,200 | 1,500 + 400 + 120 + 80 = 2,100 | 2,100 |

Full guide: <https://cmsjhlabs.github.io/posts/how-to-make-a-budget-in-excel-step-by-step.html>

### How do I convert weekly, fortnightly and quarterly bills to a monthly figure?

Multiply by the number of payments per year and divide by 12. Keep the multipliers in a small lookup table.

```
=B2*VLOOKUP(C2,$F$2:$G$9,2,FALSE)
```

| Amount | Frequency | Factor (table) | Monthly |
|---|---|---|---|
| 100 | Weekly | 52/12 = 4.3333 | 433.33 |
| 300 | Fortnightly | 26/12 = 2.1667 | 650.00 |
| 240 | Quarterly | 1/3 = 0.3333 | 80.00 |

Full guide: <https://cmsjhlabs.github.io/posts/how-to-calculate-monthly-bills-total-weekly-fortnightly.html>

### What is the monthly payment on a loan?

PMT returns a negative number when the loan amount is positive, so put a minus sign in front of the loan amount to see a positive payment.

```
=PMT(6%/12, 30*12, -300000)
```

| Rate | Term | Loan | Payment |
|---|---|---|---|
| 6% a year | 30 years | 300,000 | 1,798.65 |

Full guide: <https://cmsjhlabs.github.io/posts/excel-pmt-ipmt-ppmt-loan-payment-formulas.html>

### How much of a payment is interest and how much is principal?

IPMT and PPMT split a single period's payment. Their sum equals the PMT result.

```
=IPMT(6%/12, 1, 360, -300000)
=PPMT(6%/12, 1, 360, -300000)
```

| Period 1 of 360 | Amount |
|---|---|
| Interest | 1,500.00 |
| Principal | 298.65 |
| Total | 1,798.65 |

Full guide: <https://cmsjhlabs.github.io/posts/excel-pmt-ipmt-ppmt-loan-payment-formulas.html>

### What will my savings be worth with monthly contributions?

FV handles a starting balance plus regular deposits. Use negative numbers for money you pay in so the result is positive.

```
=FV(5%/12, 120, -200, -10000)
```

| Start | Monthly deposit | Rate | Term | Future value |
|---|---|---|---|---|
| 10,000 | 200 | 5% a year | 10 years | 47,526.55 |

Full guide: <https://cmsjhlabs.github.io/posts/compound-interest-formula-monthly-contributions.html>

### How many months until I reach a savings goal?

NPER solves for the number of periods given a rate, a regular deposit, a starting balance and a target.

```
=NPER(4%/12, -400, -1000, 10000)
```

| Start | Deposit | Rate | Goal | Months |
|---|---|---|---|---|
| 1,000 | 400 | 4% a year | 10,000 | 21.56 |

Full guide: <https://cmsjhlabs.github.io/posts/how-long-to-save-for-a-goal-formula.html>

### How much should I set aside each month for a goal with a deadline?

With no interest, divide the remaining amount by the months left. With interest, use PMT.

```
=(B2-B3)/B4
=-PMT(3%/12, B4, -B3, B2)
```

| Goal | Saved | Months | No interest | At 3% a year |
|---|---|---|---|---|
| 1,200 | 200 | 10 | 100.00 | 98.38 |

Full guide: <https://cmsjhlabs.github.io/posts/sinking-funds-excel-savings-goals-monthly-amount.html>

### How do I calculate net worth and the debt-to-asset ratio?

Net worth is assets minus liabilities. Dividing liabilities by assets shows how much of what you own is financed by debt.

```
=SUM(B2:B6) - SUM(B9:B11)
=SUM(B9:B11) / SUM(B2:B6)
```

| Assets | Liabilities | Net worth | Debt-to-asset |
|---|---|---|---|
| 250,000 | 180,000 | 70,000 | 72% |

Full guide: <https://cmsjhlabs.github.io/posts/how-to-calculate-net-worth.html>

### What is the annual cost of my subscriptions?

Convert each to a yearly cost and add them up. Multiply monthly prices by 12; leave annual prices as they are.

```
=SUMPRODUCT(B2:B5, C2:C5)
```

| Item | Price per year |
|---|---|
| Streaming 15.99 x 12 | 191.88 |
| Cloud storage 2.99 x 12 | 35.88 |
| Total | 227.76 |

Full guide: <https://cmsjhlabs.github.io/posts/subscription-cost-per-year-calculator-audit.html>

### How do I calculate a compound annual growth rate?

Raise the ratio of end to start value to 1 divided by the number of years, then subtract 1. RRI does the same in one call.

```
=(B2/B1)^(1/B3)-1
=RRI(B3, B1, B2)
```

| Start | End | Years | CAGR |
|---|---|---|---|
| 10,000 | 16,105.10 | 5 | 10.00% |

Full guide: <https://cmsjhlabs.github.io/posts/how-to-calculate-cagr-monthly-growth-rate-excel.html>

### How do I split a shared bill by days stayed?

Give each person a share equal to their days divided by total days, multiplied by the bill.

```
=$B$1 * C2 / SUM($C$2:$C$4)
```

| Bill | Person | Days | Share |
|---|---|---|---|
| 300 | Ann | 30 | 150.00 |
|  | Ben | 20 | 100.00 |
|  | Cy | 10 | 50.00 |

Full guide: <https://cmsjhlabs.github.io/posts/split-bills-with-housemates-fairly.html>

### Who owes whom after a group trip?

Compute each person's paid total minus their fair share. Positive means they are owed money; negative means they owe.

```
=SUMIFS($C$2:$C$20,$A$2:$A$20,E2) - SUM($C$2:$C$20)/COUNTA($E$2:$E$5)
```

| Person | Paid | Fair share (300/3) | Balance |
|---|---|---|---|
| Ann | 200 | 100 | 100 |
| Ben | 100 | 100 | 0 |
| Cy | 0 | 100 | -100 |

Full guide: <https://cmsjhlabs.github.io/posts/split-trip-expenses-who-owes-whom.html>
