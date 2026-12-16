# Lookup & cleanup

Lookups, conditional totals, error handling, text cleanup and duplicates. Each recipe links to a longer guide on the JH Labs site. Cell references are examples; adjust them to your sheet.

### How do I look up a value by exact match?

VLOOKUP with FALSE as the last argument finds an exact match.

```
=VLOOKUP(F2, $A$2:$D$6, 4, FALSE)
```

| ID | Name | Price |
|---|---|---|
| A1 | Pen | 1.20 |
| A2 | Pad | 3.50 |
| Lookup A2 col 3 |  | **3.50** |

Full guide: <https://cmsjhlabs.github.io/posts/xlookup-vs-vlookup-index-match.html>

### How do I look up to the left or avoid column counting?

INDEX/MATCH separates the return column from the lookup column.

```
=INDEX($D$2:$D$6, MATCH(F2, $A$2:$A$6, 0))
```

| Lookup | Returns |
|---|---|
| A2 | 3.50 |

Full guide: <https://cmsjhlabs.github.io/posts/xlookup-vs-vlookup-index-match.html>

### What is the modern lookup with a built-in not-found message?

XLOOKUP replaces both VLOOKUP and INDEX/MATCH.

```
=XLOOKUP(F2, $A$2:$A$6, $D$2:$D$6, "Not found")
```

| Lookup | Returns |
|---|---|
| A2 | 3.50 |
| ZZ | Not found |

**Compatibility:** XLOOKUP needs Excel 2021 or Microsoft 365 (and Google Sheets). Older versions: =IFNA(INDEX($D$2:$D$6, MATCH(F2,$A$2:$A$6,0)), "Not found")

Full guide: <https://cmsjhlabs.github.io/posts/xlookup-vs-vlookup-index-match.html>

### How do I match on two columns at once?

Multiply conditions inside MATCH. In older Excel versions confirm with Ctrl+Shift+Enter.

```
=INDEX(C2:C8, MATCH(1, (A2:A8=G2)*(B2:B8=H2), 0))
```

| Region | Product | Value |
|---|---|---|
| North | Pen | 10 |
| South | Pen | 12 |
| Lookup South+Pen |  | 12 |

**Compatibility:** Excel 2019 and earlier need Ctrl+Shift+Enter. Excel 365 and Sheets do not.

Full guide: <https://cmsjhlabs.github.io/posts/index-match-multiple-criteria-excel.html>

### How do I hide #N/A without hiding real mistakes?

IFNA only catches #N/A, while IFERROR catches everything. Prefer IFNA for lookups.

```
=IFNA(VLOOKUP(F2,$A$2:$D$6,4,FALSE), "Not found")
```

| Lookup | Result |
|---|---|
| A2 | 3.50 |
| ZZ | Not found |

Full guide: <https://cmsjhlabs.github.io/posts/excel-iferror-ifna-hide-na-div0-errors.html>

### How do I sum with several conditions?

SUMIFS takes the range to sum first, then pairs of range and criteria.

```
=SUMIFS(D2:D7, B2:B7, "Ann", E2:E7, "Paid")
```

| Rep | Status | Amount |
|---|---|---|
| Ann | Paid | 100 |
| Ann | Open | 50 |
| Ben | Paid | 70 |
| Ann | Paid | 30 |
| Result |  | **130** |

Full guide: <https://cmsjhlabs.github.io/posts/sumifs-countifs-multiple-criteria-examples.html>

### How do I count with wildcards, blanks or dates?

COUNTIF accepts * and ? wildcards, "" for blanks and operators joined to dates.

```
=COUNTIF(A2:A10, "*pen*")
=COUNTIF(A2:A10, "")
=COUNTIF(B2:B10, ">="&DATE(2026,1,1))
```

| Text |
|---|
| red pen |
| Pencil |
| pen holder |
| Result for "*pen*" |

Full guide: <https://cmsjhlabs.github.io/posts/excel-countif-countifs-criteria-examples.html>

### How do I calculate a weighted average?

SUMPRODUCT of values and weights, divided by the sum of weights.

```
=SUMPRODUCT(B2:B5, C2:C5)/SUM(C2:C5)
```

| Price | Qty |
|---|---|
| 10 | 2 |
| 20 | 3 |
| Result | **16.00** |

Full guide: <https://cmsjhlabs.github.io/posts/excel-sumproduct-weighted-average-conditional-sum.html>

### How do I clean extra spaces from text?

TRIM removes leading, trailing and doubled spaces. Use CLEAN for non-printing characters.

```
=TRIM(B2)
```

| Raw | Result |
|---|---|
| "  John   Smith " | "John Smith" |

Full guide: <https://cmsjhlabs.github.io/posts/excel-remove-duplicates-highlight-count.html>

### How do I split a full name into first and last?

FIND locates the space; LEFT and MID take each side.

```
=LEFT(A2, FIND(" ",A2)-1)
=MID(A2, FIND(" ",A2)+1, 100)
```

| Full name | First | Last |
|---|---|---|
| Ada Lovelace | Ada | Lovelace |

Full guide: <https://cmsjhlabs.github.io/posts/excel-text-functions-left-mid-right-split.html>

### How do I list unique values?

UNIQUE returns each value once. Older versions can use Remove Duplicates or a helper column.

```
=UNIQUE(B2:B11)
```

| List | Result |
|---|---|
| a, b, a, c, b | a, b, c |

**Compatibility:** UNIQUE needs Excel 2021 or 365.

Full guide: <https://cmsjhlabs.github.io/posts/excel-remove-duplicates-highlight-count.html>

### How do I nest IF tests cleanly?

IFS lists tests in order, so there is no nesting. The last pair uses TRUE as a catch-all.

```
=IFS(B2>=80,"A", B2>=65,"B", B2>=50,"C", TRUE,"F")
```

| Score | Grade |
|---|---|
| 82 | A |
| 70 | B |
| 50 | C |
| 30 | F |

**Compatibility:** IFS needs Excel 2019 or 365. Older: nested =IF(B2>=80,"A",IF(B2>=65,"B",IF(B2>=50,"C","F"))).

Full guide: <https://cmsjhlabs.github.io/posts/excel-if-ifs-nested-if-and-or-examples.html>
