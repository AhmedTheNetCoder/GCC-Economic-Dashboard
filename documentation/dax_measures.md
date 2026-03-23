# DAX Measures Documentation

## Overview

This document contains all DAX measures used in the GCC Economic Dashboard. Copy these formulas into Power BI Desktop.

---

## Measures Table

Create a new table called `_Measures` to organize all measures:
```dax
_Measures = DATATABLE("Placeholder", STRING, {{""}})
```

---

## GDP Measures

### Current GDP
```dax
GDP Current =
CALCULATE(
    SUM(gcc_economic_data[value]),
    dim_indicators[indicator_code] = "NY.GDP.MKTP.CD"
)
```

### GDP in Billions
```dax
GDP Billions =
DIVIDE([GDP Current], 1000000000, 0)
```

### GDP Growth Rate
```dax
GDP Growth % =
CALCULATE(
    AVERAGE(gcc_economic_data[value]),
    dim_indicators[indicator_code] = "NY.GDP.MKTP.KD.ZG"
)
```

### GDP Per Capita
```dax
GDP Per Capita =
CALCULATE(
    SUM(gcc_economic_data[value]),
    dim_indicators[indicator_code] = "NY.GDP.PCAP.CD"
)
```

### Oman GDP
```dax
Oman GDP =
CALCULATE(
    [GDP Billions],
    dim_countries[country_name] = "Oman"
)
```

### GCC Total GDP
```dax
GCC Total GDP =
CALCULATE(
    [GDP Billions],
    ALL(dim_countries)
)
```

### Oman GDP Share
```dax
Oman GDP Share % =
DIVIDE(
    [Oman GDP],
    [GCC Total GDP],
    0
) * 100
```

---

## Year-over-Year Measures

### GDP Previous Year
```dax
GDP Previous Year =
CALCULATE(
    [GDP Billions],
    PREVIOUSYEAR(dim_date[year])
)
```

### GDP YoY Change
```dax
GDP YoY Change =
[GDP Billions] - [GDP Previous Year]
```

### GDP YoY Change %
```dax
GDP YoY Change % =
DIVIDE(
    [GDP YoY Change],
    [GDP Previous Year],
    0
) * 100
```

---

## Trade Measures

### Exports % of GDP
```dax
Exports % =
CALCULATE(
    AVERAGE(gcc_economic_data[value]),
    dim_indicators[indicator_code] = "NE.EXP.GNFS.ZS"
)
```

### Imports % of GDP
```dax
Imports % =
CALCULATE(
    AVERAGE(gcc_economic_data[value]),
    dim_indicators[indicator_code] = "NE.IMP.GNFS.ZS"
)
```

### Trade Balance %
```dax
Trade Balance % =
[Exports %] - [Imports %]
```

### Current Account Balance
```dax
Current Account =
CALCULATE(
    SUM(gcc_economic_data[value]),
    dim_indicators[indicator_code] = "BN.CAB.XOKA.CD"
) / 1000000000
```

---

## Employment Measures

### Unemployment Rate
```dax
Unemployment Rate =
CALCULATE(
    AVERAGE(gcc_economic_data[value]),
    dim_indicators[indicator_code] = "SL.UEM.TOTL.ZS"
)
```

### Labor Force
```dax
Labor Force =
CALCULATE(
    SUM(gcc_economic_data[value]),
    dim_indicators[indicator_code] = "SL.TLF.TOTL.IN"
) / 1000000
```

### Labor Participation Rate
```dax
Labor Participation % =
CALCULATE(
    AVERAGE(gcc_economic_data[value]),
    dim_indicators[indicator_code] = "SL.TLF.CACT.ZS"
)
```

---

## Inflation & Prices

### Inflation Rate
```dax
Inflation Rate =
CALCULATE(
    AVERAGE(gcc_economic_data[value]),
    dim_indicators[indicator_code] = "FP.CPI.TOTL.ZG"
)
```

### Inflation Status
```dax
Inflation Status =
SWITCH(
    TRUE(),
    [Inflation Rate] < 0, "Deflation",
    [Inflation Rate] <= 2, "Low",
    [Inflation Rate] <= 5, "Moderate",
    [Inflation Rate] <= 10, "High",
    "Very High"
)
```

---

## Energy & Oil

### Oil Rents % of GDP
```dax
Oil Rents % =
CALCULATE(
    AVERAGE(gcc_economic_data[value]),
    dim_indicators[indicator_code] = "NY.GDP.PETR.RT.ZS"
)
```

### Oil Dependency Level
```dax
Oil Dependency =
SWITCH(
    TRUE(),
    [Oil Rents %] < 10, "Low",
    [Oil Rents %] < 25, "Moderate",
    [Oil Rents %] < 40, "High",
    "Very High"
)
```

### Energy Use Per Capita
```dax
Energy Per Capita =
CALCULATE(
    AVERAGE(gcc_economic_data[value]),
    dim_indicators[indicator_code] = "EG.USE.PCAP.KG.OE"
)
```

---

## Demographics

### Population
```dax
Population =
CALCULATE(
    SUM(gcc_economic_data[value]),
    dim_indicators[indicator_code] = "SP.POP.TOTL"
) / 1000000
```

### Population Growth %
```dax
Population Growth % =
CALCULATE(
    AVERAGE(gcc_economic_data[value]),
    dim_indicators[indicator_code] = "SP.POP.GROW"
)
```

---

## Tourism

### Tourist Arrivals
```dax
Tourist Arrivals =
CALCULATE(
    SUM(gcc_economic_data[value]),
    dim_indicators[indicator_code] = "ST.INT.ARVL"
) / 1000000
```

### Tourism Revenue
```dax
Tourism Revenue =
CALCULATE(
    SUM(gcc_economic_data[value]),
    dim_indicators[indicator_code] = "ST.INT.RCPT.CD"
) / 1000000000
```

---

## Ranking Measures

### GDP Rank
```dax
GDP Rank =
RANKX(
    ALL(dim_countries),
    [GDP Billions],
    ,
    DESC,
    DENSE
)
```

### GDP Per Capita Rank
```dax
GDP Per Capita Rank =
RANKX(
    ALL(dim_countries),
    [GDP Per Capita],
    ,
    DESC,
    DENSE
)
```

### Growth Rank
```dax
Growth Rank =
RANKX(
    ALL(dim_countries),
    [GDP Growth %],
    ,
    DESC,
    DENSE
)
```

---

## Time Intelligence

### Latest Year
```dax
Latest Year =
MAX(dim_date[year])
```

### Selected Year
```dax
Selected Year =
SELECTEDVALUE(dim_date[year], [Latest Year])
```

### 5-Year Average GDP Growth
```dax
5Y Avg Growth =
CALCULATE(
    AVERAGE(gcc_economic_data[value]),
    dim_indicators[indicator_code] = "NY.GDP.MKTP.KD.ZG",
    DATESINPERIOD(dim_date[year], MAX(dim_date[year]), -5, YEAR)
)
```

---

## Conditional Formatting

### Growth Color
```dax
Growth Color =
SWITCH(
    TRUE(),
    [GDP Growth %] < 0, "#FF4444",
    [GDP Growth %] < 3, "#FFAA00",
    "#44BB44"
)
```

### Performance Indicator
```dax
Performance Icon =
SWITCH(
    TRUE(),
    [GDP YoY Change %] > 5, "▲▲",
    [GDP YoY Change %] > 0, "▲",
    [GDP YoY Change %] = 0, "►",
    [GDP YoY Change %] > -5, "▼",
    "▼▼"
)
```

---

## Notes

1. All monetary values are converted to billions for readability
2. Population values are in millions
3. Percentage measures use AVERAGE to handle multiple records per filter context
4. Use `SELECTEDVALUE` for slicer-dependent calculations
