# Dashboard Building Guide

## Prerequisites

- Power BI Desktop (free download from Microsoft)
- Data files from the `data/` folder

---

## Step 1: Load Data

### 1.1 Open Power BI Desktop
- File → New

### 1.2 Get Data
1. Click **Get Data** → **Text/CSV**
2. Load each file in order:
   - `data/gcc_economic_data.csv` (Fact table)
   - `data/dim_countries.csv`
   - `data/dim_indicators.csv`
   - `data/dim_date.csv`

### 1.3 Transform Data (Power Query)
1. Click **Transform Data**
2. For each table, verify column types:
   - `value` → Decimal Number
   - `year` → Whole Number
   - `population_2023` → Decimal Number
3. Click **Close & Apply**

---

## Step 2: Create Relationships

1. Go to **Model** view (left sidebar)
2. Create relationships by dragging:

| Drag From | Drop On |
|-----------|---------|
| gcc_economic_data[country_code] | dim_countries[country_code] |
| gcc_economic_data[indicator_code] | dim_indicators[indicator_code] |
| gcc_economic_data[year] | dim_date[year] |

3. Verify all relationships are **Many-to-One**

---

## Step 3: Create Measures

1. Go to **Report** view
2. Click **New Table** → Enter: `_Measures = {""}`
3. Select `_Measures` table
4. For each measure in `dax_measures.md`:
   - Click **New Measure**
   - Paste the DAX formula
   - Press Enter

### Essential Measures (Create First)
- GDP Billions
- GDP Growth %
- GDP Per Capita
- Oman GDP Share %
- Unemployment Rate
- Inflation Rate
- Oil Rents %

---

## Step 4: Build Dashboard Pages

### Page 1: Executive Overview

**Layout:**
```
┌─────────────────────────────────────────────────────────────┐
│  [Title: GCC Economic Dashboard]              [Year Slicer] │
├─────────────┬─────────────┬─────────────┬─────────────────┤
│  Card       │  Card       │  Card       │  Card            │
│  GCC GDP    │  Oman GDP   │  Avg Growth │  Oman Share      │
├─────────────┴─────────────┴─────────────┴─────────────────┤
│                                                             │
│  [Bar Chart: GDP by Country]                               │
│                                                             │
├─────────────────────────────┬───────────────────────────────┤
│  [Line Chart: GDP Trends]   │  [Donut: GDP Distribution]   │
│                             │                               │
└─────────────────────────────┴───────────────────────────────┘
```

**Visuals:**

1. **Title** (Text Box)
   - Text: "GCC Economic Dashboard"
   - Font: Segoe UI Bold, 28pt

2. **Year Slicer**
   - Field: dim_date[year]
   - Style: Dropdown
   - Default: Latest year

3. **Card: GCC Total GDP**
   - Value: [GCC Total GDP]
   - Format: $#,##0.0 B

4. **Card: Oman GDP**
   - Value: [Oman GDP]
   - Format: $#,##0.0 B

5. **Card: Average Growth**
   - Value: [GDP Growth %]
   - Format: 0.0%

6. **Card: Oman Share**
   - Value: [Oman GDP Share %]
   - Format: 0.0%

7. **Bar Chart: GDP by Country**
   - Y-axis: dim_countries[country_name]
   - X-axis: [GDP Billions]
   - Data colors: Highlight Oman in red

8. **Line Chart: GDP Trends**
   - X-axis: dim_date[year]
   - Y-axis: [GDP Billions]
   - Legend: dim_countries[country_name]

9. **Donut Chart: GDP Distribution**
   - Legend: dim_countries[country_name]
   - Values: [GDP Billions]

---

### Page 2: Oman Deep Dive

**Layout:**
```
┌─────────────────────────────────────────────────────────────┐
│  [Title: Oman Economic Profile]               [Year Slicer] │
├─────────────┬─────────────┬─────────────┬─────────────────┤
│  Card       │  Card       │  Card       │  Card            │
│  GDP        │  Growth     │  Per Capita │  GCC Rank        │
├─────────────────────────────┬───────────────────────────────┤
│  [Area Chart: GDP History]  │  [Bar: Growth by Year]        │
├─────────────────────────────┼───────────────────────────────┤
│  [Gauge: Oil Dependency]    │  [Line: Oil Rents Trend]      │
└─────────────────────────────┴───────────────────────────────┘
```

**Key Visuals:**

1. **Area Chart: Oman GDP History**
   - X-axis: dim_date[year]
   - Y-axis: [GDP Billions]
   - Filter: country_name = "Oman"

2. **Bar Chart: Growth by Year**
   - X-axis: dim_date[year]
   - Y-axis: [GDP Growth %]
   - Conditional formatting: Red for negative

3. **Gauge: Oil Dependency**
   - Value: [Oil Rents %]
   - Min: 0, Max: 50
   - Target: 20 (diversification goal)

4. **Line Chart: Oil Rents Trend**
   - Shows oil dependency over time
   - Add average line

---

### Page 3: GCC Comparison

**Layout:**
```
┌─────────────────────────────────────────────────────────────┐
│  [Title: GCC Regional Comparison]      [Country Multi-Select]│
├─────────────────────────────────────────────────────────────┤
│  [Matrix: All Indicators by Country]                        │
├─────────────────────────────┬───────────────────────────────┤
│  [Scatter: GDP vs Growth]   │  [Bar: GDP Per Capita]        │
├─────────────────────────────┼───────────────────────────────┤
│  [Heatmap: Indicator Matrix]│  [Table: Rankings]            │
└─────────────────────────────┴───────────────────────────────┘
```

**Key Visuals:**

1. **Matrix: Key Indicators**
   - Rows: dim_countries[country_name]
   - Columns: Various measures
   - Conditional formatting with data bars

2. **Scatter Plot: GDP vs Growth**
   - X-axis: [GDP Billions]
   - Y-axis: [GDP Growth %]
   - Size: [Population]
   - Legend: country_name

3. **Clustered Bar: GDP Per Capita**
   - Compare all 6 countries
   - Sort descending

---

### Page 4: Trade & Employment

**Layout:**
```
┌─────────────────────────────────────────────────────────────┐
│  [Title: Trade & Employment Analysis]         [Year Slicer] │
├─────────────────────────────┬───────────────────────────────┤
│  [Line: Exports vs Imports] │  [Bar: Trade Balance]         │
├─────────────────────────────┼───────────────────────────────┤
│  [Bar: Unemployment Rates]  │  [Line: Labor Participation]  │
└─────────────────────────────┴───────────────────────────────┘
```

---

## Step 5: Apply Theme & Formatting

### Color Theme
```json
{
  "name": "GCC Economic",
  "dataColors": [
    "#E41A1C",  // Oman (Red)
    "#377EB8",  // Saudi Arabia (Blue)
    "#4DAF4A",  // UAE (Green)
    "#984EA3",  // Qatar (Purple)
    "#FF7F00",  // Kuwait (Orange)
    "#A65628"   // Bahrain (Brown)
  ],
  "background": "#FFFFFF",
  "foreground": "#333333"
}
```

### Save Theme
1. View → Themes → Customize current theme
2. Apply colors above
3. Save as `gcc_theme.json`

---

## Step 6: Add Interactivity

### Bookmarks
1. Create bookmarks for:
   - "Overview" (Page 1, current year)
   - "Oman Focus" (Page 2, Oman filtered)
   - "Comparison" (Page 3, all countries)

### Buttons
1. Add navigation buttons between pages
2. Add reset filters button

### Drillthrough
1. Right-click any country → Drillthrough to Oman page
2. Shows detailed country analysis

---

## Step 7: Final Touches

### Page Navigation
1. Insert → Buttons → Navigator → Page navigator

### Tooltips
1. Create custom tooltip pages
2. Add trend sparklines

### Mobile Layout
1. View → Mobile Layout
2. Arrange key visuals for mobile view

---

## Step 8: Save & Export

### Save Project
```
File → Save As → gcc_economic_dashboard.pbix
```

### Export Screenshots
1. Go to each page
2. File → Export → Export to PDF
3. Or use Print Screen for PNG screenshots

### Publish (Optional)
1. File → Publish → Publish to Power BI Service
2. Share dashboard link

---

## Troubleshooting

### Common Issues

**"Circular dependency detected"**
- Check that measures don't reference each other in a loop

**"Column not found"**
- Verify table relationships are correct
- Check column names match exactly

**"Blank values showing"**
- Add filters to exclude NULL/blank
- Use ISBLANK() in measures

**Slow performance**
- Reduce visuals per page
- Use aggregations instead of row-level data
- Consider DirectQuery for large datasets
