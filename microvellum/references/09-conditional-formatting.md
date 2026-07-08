# Conditional Formatting — Complete Reference

Source: Stimulsoft Reports & Dashboards User Manual (2026)

---

## What is Conditional Formatting

Conditional formatting changes the appearance of a component (color, font, border,
visibility) based on the value of a data field or expression. Applied via the
**Conditions** property of any component or band.

---

## Accessing Conditions

- Select a component or band
- In the Properties panel: **Conditions** property → click to open editor
- Or: **Home tab → Conditions** button
- Or: Right-click component → Conditions

---

## Condition Types

### Value Condition
Uses a wizard to compare a data column against a value:

| Field | Description |
|---|---|
| Column | The data column to evaluate |
| Operation | equal to, not equal to, between, greater than, less than, containing, beginning with, etc. |
| Value | The comparison value |
| Type | Percentage or Value (for numeric comparisons) |

### Expression Condition
Write a VB.Net expression that returns Boolean:
```vb
Products.Quantity < 6
Products.UnitPrice > 100
Line And 1 = 1                         — odd rows
Hardware.Name Like "Avantech*"
```

### Multi-Part Conditions
Combine multiple sub-conditions:
- **All** — all sub-conditions must be true (logical AND)
- **Any** — at least one sub-condition must be true (logical OR)

---

## Formatting Options

When a condition is true, these formatting overrides apply:

| Option | Description |
|---|---|
| Font Name | Override font family |
| Font Size | Override font size |
| Font Bold | Make bold |
| Font Italic | Make italic |
| Font Underlined | Add underline |
| Text Color | Override text color |
| Back Color | Override background color |
| Borders | Override border settings |
| Enabled | Show or hide the component |

---

## Alternating Row Colors

The most common use — alternate band/row colors for readability.

### Method 1: Conditions on the DataBand
Add a condition to the DataBand:
```vb
' VB.Net — odd rows:
(Line And 1) = 1
```
Set the BackColor override to the alternate color.

### Method 2: OddStyle / EvenStyle properties
Set `OddStyle` and `EvenStyle` properties on the DataBand to pre-defined style names.
This is cleaner and doesn't require writing condition expressions.

---

## Data Bar Condition

Displays a visual bar proportional to a numeric value:
- Appears inside the cell as a progress-bar style indicator
- Set minimum/maximum values for the scale
- Choose bar color, direction, and style

---

## Color Scale Condition

Colors cells on a gradient scale from low to high values:
- Set low, medium, and high threshold colors
- Each cell gets a color interpolated from the scale based on its value

---

## Icon Set Condition

Displays icons in cells based on value ranges:
- Choose from built-in icon sets (arrows, traffic lights, flags, etc.)
- Set value ranges for each icon
- Sub-conditions define which icon to show for which range

---

## Conditional Formatting on Cross-Tables

Cross-Table components support conditions applied to cells based on:
- Row header values
- Column header values
- Summary cell values

Access via the Cross-Tab editor → Conditions tab.

---

## Visual Styles Menu

Right-click a condition to access the Visual Styles menu for quick presets:
- Font styles (Bold, Italic, etc.)
- Text and background colors
- Border presets
- Component enabled/disabled toggle

---

## Practical Examples

### Highlight low stock
```vb
' Condition: Expression
Products.UnitsInStock < 6

' Formatting: BackColor = Yellow, FontBold = True
```

### Hide a row based on a value
```vb
' Condition: Expression
Products.Quantity = 0

' Formatting: Enabled = False
```

### Bold specific hardware items
```vb
' Condition: Expression
Hardware.Name Like "Charnière*"

' Formatting: FontBold = True
```

### Color code finished ends
```vb
' Condition: Expression
strLeftFEVar = "G"

' Formatting: BackColor = LightGreen
```

### Alternate row colors (VB.Net)
```vb
' Condition on DataBand: Expression
(Line And 1) = 1

' Formatting: BackColor = #F0F0F0
```
