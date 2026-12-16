# Dates & working days

Working days, due dates, month ends, ages and date repair. Each recipe links to a longer guide on the JH Labs site. Cell references are examples; adjust them to your sheet.

### How many working days are between two dates?

NETWORKDAYS counts both ends and skips weekends; add a holiday range to skip those too.

```
=NETWORKDAYS(A2, B2)
=NETWORKDAYS(A2, B2, Holidays!$A$2:$A$20)
```

| Start | End | Working days |
|---|---|---|
| 01 Dec 2026 | 31 Dec 2026 | 23 |

Full guide: <https://cmsjhlabs.github.io/posts/how-to-count-working-days-between-two-dates-excel.html>

### What date is 10 working days from today?

WORKDAY adds working days. It does not count the start date.

```
=WORKDAY(A2, 10)
```

| Start | +10 working days |
|---|---|
| Mon 02 Mar 2026 | 16 Mar 2026 |

Full guide: <https://cmsjhlabs.github.io/posts/excel-date-formulas-datedif-networkdays-edate.html>

### How do I add months to a date?

EDATE keeps the day number and clips at month end.

```
=EDATE(A2, 3)
```

| Date | +3 months |
|---|---|
| 31 Jan 2026 | 30 Apr 2026 |
| 15 Jan 2026 | 15 Apr 2026 |

Full guide: <https://cmsjhlabs.github.io/posts/excel-date-formulas-datedif-networkdays-edate.html>

### How do I get the last day of a month?

EOMONTH with 0 returns the end of the same month; 1 the next.

```
=EOMONTH(A2, 0)
```

| Date | Result |
|---|---|
| 10 Feb 2028 | 29 Feb 2028 |
| 10 Feb 2026 | 28 Feb 2026 |

Full guide: <https://cmsjhlabs.github.io/posts/excel-date-formulas-datedif-networkdays-edate.html>

### How do I calculate age or years of service?

DATEDIF with "y" counts complete years; add "ym" for leftover months.

```
=DATEDIF(B2, $H$1, "y")
```

| Start | As of | Years |
|---|---|---|
| 15 Jun 2018 | 30 Jun 2026 | 8 |
| 15 Jul 2018 | 30 Jun 2026 | 7 |

**Compatibility:** DATEDIF works in Excel and Google Sheets but is not listed in Excel's function wizard.

Full guide: <https://cmsjhlabs.github.io/posts/excel-calculate-age-years-of-service.html>

### How do I highlight overdue dates?

Use a conditional formatting rule with a formula; apply it to the whole row by anchoring the column.

```
=AND($C2<TODAY(), $E2<>"Done")
```

| Due | Status | Highlight? |
|---|---|---|
| Past | Open | yes |
| Past | Done | no |

Full guide: <https://cmsjhlabs.github.io/posts/excel-conditional-formatting-formula-rules.html>

### How do I find the Monday of the week for a date?

Subtract the weekday number (Monday = 1) and add 1.

```
=A2 - WEEKDAY(A2, 2) + 1
```

| Date | Monday |
|---|---|
| Thu 05 Mar 2026 | 02 Mar 2026 |

Full guide: <https://cmsjhlabs.github.io/posts/social-media-content-calendar-excel-index-aggregate.html>

### How do I fix a column of mixed DD/MM and MM/DD dates?

Dates that look like text cannot be fixed by formatting alone. Test whether the cell is a real date; if not, split the text and rebuild with DATE.

```
=IF(ISNUMBER(A2), A2, DATE(RIGHT(A2,4), MID(A2,4,2), LEFT(A2,2)))
```

| Text (DD/MM/YYYY) | Result |
|---|---|
| 25/03/2026 | 25 Mar 2026 |

**Compatibility:** Only use this when you know the text is DD/MM/YYYY. Ambiguous values like 04/03/2026 need a decision about the source format first.

Full guide: <https://cmsjhlabs.github.io/posts/fix-mixed-date-formats-spreadsheet.html>

### How do I count school weeks in a term?

NETWORKDAYS.INTL lets you choose which weekdays count; divide by the days per week.

```
=NETWORKDAYS.INTL(B6, C6, 1)/5
```

| Start | End | Weeks |
|---|---|---|
| Mon 02 Feb 2026 | Fri 03 Apr 2026 | 9 |

Full guide: <https://cmsjhlabs.github.io/posts/how-to-calculate-school-weeks-plan-lessons-per-term-excel-networkdays.html>

### When is the next recurring due date after today?

Step forward in months from the first date until it passes today, or use EDATE with a month count.

```
=EDATE(A2, DATEDIF(A2, TODAY(), "m") + 1)
```

| First | Today | Next |
|---|---|---|
| 15 Jan 2026 | 20 Mar 2026 | 15 Apr 2026 |

Full guide: <https://cmsjhlabs.github.io/posts/home-maintenance-schedule-checklist-excel.html>
