# Home & health

Household tracking, fitness, sleep, meals and family logs. Each recipe links to a longer guide on the JH Labs site. Cell references are examples; adjust them to your sheet.

### How do I average morning and evening blood pressure separately?

AVERAGEIFS on the reading time column.

```
=IFERROR(AVERAGEIFS(D$2:D$15, $C$2:$C$15, "AM"), "")
```

| Time | Systolic |
|---|---|
| AM | 120 |
| PM | 130 |
| AM | 124 |
| Result AM | **122** |

Full guide: <https://cmsjhlabs.github.io/posts/average-blood-pressure-readings-excel-morning-evening.html>

### How many hours did I sleep across midnight?

Add a day when wake time is earlier than bedtime.

```
=IF(C2<B2, C2+1, C2) - B2
```

| Bed | Wake | Hours |
|---|---|---|
| 23:00 | 07:00 | 8:00 |

**Compatibility:** Format the result cell as [h]:mm. Or multiply by 24 for decimal hours.

Full guide: <https://cmsjhlabs.github.io/posts/how-to-track-sleep-in-excel-hours-slept-average-bedtime.html>

### How do I smooth weight with a 7-day moving average?

Average the current and previous six days, copying down.

```
=AVERAGE(B3:B9)
```

| Last 7 days | Average |
|---|---|
| 80.0, 80.4, 79.8, 80.2, 79.6, 80.0, 79.8 | **80.0** |

Full guide: <https://cmsjhlabs.github.io/posts/track-weight-loss-7-day-moving-average-excel.html>

### What is my estimated one rep max?

The Epley formula multiplies weight by (1 + reps / 30).

```
=B2*(1+C2/30)
```

| Weight | Reps | 1RM |
|---|---|---|
| 100 | 5 | 116.67 |

Full guide: <https://cmsjhlabs.github.io/posts/one-rep-max-formulas-epley-brzycki.html>

### How do I build a grocery list from a meal plan?

SUMIF the quantity of each ingredient across all planned meals.

```
=SUMIF(Plan!$B:$B, A2, Plan!$C:$C)
```

| Ingredient | Qty |
|---|---|
| Eggs | 6 |
| Eggs | 4 |
| Result Eggs | **10** |

Full guide: <https://cmsjhlabs.github.io/posts/weekly-meal-planner-excel-grocery-list-sumif-roundup.html>

### How do I count a habit streak?

Add 1 when the habit was done today, otherwise reset to 0.

```
=IF(B2="x", C1+1, 0)
```

| Done? | Streak |
|---|---|
| x | 1 |
| x | 2 |
|  | 0 |
| x | 1 |

Full guide: <https://cmsjhlabs.github.io/posts/habit-tracker-excel-streaks-conditional-formatting.html>
