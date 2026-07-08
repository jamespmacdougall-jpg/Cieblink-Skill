# Expressions & Text — Complete Reference

Source: Stimulsoft Reports & Dashboards User Manual (2026)

---

## What is an Expression

An expression is a combination of text, mathematical/logical operators, constants,
functions, field names, controls, and properties. Expressions are enclosed in `{ }`.
The report engine processes each expression and replaces it with its calculated value.

---

## Expression Syntax Rules

### Plain text (no calculation)
```
MyText        → printed as-is
12345         → printed as-is
```

### Calculated values (inside `{ }`)
```
Value = {1 + 2}                         → prints: Value = 3
ValueA = {1 + 2}, ValueB = {2 + 3}      → prints: ValueA = 3, ValueB = 5
```

### Multiple code insertions — unlimited
```
{Products.Name} costs {Products.UnitPrice}
```

### Nesting is NOT allowed
```
Value = {1 + 2 + {2 + 3}}   ← INVALID — will fail
```

### Multi-line expressions
Press Enter inside the expression editor for multi-line output:
```
Value:
 {1+2} {3+4}
```
Renders as two lines.

---

## Referencing Data

### Data column
```
{DataSource.ColumnName}
{Customers.CompanyName}
```

### Navigate a relation (traverse to parent/related data)
```
{DataSource.RelationName.ColumnName}
{Products.ParentCategories.CategoryName}
```
Chained relations work — no limit on depth:
```
{OrderDetails.ParentProducts.ParentCategories.CategoryName}
```

### Raw data without type conversion
```
' VB.Net:
{Products.Item("ProductName")}

' C# (not used in Microvellum):
{Products["ProductName"]}
```

### Component properties
```
{MyComponent.Name}
{MyComponent.Width * MyComponent.Height}
{MyComponent.HyperlinkValue}
```

---

## Variables

Create variables in the Data Dictionary, then reference in expressions:
```
{MyVariable}
{MyVariable + 10}
```

> **VB.Net note:** Variable names are NOT case sensitive in VB.Net.
> They ARE case sensitive in C#. Microvellum uses VB.Net.

---

## Aliases

Variables/data sources can have aliases. Use square brackets when aliases
contain spaces or special characters:
```
{MyBestVariable}          — no special chars (brackets optional)
{[my best variable]}      — spaces (brackets REQUIRED)
{[Variable&Values]}       — special chars (brackets REQUIRED)
```

---

## Using .NET Framework Methods

Any .NET method available for the data type can be used:
```
{MyString.Trim()}
{"Test".ToUpper()}                   → "TEST"
{MyString.Length}
{Math.Round(MyValue, 2)}
{Math.Sqrt(MyValue)}
{MyValue.ToString() + " times"}
{Today.ToString("d")}                → short date format
```

---

## Conditional Expressions

### IIF function (VB.Net and C#)
```
{IIF(Condition, ValueIfTrue, ValueIfFalse)}
{IIF(Products.Qty < 6, "Low Stock", "OK")}
{IIF(Hardware.Name Like "Avantech*", KitAvantech(Hardware.Name,1), Hardware.Name)}
```

> **Microvellum uses VB.Net — always use IIF(), not the C# ternary operator.**

---

## Text Component Key Properties

| Property | Description |
|---|---|
| `WordWrap` | Wrap text to next line |
| `CanGrow` | Component grows taller to fit content |
| `CanShrink` | Component shrinks if content is small |
| `CanBreak` | Split across pages (band must also have CanBreak=True) |
| `AllowHtmlTags` | Render HTML tags in text (br, b, i, u, etc.) |
| `ProcessAt` | `Default` or `End of Report` (use End of Report for running totals) |
| `TextOnly` | Output expression text literally without evaluation |
| `HideZeros` | Don't print zero numeric values |
| `LineLimit` | Only show fully visible lines (no partial bottom lines) |
| `MaxNumberOfLines` | Max lines when growing (0 = unlimited) |
| `Angle` | Text rotation in degrees, anticlockwise |
| `LinesOfUnderline` | Underline style below the component |
| `ShrinkFontToFit` | Shrink font until text fits the component |
| `ShrinkFontToFitMinimumSize` | Minimum font size for ShrinkFontToFit |
| `ReportTo` | Continue overflow into another named text component |
| `ProcessingDuplicates` | Merge/Hide/RemoveText duplicate adjacent values |
| `TextOptions.Trimming` | None / Character / Word / EllipsisCharacter / EllipsisWord / EllipsisPath |
| `HorAlignment` | Left / Center / Right / Width (justified) |
| `VertAlignment` | Top / Center / Bottom |

---

## Processing Duplicates

`ProcessingDuplicates` property merges or hides cells with identical values:

| Value | Behavior |
|---|---|
| `Merge` | Identical adjacent cells are merged into one |
| `Hide` | First cell stays; duplicates are removed |
| `RemoveText` | First cell stays at size; duplicates stay but text is cleared |
| `GlobalMerge` | Like Merge but works across components with different names |
| `GlobalHide` | Like Hide but ignores component name |
| `GlobalRemoveText` | Like RemoveText but ignores component name |

---

## HTML Tags in Text (AllowHtmlTags = True)

| Tag | Effect |
|---|---|
| `<b>` | Bold |
| `<i>` | Italic |
| `<u>` | Underline |
| `<s>` | Strikethrough |
| `<em>` | Emphasis (italic) |
| `<strong>` | Strong (bold) |
| `<sup>` | Superscript |
| `<sub>` | Subscript |
| `<br>` | Line break |
| `<p>` | Paragraph |
| `<ol>` / `<ul>` | Ordered / unordered list |
| `<font color="red">` | Font color |
| `<font face="Arial">` | Font face |
| `<font size="14">` | Font size |
| `<background-color>` | Background color |
| `<text-align>` | Text alignment |
| `<letter-spacing>` | Letter spacing |
| `<word-spacing>` | Word spacing |
| `<line-height>` | Line height |

> In the Rapport Sommaire, product comments use `<br>` tags from the database.
> These render as line breaks because `AllowHtmlTags=True` and `CanGrow=True` are set.

---

## Rich Text

Use the **RichText** component for RTF-formatted text. It supports:
- RTF content loaded from file, data field, or expression
- Expressions embedded within RTF using `{ }` syntax
- `CanBreak` for splitting across pages

---

## AutoSize

- `CanGrow = True` — component expands vertically to fit content
- `CanShrink = True` — component shrinks if content is smaller
- `GrowToHeight` — match height of adjacent component (for aligned side-by-side layouts)

---

## Page Break Control

`CanBreak` on bands and components controls page-split behavior:

- `CanBreak = False` (default): entire component/band moves to next page
- `CanBreak = True`: component/band splits — first part stays, rest moves to next page

Works on: Text, RichText, Image, Band, Panel

> For Text's CanBreak to work, the **containing band** must also have `CanBreak = True`.

`Break if Less Than` — forces new page if free space % is below this threshold (0 = off).
