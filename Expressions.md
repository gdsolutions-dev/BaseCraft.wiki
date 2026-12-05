Expressions are small formulas, written with the same rules as in Microsoft Access. You use them for default values, validation rules, calculated fields, query criteria and calculated columns, and form and report controls.

## Where expressions are used

| Place | Example |
|---|---|
| Table field: **Default Value** | `Date()` |
| Table field: **Validation Rule** | `>=0 And <=100` |
| Table: **Validation Rule** (whole record) | `[EndDate] >= [StartDate]` |
| **Calculated** field (see [Tables](Tables)) | `[Quantity] * [UnitPrice]` |
| Query: **Criteria** and **Or** rows, calculated columns, **Update To** (see [Queries](Queries)) | `Total: [Quantity] * [Price]` |
| Form and report controls (Control Source, conditional formatting, filters; see [Forms](Forms) and [Reports](Reports)) | `=[FirstName] & " " & [LastName]` |
| Macro conditions and arguments (see [Macros and Events](Macros-and-Events)) | `[TempVars]![n] > 3` |

An expression that starts with `=` in a control is calculated. In a **Validation Rule** or a query criterion you can omit the left side: `>=0` means "the value is greater than or equal to 0".

## Writing expressions

### Values

| Kind | How to write it |
|---|---|
| Field | In square brackets: `[UnitPrice]`. In a query, a field of a table: `[Orders].[Total]` |
| Text | In double quotes: `"Paris"` |
| Number | `12`, `3.5` (the decimal separator follows your region) |
| Date | Between `#` signs: `#2026-12-31#` (written in your region's format) |
| Constants | `True`, `False`, `Null` |

Names are not case-sensitive. A criterion can compare a field with a text without quotes (for example `Paris`).

### Operators

| Group | Operators |
|---|---|
| Arithmetic | `+`, `-`, `*`, `/`, `\` (integer division), `^` (power), `Mod` |
| Comparison | `=`, `<>`, `<`, `<=`, `>`, `>=`, `Between … And …`, `Like`, `In (…)`, `Is Null`, `Is Not Null` |
| Logical | `And`, `Or`, `Not`, `Xor` |
| Text | `&` (joins texts) |

- `Like` uses the Access wildcards: `*` (any characters), `?` (one character), `#` (one digit), `[abc]` and `[a-z]` (one character of a set), `[!abc]` (not in the set). Example: `Like "A*"`.
- A calculation with `Null` gives `Null`. Use `Nz([Field], 0)` to replace `Null` with another value.
- `Round` uses banker's rounding, as in Access.

> **Note:** In queries, an expression can also contain a subquery in parentheses, and `Exists (SELECT …)`.

### French and English names

You write expressions in the language of the interface. In an English BaseCraft you type `IIf(`, `And`, `True`. In a French BaseCraft you type `VraiFaux(`, `Et`, `Vrai`. The expression is stored in a neutral form, so a database written in one language opens in another: the functions and keywords are shown in the language of the interface. In the same way, the decimal point and the list separator follow your region: a comma in the arguments (`Left(x, 3)`), or a semicolon (`Left(x; 3)`) in regions that use the decimal comma.

### References to forms and temporary variables

Forms, macros and parameter queries can read `[Forms]![FormName]![ControlName]`, `[Reports]![ReportName]![ControlName]` and `[TempVars]![Name]`. Those references are not allowed in table rules and defaults.

## The Expression Builder

The Expression Builder helps you write an expression without remembering names.

To use it:

1. Click the **…** button next to an expression property (in Design view, in the Property Sheet or in a query grid cell), or click **Builder** on the ribbon.
2. Type in the box **Enter an expression**, or pick items:
   - **Expression Elements**: **Functions**, **Fields**, **Operators** and **Constants**.
   - **Expression Categories**: for functions, the categories listed below; for operators, **Arithmetic**, **Comparison**, **Logical** and **String**.
   - **Expression Values**: double-click an item to insert it. Functions are inserted with the names of their arguments.
3. Click OK. If the expression is not valid, BaseCraft underlines the faulty part and explains the problem.

## Function reference

Function names shown below in the first column are used in an English BaseCraft. The second column gives the French name shown in a French BaseCraft.

### Text

| Function | French name | Description |
|---|---|---|
| `Len` | `NbCar` | Returns the number of characters in a text. |
| `Left` | `Gauche` | Returns the first characters of a text. |
| `Right` | `Droite` | Returns the last characters of a text. |
| `Mid` | `ExtracChaîne` | Extracts part of a text starting at a position. |
| `Trim` | `SupprEspace` | Removes the spaces at the start and end of a text. |
| `LTrim` | `SupprEspaceG` | Removes the spaces at the start of a text. |
| `RTrim` | `SupprEspaceD` | Removes the spaces at the end of a text. |
| `UCase` | `Majuscule` | Converts a text to upper case. |
| `LCase` | `Minuscule` | Converts a text to lower case. |
| `InStr` | `DansChaîne` | Returns the position of one text inside another, or 0 if absent. |
| `Replace` | `Remplacer` | Replaces each occurrence of a text with another one. |
| `Space` | `Espace` | Returns a text made of the requested number of spaces. |
| `String` | `Chaîne` | Repeats a character the requested number of times. |
| `StrComp` | `CompChaîne` | Compares two texts and returns -1, 0 or 1. |
| `Format` | `Format` | Formats a value using a named or custom format. |

### Number

| Function | French name | Description |
|---|---|---|
| `Round` | `Arrondi` | Rounds a number to the requested decimals (banker's rounding). |
| `Int` | `Ent` | Returns the integer part of a number, rounded down. |
| `Fix` | `Tronque` | Returns the integer part of a number by dropping the decimals. |
| `Abs` | `Abs` | Returns the absolute value of a number. |
| `Sgn` | `Signe` | Returns the sign of a number: -1, 0 or 1. |
| `Sqr` | `RacineCarrée` | Returns the square root of a number. |

### Date and time

| Function | French name | Description |
|---|---|---|
| `Date` | `Date` | Returns today's date. |
| `Time` | `Temps` | Returns the current time. |
| `Now` | `Maintenant` | Returns the current date and time. |
| `Year` | `Année` | Returns the year of a date. |
| `Month` | `Mois` | Returns the month of a date (1 to 12). |
| `Day` | `Jour` | Returns the day of the month of a date. |
| `Hour` | `Heure` | Returns the hour of a date and time value (0 to 23). |
| `Minute` | `Minute` | Returns the minutes of a date and time value. |
| `Second` | `Seconde` | Returns the seconds of a date and time value. |
| `Weekday` | `JourSem` | Returns the day of the week of a date (1 for Sunday). |
| `DateAdd` | `AjDate` | Adds an interval (days, months, years...) to a date. |
| `DateDiff` | `DiffDate` | Computes the number of intervals between two dates. |
| `DatePart` | `PartDate` | Returns a part of a date (year, quarter, week...). |
| `DateSerial` | `SérieDate` | Builds a date from a year, a month and a day. |
| `TimeSerial` | `SérieHeure` | Builds a time from hours, minutes and seconds. |

### Logic

| Function | French name | Description |
|---|---|---|
| `IIf` | `VraiFaux` | Returns the second value if the condition is true, the third one otherwise. |
| `Nz` | `Nz` | Replaces a Null value with a substitute (zero or an empty string by default). |
| `IsNull` | `EstNull` | Tells whether the value is Null. |
| `IsNumeric` | `EstNum` | Tells whether the value can be read as a number. |
| `IsDate` | `EstDate` | Tells whether the value can be read as a date. |

### Conversion

| Function | French name | Description |
|---|---|---|
| `Val` | `Val` | Reads the leading digits of a text and returns the matching number. |
| `CStr` | `CChaîne` | Converts a value to text. |
| `Str` | `Str` | Converts a number to text, with a leading space when it is zero or positive. |
| `CInt` | `CEnt` | Converts a value to an integer. |
| `CLng` | `CEntLong` | Converts a value to a long integer. |
| `CDbl` | `CRéel` | Converts a value to a floating-point number. |
| `CCur` | `CMonétaire` | Converts a value to currency. |
| `CDate` | `CDate` | Converts a value to a date. |
| `CBool` | `CBool` | Converts a value to Yes/No. |

### Aggregate

| Function | French name | Description |
|---|---|---|
| `Sum` | `Somme` | Returns the sum of the values in the group. |
| `Avg` | `Moyenne` | Returns the average of the values in the group. |
| `Count` | `Compte` | Returns the number of non-Null values in the group; Count(*) counts the records. |
| `Min` | `Min` | Returns the smallest value in the group. |
| `Max` | `Max` | Returns the largest value in the group. |
| `First` | `Premier` | Returns the value of the first record in the group. |
| `Last` | `Dernier` | Returns the value of the last record in the group. |
| `StDev` | `EcartType` | Returns the standard deviation of the values in the group (sample). |
| `StDevP` | `EcartTypeP` | Returns the standard deviation of the values in the group (population). |
| `Var` | `Var` | Returns the variance of the values in the group (sample). |
| `VarP` | `VarP` | Returns the variance of the values in the group (population). |

> **Note:** The aggregate functions are only allowed where there is a group to compute them over: a totals query (see [Queries](Queries)) or a report group (see [Reports](Reports)). They are refused in a field rule, a default value or a filter. `Count(*)` counts the records.

### Arguments and notes

- `IIf(condition, valueIfTrue, valueIfFalse)`: `IIf([Qty] > 10, "Bulk", "Single")`.
- `Format(value, "format")` accepts the named formats of the Format property, or a custom format. It cannot be used in queries on a PostgreSQL or SQL Server server (see [PostgreSQL](PostgreSQL)).
- `DateAdd`, `DateDiff` and `DatePart` take an interval as first argument, as in Access (`"yyyy"` year, `"q"` quarter, `"m"` month, `"y"` day of year, `"d"` day, `"w"` weekday, `"ww"` week, `"h"` hour, `"n"` minute, `"s"` second).
- `Weekday` returns 1 for Sunday by default.
- `Date()`, `Now()` and `Time()` take no argument.

## Errors

When an expression cannot be read, BaseCraft shows a message such as "Unknown function", "Wrong number of arguments for this function", "The expression is incomplete" or "A closing bracket is missing". In a table, the design cannot be saved until every expression is valid. An expression that uses a field that does not exist is refused.

See also: [Tables](Tables), [Queries](Queries), [Forms](Forms), [Reports](Reports), [Macros and Events](Macros-and-Events), [Python](Python)
