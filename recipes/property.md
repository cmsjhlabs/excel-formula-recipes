# Property

Rental yields, flips, mortgages, lease costs and short-term rental metrics. Each recipe links to a longer guide on the JH Labs site. Cell references are examples; adjust them to your sheet.

### What is the maximum offer under the 70% rule?

70% of the after-repair value minus repair costs.

```
=0.7*B1 - B2
```

| ARV | Repairs | Max offer |
|---|---|---|
| 300,000 | 40,000 | 170,000 |

Full guide: <https://cmsjhlabs.github.io/posts/how-to-analyze-house-flip-excel-70-percent-rule-profit-roi.html>

### What is the profit and ROI on a flip?

Sale price minus all costs, then profit over cash invested.

```
=B1-SUM(B2:B6)
=B7/SUM(B2:B6)
```

| Sale | Total costs | Profit | ROI |
|---|---|---|---|
| 300,000 | 250,000 | 50,000 | 20% |

Full guide: <https://cmsjhlabs.github.io/posts/how-to-analyze-house-flip-excel-70-percent-rule-profit-roi.html>

### What is the cap rate?

Net operating income over price.

```
=B1/B2
```

| NOI | Price | Cap rate |
|---|---|---|
| 24,000 | 400,000 | 6% |

Full guide: <https://cmsjhlabs.github.io/posts/how-to-calculate-cap-rate-cash-on-cash-return.html>

### What is the cash-on-cash return?

Annual cash flow after debt service over cash invested.

```
=B1/B2
```

| Annual cash flow | Cash invested | Return |
|---|---|---|
| 9,000 | 120,000 | 7.50% |

Full guide: <https://cmsjhlabs.github.io/posts/how-to-calculate-cap-rate-cash-on-cash-return.html>

### How do I calculate rent arrears?

Rent due to date minus rent received to date.

```
=SUMIFS(Rent!B:B, Rent!A:A, "<="&TODAY()) - SUMIFS(Rent!C:C, Rent!A:A, "<="&TODAY())
```

| Due | Paid | Arrears |
|---|---|---|
| 2,400 | 2,000 | 400 |

Full guide: <https://cmsjhlabs.github.io/posts/rental-property-income-expenses-excel-rent-arrears-yield.html>

### What is the gross rental yield?

Annual rent over property value.

```
=B1*52/B2
```

| Weekly rent | Value | Yield |
|---|---|---|
| 500 | 650,000 | 4.00% |

Full guide: <https://cmsjhlabs.github.io/posts/rental-property-income-expenses-excel-rent-arrears-yield.html>

### How do I calculate occupancy rate, ADR and RevPAR?

Occupancy is nights booked over nights available. ADR is revenue over nights booked. RevPAR is revenue over nights available.

```
=B2/B1
=C2/B2
=C2/B1
```

| Available | Booked | Revenue | Occupancy | ADR | RevPAR |
|---|---|---|---|---|---|
| 30 | 21 | 3,150 | 70% | 150 | 105 |

Full guide: <https://cmsjhlabs.github.io/posts/occupancy-rate-adr-revpar-formula.html>

### How do I compare houses with a weighted scorecard?

Score each house per criterion, multiply by weight and total with SUMPRODUCT.

```
=SUMPRODUCT($B$2:$B$4, C2:C4)
```

| Weight | House A score |
|---|---|
| 50% | 8 |
| 30% | 6 |
| 20% | 9 |
| Result | **7.60** |

Full guide: <https://cmsjhlabs.github.io/posts/how-to-compare-houses-weighted-scorecard.html>
