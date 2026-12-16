# Inventory & operations

Stock levels, reorder points, purchase orders, projects and maintenance. Each recipe links to a longer guide on the JH Labs site. Cell references are examples; adjust them to your sheet.

### When should I reorder?

Reorder point is average daily use times lead time, plus safety stock.

```
=B1*B2 + B3
```

| Daily use | Lead time (days) | Safety stock | Reorder point |
|---|---|---|---|
| 12 | 7 | 30 | 114 |

Full guide: <https://cmsjhlabs.github.io/posts/reorder-point-safety-stock-formula.html>

### What is the economic order quantity?

EOQ balances ordering cost against holding cost: the square root of 2 x demand x order cost / holding cost.

```
=SQRT(2*B1*B2/B3)
```

| Annual demand | Cost per order | Holding cost per unit | EOQ |
|---|---|---|---|
| 1,200 | 50 | 6 | 141 |

Full guide: <https://cmsjhlabs.github.io/posts/reorder-point-safety-stock-formula.html>

### What is my current stock level from a movements log?

Opening stock plus the net of all movements for that item (receipts positive, sales negative).

```
=C2 + SUMIFS(Moves!$D$2:$D$500, Moves!$B$2:$B$500, A2)
```

| Opening | Movements | Stock |
|---|---|---|
| 20 | +10, -4, -6 | 20 |
| 8 | +12, -5 | 15 |

Full guide: <https://cmsjhlabs.github.io/posts/simple-inventory-tracking-excel-reorder-points.html>

### How do I flag low stock?

Compare stock with the reorder point.

```
=IF(F2<=E2, "Reorder", "OK")
```

| Stock | Reorder point | Flag |
|---|---|---|
| 15 | 20 | Reorder |
| 30 | 20 | OK |

Full guide: <https://cmsjhlabs.github.io/posts/simple-inventory-tracking-excel-reorder-points.html>

### How many should I order to reach a par level?

Order the gap between par and on-hand, never below zero.

```
=MAX(0, B2-C2)
```

| Par | On hand | Order |
|---|---|---|
| 24 | 9 | 15 |
| 24 | 30 | 0 |

Full guide: <https://cmsjhlabs.github.io/posts/how-to-set-par-levels-order-sheet-excel.html>

### How do I total a purchase order?

Multiply quantity by price per line, then add the lines.

```
=B12*C12
=SUM(D12:D20)
```

| Qty | Price | Line |
|---|---|---|
| 12 | 8.50 | 102 |
| 5 | 20.00 | 100 |
|  | Total | 202 |

Full guide: <https://cmsjhlabs.github.io/posts/purchase-order-excel-po-numbering-tracking.html>

### When is the next service due, whichever comes first?

Take the earlier of the date-based and the usage-based due dates.

```
=MIN(E5, F5)
```

| Due by date | Due by usage | Next due |
|---|---|---|
| 01 Jun 2026 | 15 May 2026 | 15 May 2026 |

Full guide: <https://cmsjhlabs.github.io/posts/preventive-maintenance-schedule-excel-next-due-date-whichever-first.html>

### What will the project cost at completion?

Divide actual cost by the fraction complete as a simple forecast, or by budget performance for the budget-rate method.

```
=Actual / PercentComplete
```

| Actual to date | % complete | Forecast cost |
|---|---|---|
| 40,000 | 50% | 80,000 |

Full guide: <https://cmsjhlabs.github.io/posts/forecast-project-cost-at-completion-eac-excel.html>

### How do I score and rank risks?

Multiply likelihood by impact and map the score to a rating.

```
=C2*D2
=IF(E2>=15,"High",IF(E2>=8,"Medium","Low"))
```

| Likelihood | Impact | Score | Rating |
|---|---|---|---|
| 4 | 5 | 20 | High |
| 2 | 4 | 8 | Medium |
| 1 | 3 | 3 | Low |

Full guide: <https://cmsjhlabs.github.io/posts/how-to-build-5x5-risk-matrix-excel.html>
