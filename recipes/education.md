# Education

Weighted grades, gradebooks, attendance and study planning. Each recipe links to a longer guide on the JH Labs site. Cell references are examples; adjust them to your sheet.

### How do I calculate a weighted grade?

SUMPRODUCT of scores and weights over the total weight.

```
=SUMPRODUCT(B2:B5, C2:C5)/SUM(B2:B5)
```

| Weight | Score |
|---|---|
| 20% | 80 |
| 30% | 70 |
| 50% | 90 |
| Result | **82** |

Full guide: <https://cmsjhlabs.github.io/posts/weighted-grade-calculator-formula-final-exam.html>

### What score do I need on the final to reach a target grade?

Solve the weighted average for the unknown: (target - current contribution) / final weight.

```
=(F2 - SUMPRODUCT(B2:B4,C2:C4)) / D2
```

| Target | Current contribution | Final weight | Needed |
|---|---|---|---|
| 75 | 0.2x80 + 0.3x70 = 37 | 40% | 95 |

Full guide: <https://cmsjhlabs.github.io/posts/weighted-grade-calculator-formula-final-exam.html>

### How do I stop a gradebook counting missing work as zero?

Test each cell with ISNUMBER and average only numbers.

```
=IFERROR(AVERAGE(C4:H4), "")
```

| Scores |
|---|
| 80, 90, M (missing), 70 |

Full guide: <https://cmsjhlabs.github.io/posts/excel-gradebook-weighted-grades-missing-work-attendance.html>

### How many study days are left before an assignment is due?

Working days between today and the due date.

```
=NETWORKDAYS(TODAY(), C2)
```

| Today | Due | Study days |
|---|---|---|
| Mon 02 Mar 2026 | Fri 13 Mar 2026 | 10 |

Full guide: <https://cmsjhlabs.github.io/posts/study-schedule-assignment-tracker-excel.html>
