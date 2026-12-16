# Small business & invoicing

Invoices, tax, receivables, profit and loss and simple reporting. Each recipe links to a longer guide on the JH Labs site. Cell references are examples; adjust them to your sheet.

### How do I total an invoice line and the invoice?

Multiply quantity by rate per line, then sum the line totals.

```
=D2*E2
=SUM(F2:F20)
```

| Qty | Rate | Line total |
|---|---|---|
| 3.5 | 80 | 280.00 |
| 2 | 45 | 90.00 |
|  | Invoice total | 370.00 |

Full guide: <https://cmsjhlabs.github.io/posts/track-freelance-hours-invoice-excel.html>

### How do I work out the due date from payment terms?

Add the number of days of terms to the invoice date. For "end of next month" style terms use EOMONTH.

```
=B2+C2
=EOMONTH(B2,0)+C2
```

| Invoice date | Terms | Due date |
|---|---|---|
| 10 Mar 2026 | 30 days | 09 Apr 2026 |
| 10 Mar 2026 | Net 30 EOM | 30 Apr 2026 |

Full guide: <https://cmsjhlabs.github.io/posts/accounts-payable-tracker-excel-due-dates-aging-payment-schedule.html>

### How do I flag unpaid, paid and overdue invoices?

Check for a payment date first, then compare the due date with today.

```
=IF(A2="","",IF(G2<>"","Paid",IF(TODAY()>F2,"Overdue","Unpaid")))
```

| Due (F) | Paid date (G) | Status (today = 20 Mar) |
|---|---|---|
| 15 Mar |  | Overdue |
| 25 Mar |  | Unpaid |
| 15 Mar | 14 Mar | Paid |

Full guide: <https://cmsjhlabs.github.io/posts/freelance-income-tax-set-aside-excel.html>

### How do I group receivables into aging buckets?

Subtract the due date from today to get days overdue, then nest IFs to pick a bucket.

```
=IF(D4<=0,"Current",IF(D4<=30,"1-30",IF(D4<=60,"31-60",IF(D4<=90,"61-90","90+"))))
```

| Days overdue | Bucket |
|---|---|
| -5 | Current |
| 12 | 1-30 |
| 45 | 31-60 |
| 120 | 90+ |

Full guide: <https://cmsjhlabs.github.io/posts/accounts-receivable-aging-report-excel.html>

### How much should I set aside for tax on each payment?

Multiply income by the set-aside percentage your accountant gave you. The rate here is only an illustration.

```
=ROUND(A2*$J$1, 2)
```

| Payment | Set-aside rate | Set aside |
|---|---|---|
| 1,250 | 25% | 312.50 |

Full guide: <https://cmsjhlabs.github.io/posts/freelance-income-tax-set-aside-excel.html>

### How do I add GST or VAT to a price, or take it out?

Multiply by 1 plus the rate to add tax. Divide by 1 plus the rate to remove it. Do not just subtract the rate.

```
Add:    =B2*(1+$F$1)
Remove: =B2/(1+$F$1)
Tax:    =B2-B2/(1+$F$1)
```

| Price | Rate | Result |
|---|---|---|
| 100 | 10% | Add: 110.00 |
| 110 | 10% | Remove: 100.00, tax 10.00 |

Full guide: <https://cmsjhlabs.github.io/posts/how-to-calculate-gst-vat-add-remove.html>

### How do I compare actual results to budget?

Variance is actual minus budget. Choose the sign so that a positive number is always good (for expenses, budget minus actual).

```
Revenue: =C2-B2
Expense: =B3-C3
```

| Line | Budget | Actual | Variance |
|---|---|---|---|
| Revenue | 10,000 | 10,800 | +800 |
| Rent | 3,000 | 3,200 | -200 |

Full guide: <https://cmsjhlabs.github.io/posts/budget-vs-actual-variance-analysis-formulas-examples.html>

### How do I build a monthly profit and loss from a transaction table?

SUMIFS by category and by a date window that starts at the first of the month and ends before the next.

```
=SUMIFS(Tx[Amount], Tx[Category], $A5, Tx[Date], ">="&C$3, Tx[Date], "<"&EDATE(C$3,1))
```

| Category | Date | Amount | Result for Rent, Jan |
|---|---|---|---|
| Rent | 02 Jan | 1,000 |  |
| Rent | 02 Feb | 1,000 |  |
| Rent | 15 Jan | 50 | **1,050** |

Full guide: <https://cmsjhlabs.github.io/posts/simple-profit-and-loss-statement-excel.html>

### How do I flag expenses that need a receipt?

Flag rows over a threshold where the receipt column is empty, then count the flags.

```
=IF(AND(D2>=75, G2=""), "Missing receipt", "")
=COUNTIF(H2:H200, "Missing receipt")
```

| Amount | Receipt | Flag |
|---|---|---|
| 120 |  | Missing receipt |
| 120 | yes |  |
| 30 |  |  |

Full guide: <https://cmsjhlabs.github.io/posts/business-expense-mileage-tracker-excel-tax-time.html>

### How do I estimate a weighted sales pipeline?

Multiply each deal's value by the win probability of its stage, then add the results.

```
=SUMPRODUCT(C2:C4, D2:D4)
```

| Deal | Value | Probability | Weighted |
|---|---|---|---|
| A | 10,000 | 50% | 5,000 |
| B | 4,000 | 25% | 1,000 |
| C | 2,000 | 80% | 1,600 |
| Total |  |  | 7,600 |

Full guide: <https://cmsjhlabs.github.io/posts/simple-crm-excel-sales-pipeline-weighted-forecast.html>

### What is my net profit on an online order?

Revenue less item cost, fees, shipping and any other cost per order.

```
=E2*F2 + G2 - H2 - I2 - J2
```

| Revenue | Item cost | Fees | Shipping | Net |
|---|---|---|---|---|
| 60.00 | 22.00 | 4.20 | 6.00 | 27.80 |

Full guide: <https://cmsjhlabs.github.io/posts/online-shop-profit-tracker-excel-fees-cogs-net-profit.html>

### How do I calculate ROAS, CAC and marketing ROI?

ROAS is revenue over ad spend, CAC is spend over new customers, ROI is profit over spend.

```
ROAS: =B2/A2
CAC:  =A2/C2
ROI:  =(B2-A2)/A2
```

| Spend | Revenue | New customers | ROAS | CAC | ROI |
|---|---|---|---|---|---|
| 1,000 | 3,500 | 20 | 3.5 | 50 | 250% |

Full guide: <https://cmsjhlabs.github.io/posts/marketing-roi-roas-cac-formulas.html>

### How do I calculate a Net Promoter Score?

Promoters score 9-10, detractors 0-6. NPS is the percentage of promoters minus the percentage of detractors.

```
=(COUNTIF(B2:B51,">=9") - COUNTIF(B2:B51,"<=6")) / COUNT(B2:B51) * 100
```

| Responses (10) | Promoters | Detractors | NPS |
|---|---|---|---|
| 10 | 5 | 2 | 30 |

Full guide: <https://cmsjhlabs.github.io/posts/how-to-calculate-net-promoter-score-nps-excel.html>

### How many months of cash do I have left?

Divide cash by monthly burn (spend minus income).

```
=B1/(B2-B3)
```

| Cash | Monthly spend | Monthly income | Runway (months) |
|---|---|---|---|
| 30,000 | 8,000 | 3,000 | 6 |

Full guide: <https://cmsjhlabs.github.io/posts/startup-costs-list-runway-calculation.html>
