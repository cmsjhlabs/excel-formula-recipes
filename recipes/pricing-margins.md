# Pricing & margins

Markup, margin, break-even, unit costs and menu or product pricing. Each recipe links to a longer guide on the JH Labs site. Cell references are examples; adjust them to your sheet.

### What price gives me a target markup?

Markup is on cost: price = cost x (1 + markup).

```
=A2*(1+B2)
```

| Cost | Markup | Price |
|---|---|---|
| 40 | 50% | 60 |

Full guide: <https://cmsjhlabs.github.io/posts/markup-vs-margin-difference-formula.html>

### What price gives me a target margin?

Margin is on price, so divide cost by (1 - margin). A 50% margin on 40 cost is 80, not 60.

```
=A2/(1-B2)
```

| Cost | Margin | Price |
|---|---|---|
| 40 | 50% | 80 |
| 40 | 25% | 53.33 |

Full guide: <https://cmsjhlabs.github.io/posts/markup-vs-margin-difference-formula.html>

### How do I convert between markup and margin?

Margin = markup / (1 + markup). Markup = margin / (1 - margin).

```
=A2/(1+A2)
=B2/(1-B2)
```

| Markup | Margin |
|---|---|
| 50% | 33.33% |
| 100% | 50.00% |

Full guide: <https://cmsjhlabs.github.io/posts/break-even-analysis-excel-margin-vs-markup-pricing.html>

### How many units do I need to sell to break even?

Fixed costs divided by the contribution per unit (price minus variable cost). Round up, since you cannot sell part of a unit.

```
=ROUNDUP(B1/(B2-B3), 0)
```

| Fixed costs | Price | Variable cost | Units |
|---|---|---|---|
| 6,000 | 25 | 10 | 400 |
| 6,500 | 25 | 10 | 434 |

Full guide: <https://cmsjhlabs.github.io/posts/break-even-analysis-excel-margin-vs-markup-pricing.html>

### What price covers a payment fee and still hits my margin?

If a fee takes a percentage of the sale, the price has to be divided by one minus the fee as well as the margin.

```
=A2/(1-B2-C2)
```

| Cost | Target margin | Fee | Price |
|---|---|---|---|
| 40 | 30% | 3% | 59.70 |

Full guide: <https://cmsjhlabs.github.io/posts/how-to-price-handmade-products-formula.html>

### Which pack size is the cheapest per unit?

Divide price by quantity in each row, then look up the smallest.

```
=B2/C2
=INDEX(A2:A4, MATCH(MIN(D2:D4), D2:D4, 0))
```

| Pack | Price | Qty | Unit price |
|---|---|---|---|
| Small | 3.00 | 6 | 0.50 |
| Large | 10.00 | 24 | 0.417 |
| Result | Large |  |  |

**Compatibility:** XLOOKUP(MIN(D2:D4), D2:D4, A2:A4) needs Excel 2021 or 365. INDEX/MATCH works in every version.

Full guide: <https://cmsjhlabs.github.io/posts/how-to-compare-unit-prices-excel.html>

### What is my food cost percentage?

Ingredient cost divided by menu price.

```
=B2/C2
```

| Ingredient cost | Menu price | Food cost % |
|---|---|---|
| 4.20 | 14.00 | 30% |

Full guide: <https://cmsjhlabs.github.io/posts/food-cost-percentage-formula-menu-price.html>

### What menu price hits a target food cost percentage?

Divide the ingredient cost by the target percentage.

```
=B2/B3
```

| Ingredient cost | Target | Menu price |
|---|---|---|
| 4.20 | 30% | 14.00 |

Full guide: <https://cmsjhlabs.github.io/posts/recipe-costing-excel-food-cost-menu-pricing.html>

### How do I price a job from hours, rate and margin?

Labour cost plus materials, then divide by (1 - margin).

```
=(B2*C2 + D2)/(1-E2)
```

| Hours | Rate | Materials | Margin | Quote |
|---|---|---|---|---|
| 4 | 30 | 20 | 30% | 200.00 |

Full guide: <https://cmsjhlabs.github.io/posts/how-to-price-a-cleaning-job-excel-hours-rates-margin.html>

### How do I calculate a percentage change?

New minus old, divided by old. Wrap in IFERROR in case old is zero.

```
=IFERROR((B2-A2)/A2, "")
```

| Old | New | Change |
|---|---|---|
| 80 | 100 | 25% |
| 100 | 80 | -20% |
| 0 | 5 |  |

Full guide: <https://cmsjhlabs.github.io/posts/percentage-change-formula-increase-decrease.html>

### How do I increase or decrease a number by a percentage?

Multiply by 1 plus the percentage (or 1 minus for a decrease).

```
=A2*(1+B2)
=A2*(1-B2)
```

| Value | Percent | Up | Down |
|---|---|---|---|
| 200 | 15% | 230 | 170 |

Full guide: <https://cmsjhlabs.github.io/posts/excel-percentage-formulas-increase-of-total.html>

### How do I round prices to the nearest 5 cents or up to a whole dollar?

MROUND rounds to the nearest multiple, CEILING.MATH always rounds up to a multiple.

```
=MROUND(A2, 0.05)
=CEILING.MATH(A2, 1)
```

| Value | MROUND 0.05 | CEILING.MATH 1 |
|---|---|---|
| 4.97 | 4.95 | 5 |
| 4.52 | 4.50 | 5 |

Full guide: <https://cmsjhlabs.github.io/posts/excel-rounding-round-roundup-mround-ceiling.html>
