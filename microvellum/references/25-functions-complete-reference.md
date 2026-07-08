# Complete Functions Reference — All Built-in Functions

Source: Stimulsoft Reports & Dashboards User Manual (2026), Part IV Section 32.
Every function available in the report expression editor, with full signatures and examples.

> **Note on data types:** When processing number values, the result type depends on argument types.
> For most calculations use Decimal for precision; Double for performance.
> Count and CountDistinct always return Int64.

---

## Date Functions

| Function | Description | Example | Returns |
|---|---|---|---|
| `{AddDays(date, n)}` | Add n days (can be negative) | `{AddDays(DateSerial(2022,1,1), 10)}` → 11.01.2022 | DateTime |
| `{AddHours(date, n)}` | Add n hours | `{AddHours(DateSerial(2022,1,1), 5)}` → 01.01.2022 05:00 | DateTime |
| `{AddMilliseconds(date, n)}` | Add n milliseconds | `{AddMilliseconds(DateSerial(2022,1,1), 500)}` | DateTime |
| `{AddMinutes(date, n)}` | Add n minutes | `{AddMinutes(DateSerial(2022,1,1), 30)}` → 00:30 | DateTime |
| `{AddMonths(date, n)}` | Add n months | `{AddMonths(DateSerial(2022,1,1), 2)}` → 01.03.2022 | DateTime |
| `{AddSeconds(date, n)}` | Add n seconds | `{AddSeconds(DateSerial(2022,1,1), 30)}` | DateTime |
| `{AddYears(date, n)}` | Add n years | `{AddYears(DateSerial(2022,1,1), 1)}` → 01.01.2023 | DateTime |
| `{DateDiff(date1, date2)}` | Distance between dates | `{DateDiff(DateSerial(2022,1,30), DateSerial(2022,1,1))}` → 29 days | TimeSpan |
| `{DateSerial(y, m, d)}` | Build a date | `{DateSerial(2022,1,30)}` → 1/30/2022 | DateTime |
| `{Day(date)}` | Day number from date | `{Day(DateSerial(2022,1,30))}` → 30 | Long |
| `{DayOfWeek(date)}` | Day name | `{DayOfWeek(DateSerial(2022,1,30))}` → Sunday | String |
| `{DayOfWeek(date, "de")}` | Day name in culture | `{DayOfWeek(date, "de")}` → Samstag | String |
| `{DayOfWeek(date, "en", false)}` | Lowercase day name | → sunday | String |
| `{DayOfWeek(date, true)}` | Use designer culture | | String |
| `{DayOfYear(date)}` | Day number in year | `{DayOfYear(DateSerial(2022,2,14))}` → 45 | Long |
| `{DaysInMonth(date)}` | Days in month | `{DaysInMonth(DateSerial(2024,2,1))}` → 29 (leap) | Long |
| `{DaysInMonth(year, month)}` | Days in specific month | `{DaysInMonth(2022,3)}` → 31 | Long |
| `{DaysInYear(year)}` | Days in year | `{DaysInYear(2024)}` → 366 | Long |
| `{FromOADate(n)}` | OLE Automation number to DateTime | `{FromOADate(45200)}` → 10.01.2023 | DateTime |
| `{Hour(date)}` | Hour from datetime | `{Hour(DataSource.Column)}` | Long |
| `{Minute(date)}` | Minutes from datetime | `{Minute(DataSource.Column)}` | Long |
| `{Month(date)}` | Month number | `{Month(DateSerial(2022,12,1))}` → 12 | Long |
| `{MonthIdent(date)}` | Month identifier from date | `{MonthIdent(DataSource.DocumentDate)}` | String |
| `{MonthName(date)}` | Month name | `{MonthName(DateSerial(2022,1,1))}` → January | String |
| `{MonthName(date, "de")}` | Month name in culture | `{MonthName(date, "de")}` → Februar | String |
| `{MonthName(date, false)}` | Lowercase month name | → january | String |
| `{Second(date)}` | Seconds from datetime | `{Second(DataSource.Column)}` | Long |
| `{TimeSerial(h, m, s)}` | Build a time | `{TimeSerial(1,14,20)}` → 01:14:20 | TimeSpan |
| `{ToJapaneseDateString(date)}` | Date in Japanese calendar | `{ToJapaneseDateString(DataSource.Date)}` | String |
| `{ToOADate(date)}` | DateTime to OLE number | `{ToOADate(DataSource.Date)}` | Double |
| `{WeekOfMonth(date)}` | Week number in month | `{WeekOfMonth(DataSource.SaleDate)}` | Long |
| `{WeekOfYear(date)}` | Week number in year | `{WeekOfYear(DataSource.SaleDate)}` | Long |
| `{Year(date)}` | Year from date | `{Year(DateSerial(2022,1,2))}` → 2022 | Long |

---

## Math Functions

| Function | Description | Example | Returns |
|---|---|---|---|
| `{Abs(n)}` | Absolute value | `{Abs(-42)}` → 42 | Double/Decimal/Long |
| `{Acos(n)}` | Inverse cosine (radians) | `{Acos(-1)}` → ~3.14 | Double |
| `{Asin(n)}` | Inverse sine (radians) | `{Asin(0)}` → 0 | Double |
| `{Atan(n)}` | Inverse tangent (radians) | `{Atan(-1)}` → ~-0.79 | Double |
| `{Ceiling(n)}` | Smallest integer ≥ n (no rounding) | `{Ceiling(25.9)}` → 26 | Double/Decimal |
| `{Cos(n)}` | Cosine of angle in radians | `{Cos(0)}` → 1 | Double |
| `{Div(a, b)}` | Division | `{Div(2, 1)}` → 2 | Double/Decimal/Long |
| `{Div(a, b, fallback)}` | Division with zero guard | `{Div(2, 0, 4)}` → 4 | Double/Decimal/Long |
| `{Exp(n)}` | e raised to power n | `{Exp(4)}` | Double |
| `{Floor(n)}` | Largest integer ≤ n (no rounding) | `{Floor(25.9)}` → 25 | Double/Decimal |
| `{Log(n)}` | Natural logarithm | `{Log(x)}` | Double |
| `{Maximum(a, b)}` | Larger of two values | `{Maximum(5, 9)}` → 9 | Long/Decimal/Double |
| `{Minimum(a, b)}` | Smaller of two values | `{Minimum(5, 9)}` → 5 | Long/Decimal/Double |
| `{Round(n)}` | Round to integer | `{Round(7.56)}` → 8 | Decimal/Double |
| `{Round(n, decimals)}` | Round to N decimal places | `{Round(5.7896, 3)}` → 5.790 | Decimal/Double |
| `{Sign(n)}` | 1, 0, or -1 | `{Sign(-157)}` → -1 | Long |
| `{Sin(n)}` | Sine of angle in radians | `{Sin(0)}` → 0 | Double |
| `{Sqrt(n)}` | Square root | `{Sqrt(4)}` → 2 | Double |
| `{Tan(n)}` | Tangent of angle in radians | `{Tan(90)}` → ~-1.995 | Double |
| `{Truncate(n)}` | Integer part without rounding | `{Truncate(Sqrt(5))}` → 2 | Double/Decimal |

---

## String Functions

| Function | Description | Example | Returns |
|---|---|---|---|
| `{Arabic(n)}` | Number to Arabic numeral spelling | `{Arabic(2)}` | String |
| `{DateToStr(date)}` | Date to text | `{DateToStr(DataSource.Column1)}` | String |
| `{Insert(str, pos, insert)}` | Insert text at position | `{Insert("25", 2, " dollars")}` → "25 dollars" | String |
| `{Left(str, n)}` | First n characters | `{Left("Beverages", 4)}` → "Beve" | String |
| `{Length(str)}` | Number of characters | `{Length("Beverages")}` → 9 | Int |
| `{Mid(str, start, n)}` | n chars from position | `{Mid("Beverages", 2, 3)}` → "ver" | String |
| `{Persian(n)}` | Number to Persian numeral | `{Persian(5)}` | String |
| `{Remove(str, pos, n)}` | Delete n chars from position | `{Remove("Beverages", 2, 3)}` → "Beages" | String |
| `{Replace(str, old, new)}` | Replace characters | `{Replace("Beverages","ver","NEW")}` → "BeNEWages" | String |
| `{Right(str, n)}` | Last n characters | `{Right("Beverages", 3)}` → "ges" | String |
| `{Roman(n)}` | Arabic to Roman numerals | `{Roman(4)}` → "IV" | String |
| `{Substring(str, skip, n)}` | n chars skipping first N | `{Substring("Beverages", 6, 3)}` → "ges" | String |
| `{ToCurrencyWords(n)}` | Number to currency words | `{ToCurrencyWords(100)}` → "One hundred dollars..." | String |
| `{ToCurrencyWords(n, false)}` | Without cents | `{ToCurrencyWords(100, false)}` → "One hundred dollars" | String |
| `{ToLowerCase(str)}` | All lowercase | `{ToLowerCase("EURO")}` → "euro" | String |
| `{ToOrdinal(n)}` | Number to ordinal | `{ToOrdinal(25)}` → "25th" | String |
| `{ToProperCase(str)}` | First letter capital, rest lowercase | `{ToProperCase("dOllars")}` → "Dollars" | String |
| `{ToUpperCase(str)}` | All uppercase | `{ToUpperCase("dollars")}` → "DOLLARS" | String |
| `{ToWords(n)}` | Number to words | `{ToWords(100)}` → "one hundred" | String |
| `{ToWords(n, true)}` | Capitalize first letter | `{ToWords(100, true)}` → "One hundred" | String |
| `{Trim(str)}` | Remove leading/trailing spaces | `{Trim("  hello  ")}` → "hello" | String |
| `{TryParseDecimal(str)}` | Can convert to Decimal? | `{TryParseDecimal("100")}` → true | Bool |
| `{TryParseDouble(str)}` | Can convert to Double? | | Bool |
| `{TryParseLong(str)}` | Can convert to Long? | `{TryParseLong("100")}` → true | Bool |

---

## Print State Functions (Row Comparison)

| Function | Description | Example |
|---|---|---|
| `{IsNull(DataSource, "Column")}` | True if value is null | `{IsNull(DataSource.Column)}` |
| `{Next(DataSource, "Column")}` | Value from next row (0 if next is null) | `{Next(DataSource, "Column")}` |
| `{Previous(DataSource, "Column")}` | Value from previous row (0 if null) | `{Previous(DataSource, "Column")}` |
| `{NextIsNull(DataSource, "Column")}` | True if next row is 0 or null | `{NextIsNull(DataSource, "Column")}` |
| `{PreviousIsNull(DataSource, "Column")}` | True if previous row is 0 or null | `{PreviousIsNull(DataSource, "Column")}` |

**Example — Next/Previous:**
Column contains values 2, 5, 9.
- `{Next(DataSource, "Column")}` → row1=5, row2=9, row3=null
- `{Previous(DataSource, "Column")}` → row1=null, row2=2, row3=5

---

## Programming Shortcut Functions

| Function | Description | Example |
|---|---|---|
| `{Choose(index, val1, val2, ...)}` | Value by 1-based index | `{Choose(DataSource.Category, "Expensive","Medium","Cheap")}` |
| `{Eval(expression_string)}` | Evaluate string as expression | `{Eval("10 + 5 * 2")}` → 20 |
| `{IIF(condition, true_val, false_val)}` | Conditional value | `{IIF(Qty < 6, "Low", "OK")}` |
| `{Rand()}` | Random number (0-1) | `{Rand()}` → e.g. 0.7345 |
| `{Runtime()}` | Report execution date/time | `{Runtime()}` |
| `{RuntimeIdentifier()}` | Runtime env identifier | Returns: NET472, NET8, NET10, NODE18, CHROME145, UNKNOWN |
| `{RuntimeName()}` | Runtime name | Returns: .NET Framework, .NET, Chrome, Node.js, Java |
| `{RuntimeOS()}` | Operating system | Returns: Windows, Linux, MacOS, iOS, Android |
| `{RuntimeType()}` | Runtime type | Returns: DotNet, Node, Browser, Java |
| `{RuntimeVersion()}` | Runtime version | Returns: 4.7.2, 8.0.101, 145 |
| `{Switch(cond1,val1, cond2,val2,...)}` | Multi-condition switch | `{Switch(Name=="Nancy","Manager", Name=="Andrew","Developer", Name!="","Junior")}` |

---

## Aggregate / Total Functions

### Band-associated totals (place on Header/Footer/GroupHeader/GroupFooter)
```
{Sum(DataSource.Column)}
{Sum(DataBand1, DataSource.Column)}       ' explicit band
{SumIf(col, condition)}                   ' conditional sum
{SumD(col)}                               ' Double result
{SumI(col)}                               ' Int64 result
{Count()}
{Count(DataBand1)}
{CountIf(condition)}
{CountIf(DataBand1, condition)}
{CountDistinct(DataSource.Column)}
{Average(DataSource.Column)}
{Max(DataSource.Column)}
{MaxDate(DataSource.Column)}
{MaxStr(DataSource.Column)}
{Min(DataSource.Column)}
{MinDate(DataSource.Column)}
{First(DataSource.Column)}
{Last(DataSource.Column)}
{Median(DataSource.Column)}
```

### Page/container totals (add "c" prefix)
```
{cSum(DataSource.Column)}
{cCount(DataBand1)}
{cCountIf(DataBand1, condition)}
{cSum(DataBand1, DataSource.Column)}
```

### Column totals (add "col" prefix)
```
{colSum(DataSource.Column)}
{colCount()}
{colCountIf(DataBand1, condition)}
```

### Master-Detail cross-level totals
```
{Count(MasterBand:DetailBand)}
{Sum(MasterBand:DetailBand, DataSource.Column)}
```

### Not-associated-with-bands totals (Totals. prefix — can go anywhere)
```
{Totals.Sum(DataBand1, DataSource.Column)}
{Totals.Count(DataBand1)}
{Totals.Average(DataBand1, DataSource.Column)}
{Totals.Sum(DataBand1)} → calculates at call site, not during rendering
```

### Conditional totals (If suffix)
```
{SumIf(DataSource.Col, DataSource.Col > 0)}
{CountIf(DataSource.Col == 0)}
{SumDIf(DataSource.Col, DataSource.Col > 0)}   ' Double + condition
```

### Return type suffixes
- No suffix → Decimal
- `D` suffix → Double (e.g. `SumD`, `AvgD`)
- `I` suffix → Int64 (e.g. `SumI`, `AvgI`)
- Count/CountDistinct always return Int64

---

## Sub-Report Parameters Pattern

When passing data from a master report to a sub-report:

```
' In the Sub-Report editor → Parameters tab:
' Name: CategoryID
' Expression: Categories.CategoryID

' In the sub-report page DataBand filter:
Products.CategoryID == (int)this["CategoryID"]

' Or for string parameter:
Products.Name == (string)this["ProductName"]
```

---

## TimeSpan Display Pattern (HH:MM from minutes)

Common pattern in labor time display across Microvellum reports:
```
{Math.Floor((Sum(Parts.dec101Labor))/60)}:{new TimeSpan(0,Math.Floor(Sum(Parts.dec101Labor)),0).ToString("mm")}
```
- `Math.Floor(total_minutes / 60)` = hours
- `new TimeSpan(0, total_minutes, 0).ToString("mm")` = minutes (2 digits)

---

## RoundUpDown Function (Microvellum-specific)

Used in cost/pricing reports:
```
{RoundUpDown(ProductCosts.ProductCostTotal * Products.Quantity, 2, True).ToString("c")}
{RoundUpDown(ProductPrices.ProductPriceTotal * Products.Quantity, 2, True).ToString("n2")}
```
Parameters: (value, decimal places, round up = True / round down = False)
