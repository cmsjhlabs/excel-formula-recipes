# HR, time & pay

Hours worked, overtime, leave, bonuses and pay conversions. Each recipe links to a longer guide on the JH Labs site. Cell references are examples; adjust them to your sheet.

### How many hours did someone work, including overnight shifts and breaks?

MOD handles the case where the end time is earlier than the start. Multiply by 24 for hours and subtract the break.

```
=MOD(C2-B2,1)*24 - D2/60
```

| Start | End | Break (min) | Hours |
|---|---|---|---|
| 09:00 | 17:30 | 30 | 8.00 |
| 22:00 | 06:00 | 30 | 7.50 |

Full guide: <https://cmsjhlabs.github.io/posts/how-to-calculate-hours-worked-time-card.html>

### How do I round hours to the nearest quarter hour?

Round the decimal hours to a multiple of 0.25.

```
=MROUND(E2, 0.25)
```

| Hours | Rounded |
|---|---|
| 7.4 | 7.5 |
| 7.1 | 7.0 |

Full guide: <https://cmsjhlabs.github.io/posts/how-to-calculate-hours-worked-time-card.html>

### How do I calculate overtime pay?

Split hours into regular and overtime with MIN and MAX, then apply the multiplier.

```
=MIN(B2,40)*C2 + MAX(0,B2-40)*C2*1.5
```

| Hours | Rate | Pay |
|---|---|---|
| 45 | 20 | 950.00 |

Full guide: <https://cmsjhlabs.github.io/posts/how-to-calculate-overtime-pay.html>

### How do I convert an hourly rate to an annual salary and back?

Multiply by hours per week and 52. Divide to go back.

```
=A2*B2*52
=C2/52/B2
```

| Rate | Hours/week | Annual |
|---|---|---|
| 25 | 38 | 49,400 |

Full guide: <https://cmsjhlabs.github.io/posts/hourly-to-salary-conversion-formula.html>

### What does an employee really cost?

Add pay, on-costs as a percentage, and other costs.

```
=B2*(1+B3)+B4
```

| Salary | On-costs | Equipment | Total |
|---|---|---|---|
| 60,000 | 15% | 2,000 | 71,000 |

Full guide: <https://cmsjhlabs.github.io/posts/how-much-does-an-employee-really-cost-formula.html>

### How many leave days does a request use?

NETWORKDAYS counts working days, optionally excluding holidays; subtract 0.5 for a half day.

```
=NETWORKDAYS(C2, D2, Settings!$A$2:$A$40) - IF(E2="Half", 0.5, 0)
```

| From | To | Days |
|---|---|---|
| Mon 02 Mar 2026 | Fri 06 Mar 2026 | 5 |

Full guide: <https://cmsjhlabs.github.io/posts/employee-leave-tracker-excel-working-days-balances.html>

### How do I calculate a weighted performance score?

SUMPRODUCT of the scores and the weights, divided by the total weight.

```
=SUMPRODUCT(B2:B5, C2:C5)/SUM(B2:B5)
```

| Weight | Score |
|---|---|
| 40% | 4 |
| 30% | 3 |
| 20% | 5 |
| 10% | 2 |
| Result | **3.70** |

Full guide: <https://cmsjhlabs.github.io/posts/weighted-performance-review-score-excel-sumproduct.html>

### How do I turn a score into a bonus with a pool cap?

Multiply the payout percentage by salary and cap it with MIN.

```
=MIN(B2*C2, $F$1)
```

| Salary | Payout % | Cap | Bonus |
|---|---|---|---|
| 60,000 | 8% | 4,000 | 4,000 |
| 40,000 | 5% | 4,000 | 2,000 |

Full guide: <https://cmsjhlabs.github.io/posts/employee-performance-bonus-calculator-excel-weighted-scorecard.html>

### How do I split a tip pool by hours worked?

Each person's share is their hours over total hours times the pool.

```
=B2/SUM($B$2:$B$4)*$F$1
```

| Hours | Pool 300 | Share |
|---|---|---|
| 30 |  | 150 |
| 20 |  | 100 |
| 10 |  | 50 |

Full guide: <https://cmsjhlabs.github.io/posts/how-to-split-tip-pool-excel-hours-points.html>

### How do I calculate attendance as a percentage?

Present days over days that count.

```
=COUNTIF(B2:AC2,"P")/COUNTA(B2:AC2)
```

| Present | Marked days | Attendance |
|---|---|---|
| 27 | 30 | 90% |

Full guide: <https://cmsjhlabs.github.io/posts/how-to-calculate-attendance-percentage-excel.html>
