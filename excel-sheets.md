# 📈 Excel & Google Sheets Cheatsheet

Excel and Google Sheets are powerful spreadsheet applications for data analysis, visualization, and business calculations. This guide covers essential functions, formulas, and productivity tips.

---

## 🚀 Quick Start

### Basic Interface Navigation

| Action | Excel | Google Sheets |
|--------|-------|---------------|
| New spreadsheet | `Ctrl+N` | `Ctrl+N` / File → New |
| Save | `Ctrl+S` | `Ctrl+S` (Auto-saves) |
| Open | `Ctrl+O` | `Ctrl+O` |
| Insert sheet | `Shift+F11` | `+` button at bottom |
| Move to next sheet | `Ctrl+PageDown` | `Ctrl+PageDown` |
| Move to previous sheet | `Ctrl+PageUp` | `Ctrl+PageUp` |

---

## 📋 Essential Functions

### Math & Statistical Functions

| Function | Description | Example |
|----------|-------------|---------|
| `SUM()` | Add numbers | `=SUM(A1:A10)` |
| `AVERAGE()` | Calculate mean | `=AVERAGE(B1:B10)` |
| `COUNT()` | Count numbers | `=COUNT(C1:C10)` |
| `COUNTA()` | Count non-empty cells | `=COUNTA(A1:A10)` |
| `MAX()` | Find maximum value | `=MAX(D1:D10)` |
| `MIN()` | Find minimum value | `=MIN(D1:D10)` |
| `MEDIAN()` | Find middle value | `=MEDIAN(E1:E10)` |
| `STDEV()` | Standard deviation | `=STDEV(F1:F10)` |
| `ROUND()` | Round number | `=ROUND(G1,2)` |
| `ABS()` | Absolute value | `=ABS(H1)` |

### Text Functions

| Function | Description | Example |
|----------|-------------|---------|
| `CONCATENATE()` | Join text strings | `=CONCATENATE(A1," ",B1)` |
| `TEXTJOIN()` | Join with delimiter | `=TEXTJOIN(", ",TRUE,A1:C1)` |
| `LEFT()` | Extract left characters | `=LEFT(A1,5)` |
| `RIGHT()` | Extract right characters | `=RIGHT(A1,3)` |
| `MID()` | Extract middle characters | `=MID(A1,2,4)` |
| `LEN()` | Count characters | `=LEN(A1)` |
| `FIND()` | Find position of text | `=FIND("cat",A1)` |
| `UPPER()` | Convert to uppercase | `=UPPER(A1)` |
| `LOWER()` | Convert to lowercase | `=LOWER(A1)` |
| `PROPER()` | Convert to proper case | `=PROPER(A1)` |
| `TRIM()` | Remove extra spaces | `=TRIM(A1)` |
| `SUBSTITUTE()` | Replace text | `=SUBSTITUTE(A1,"old","new")` |

### Logical Functions

| Function | Description | Example |
|----------|-------------|---------|
| `IF()` | Conditional logic | `=IF(A1>10,"High","Low")` |
| `AND()` | Multiple conditions (all true) | `=IF(AND(A1>5,B1<10),"Valid","Invalid")` |
| `OR()` | Multiple conditions (any true) | `=IF(OR(A1="Yes",B1="True"),"Approved","Rejected")` |
| `NOT()` | Reverse logical value | `=IF(NOT(A1="Closed"),"Open","Closed")` |
| `IFERROR()` | Handle errors | `=IFERROR(VLOOKUP(A1,B:C,2,FALSE),"Not found")` |
| `IFS()` | Multiple conditions | `=IFS(A1>10,"High",A1>5,"Medium",TRUE,"Low")` |

### Lookup & Reference Functions

| Function | Description | Example |
|----------|-------------|---------|
| `VLOOKUP()` | Vertical lookup | `=VLOOKUP(A1,B:D,3,FALSE)` |
| `HLOOKUP()` | Horizontal lookup | `=HLOOKUP(A1,B:D,2,FALSE)` |
| `INDEX()` | Get value by row/column | `=INDEX(A1:C10,5,2)` |
| `MATCH()` | Find position | `=MATCH("Apple",A1:A10,0)` |
| `XLOOKUP()` | Advanced lookup | `=XLOOKUP(A1,B1:B10,C1:C10)` |
| `OFFSET()` | Return offset range | `=OFFSET(A1,2,3,1,1)` |
| `INDIRECT()` | Reference by text string | `=INDIRECT("A"&B1)` |

---

## 📊 Data Analysis

### Sorting & Filtering

| Action | Excel | Google Sheets |
|--------|-------|---------------|
| Sort A-Z | Data → Sort | Data → Sort range |
| Custom sort | Data → Sort | Data → Sort range → Advanced range sorting options |
| Filter | Data → Filter | Data → Create a filter |
| Clear filter | Data → Clear | Data → Turn off filter |

### Pivot Tables

| Step | Excel | Google Sheets |
|------|-------|---------------|
| Create | Insert → PivotTable | Insert → Pivot table |
| Add fields | Drag fields to areas | Add fields to Rows/Columns/Values |
| Filter | Add to Filters area | Add to Filter |
| Group | Right-click → Group | Right-click → Create pivot group report |

### Data Analysis Functions

| Function | Description | Example |
|----------|-------------|---------|
| `SUMIF()` | Conditional sum | `=SUMIF(A:A,"Sales",B:B)` |
| `SUMIFS()` | Multiple conditional sum | `=SUMIFS(B:B,A:A,"Sales",C:C,">1000")` |
| `COUNTIF()` | Conditional count | `=COUNTIF(A:A,"Completed")` |
| `COUNTIFS()` | Multiple conditional count | `=COUNTIFS(A:A,"Sales",B:B,">100")` |
| `AVERAGEIF()` | Conditional average | `=AVERAGEIF(A:A,"Region A",B:B)` |
| `UNIQUE()` | Get unique values | `=UNIQUE(A1:A10)` |
| `SORT()` | Sort range | `=SORT(A1:B10,1,TRUE)` |
| `FILTER()` | Filter range | `=FILTER(A1:C10,B1:B10>100)` |

---

## 📈 Charts & Visualization

### Chart Types

| Chart Type | Best For | Quick Create |
|------------|----------|--------------|
| **Column/Bar** | Comparing categories | `Alt+F1` (Excel) |
| **Line** | Trends over time | `Alt+F1` (Excel) |
| **Pie** | Proportions | Select data → Insert → Chart |
| **Scatter** | Correlation between two variables | Select data → Insert → Scatter |
| **Area** | Show magnitude over time | Select data → Insert → Area |
| **Combo** | Mixed chart types | Select data → Insert → Combo |

### Chart Elements

| Element | Description |
|---------|-------------|
| **Chart Title** | Descriptive title |
| **Axis Labels** | X and Y axis descriptions |
| **Legend** | Key for series |
| **Data Labels** | Values on data points |
| **Gridlines** | Reference lines |
| **Trendline** | Shows trend in data |

### Quick Chart Creation

```excel
# Excel Quick Chart
1. Select your data range
2. Press Alt+F1 for default chart
3. Press F11 to move chart to new sheet

# Google Sheets Quick Chart
1. Select your data range
2. Insert → Chart
3. Choose chart type and customize
```

---

## 🔧 Formulas & References

### Cell References

| Type | Description | Example |
|------|-------------|---------|
| **Relative** | Changes when copied | `=A1+B1` |
| **Absolute** | Doesn't change when copied | `=$A$1+B1` |
| **Mixed** | Partially absolute | `=$A1+B$1` |
| **3D Reference** | Reference across sheets | `=Sheet1!A1+Sheet2!A1` |

### Named Ranges

| Action | Excel | Google Sheets |
|--------|-------|---------------|
| Create name | Formulas → Define Name | Data → Named ranges |
| Manage names | Name Manager | Data → Named ranges |
| Use in formula | `=SUM(MyRange)` | `=SUM(MyRange)` |

### Array Formulas

| Function | Description | Example |
|----------|-------------|---------|
| `TRANSPOSE()` | Switch rows/columns | `=TRANSPOSE(A1:C1)` |
| `MMULT()` | Matrix multiplication | `=MMULT(A1:B2,C1:D2)` |
| `FREQUENCY()` | Frequency distribution | `=FREQUENCY(data,bins)` |

---

## 💡 Advanced Features

### Conditional Formatting

| Rule Type | Example Use |
|-----------|-------------|
| **Highlight cells** | Highlight cells > 100 |
| **Data bars** | Visualize values with bars |
| **Color scales** | Heat map coloring |
| **Icon sets** | Status indicators |
| **Custom formula** | `=A1>AND(B1="Complete")` |

### Data Validation

| Type | Purpose | Example |
|------|---------|---------|
| **Whole number** | Limit to integers | Between 1 and 100 |
| **Decimal** | Limit to decimals | Between 0.0 and 10.0 |
| **List** | Dropdown selection | `="Option1,Option2,Option3"` |
| **Date** | Date range validation | Between today and 30 days |
| **Custom formula** | Complex validation | `=AND(A1>0,A1<100)` |

### Protection & Security

| Feature | Purpose |
|---------|---------|
| **Lock cells** | Prevent editing |
| **Protect sheet** | Password protection |
| **Protect workbook** | Prevent structural changes |
| **Allow edit ranges** | Specific editable areas |

---

## 🛠️ Automation

### Macros (Excel)

```vba
' Simple Macro Example
Sub FormatData()
    Selection.NumberFormat = "$#,##0.00"
    Selection.Font.Bold = True
    With Selection.Interior
        .Color = RGB(200, 200, 200)
    End With
End Sub
```

### Google Apps Script

```javascript
// Simple Google Apps Script Example
function formatData() {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  var range = sheet.getSelection().getActiveRange();
  range.setNumberFormat("$#,##0.00");
  range.setFontWeight("bold");
  range.setBackground("#c8c8c8");
}
```

---

## 📚 Resources

| Resource | Description |
|----------|-------------|
| [Microsoft Excel Help](https://support.microsoft.com/excel) | Official Excel documentation |
| [Google Sheets Help](https://support.google.com/sheets) | Official Google Sheets documentation |
| [Exceljet](https://exceljet.net/) | Excel tips, formulas, and shortcuts |
| [Spreadsheet Point](https://spreadsheetpoint.com/) | Excel and Google Sheets tutorials |
| [Contextures Blog](https://www.contextures.com/) | Advanced Excel techniques |
| [MrExcel Message Board](https://www.mrexcel.com/board/) | Excel help forum |
| [Google Apps Script Guide](https://developers.google.com/apps-script) | Google Sheets automation |
| [Excel Easy](https://www.excel-easy.com/) | Step-by-step Excel tutorials |
| [DataCamp Excel Courses](https://www.datacamp.com/courses/free-introduction-to-excel) | Free Excel course |

---