# GCC Economic Dashboard

An interactive Power BI dashboard analyzing economic indicators across Gulf Cooperation Council (GCC) countries with a focus on Oman.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-blue)
![License](https://img.shields.io/badge/License-MIT-green)

## Dashboard Preview

### Executive Overview
![Executive Overview](screenshots/01_executive_overview.png)

### Oman Deep Dive
![Oman Analysis](screenshots/02_oman_deep_dive.png)

### GCC Comparison
![GCC Comparison](screenshots/03_gcc_comparison.png)

### Trade & Employment
![Trade Analysis](screenshots/04_trade_employment.png)

> **Note**: Add your screenshots to the `screenshots/` folder after building the dashboard.

## Features

- **4 Interactive Pages** with cross-filtering
- **30+ DAX Measures** for comprehensive analysis
- **Star Schema** data model for optimal performance
- **Custom Theme** with GCC country colors
- **Mobile-Responsive** layout

## Key Metrics Tracked

| Category | Indicators |
|----------|-----------|
| **GDP** | Total GDP, Per Capita, Growth Rate |
| **Trade** | Exports, Imports, Current Account |
| **Employment** | Unemployment, Labor Force, Participation |
| **Energy** | Oil Rents, Energy Consumption |
| **Demographics** | Population, Growth Rate |
| **Tourism** | Arrivals, Revenue |

## Countries Analyzed

| Country | Code | Highlight Color |
|---------|------|-----------------|
| Oman | OM | Red (#E41A1C) |
| Saudi Arabia | SA | Blue (#377EB8) |
| UAE | AE | Green (#4DAF4A) |
| Qatar | QA | Purple (#984EA3) |
| Kuwait | KW | Orange (#FF7F00) |
| Bahrain | BH | Brown (#A65628) |

## Project Structure

```
gcc-economic-dashboard/
├── README.md
├── gcc_economic_dashboard.pbix    # Power BI file (create this)
├── data/
│   ├── gcc_economic_data.csv      # Fact table (3,168 records)
│   ├── dim_countries.csv          # Country dimension
│   ├── dim_indicators.csv         # Indicator dimension
│   └── dim_date.csv               # Date dimension
├── documentation/
│   ├── data_model.md              # Star schema documentation
│   ├── dax_measures.md            # All DAX formulas
│   └── building_guide.md          # Step-by-step instructions
└── screenshots/                    # Dashboard screenshots
```

## Quick Start

### Prerequisites
- [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/gcc-economic-dashboard.git
   cd gcc-economic-dashboard
   ```

2. **Open Power BI Desktop**

3. **Load Data**
   - Get Data → Text/CSV
   - Load all 4 CSV files from `data/` folder

4. **Create Relationships**
   - Follow instructions in `documentation/data_model.md`

5. **Add DAX Measures**
   - Copy formulas from `documentation/dax_measures.md`

6. **Build Visuals**
   - Follow `documentation/building_guide.md`

7. **Save as** `gcc_economic_dashboard.pbix`

## Data Model

```
┌─────────────────┐
│  dim_countries  │
└────────┬────────┘
         │ 1:M
         │
┌────────┴────────┐     ┌─────────────────┐
│ gcc_economic_   │─────│ dim_indicators  │
│     data        │ M:1 │                 │
└────────┬────────┘     └─────────────────┘
         │
         │ M:1
┌────────┴────────┐
│    dim_date     │
└─────────────────┘
```

## Key DAX Measures

```dax
// GDP in Billions
GDP Billions =
DIVIDE(
    CALCULATE(SUM(gcc_economic_data[value]),
    dim_indicators[indicator_code] = "NY.GDP.MKTP.CD"),
    1000000000, 0
)

// Oman's Share of GCC GDP
Oman GDP Share % =
DIVIDE(
    CALCULATE([GDP Billions], dim_countries[country_name] = "Oman"),
    CALCULATE([GDP Billions], ALL(dim_countries)),
    0
) * 100

// Year-over-Year Growth
GDP YoY Change % =
VAR CurrentGDP = [GDP Billions]
VAR PreviousGDP = CALCULATE([GDP Billions], PREVIOUSYEAR(dim_date[year]))
RETURN DIVIDE(CurrentGDP - PreviousGDP, PreviousGDP, 0) * 100
```

See [dax_measures.md](documentation/dax_measures.md) for all 30+ measures.

## Dashboard Pages

### 1. Executive Overview
- GCC total GDP and key metrics
- GDP comparison bar chart
- GDP trends over time
- Distribution pie chart

### 2. Oman Deep Dive
- Oman-specific KPIs
- GDP growth history
- Oil dependency analysis
- Economic performance indicators

### 3. GCC Comparison
- Side-by-side country metrics
- Scatter plot: GDP vs Growth
- Per capita rankings
- Indicator matrix

### 4. Trade & Employment
- Export/import trends
- Trade balance analysis
- Unemployment comparison
- Labor market metrics

## Data Sources

- **World Bank Open Data API** - Economic indicators
- **Data Period**: 2000-2023
- **Records**: 3,168 data points
- **Indicators**: 22 economic metrics

## Skills Demonstrated

- Power BI Desktop development
- DAX formula writing
- Star schema data modeling
- Interactive dashboard design
- Data visualization best practices
- Cross-filtering and drillthrough

## Future Enhancements

- [ ] Add forecasting with Power BI's built-in analytics
- [ ] Include more granular sector data
- [ ] Add comparison with non-GCC countries
- [ ] Create Power BI Service deployment
- [ ] Add R/Python visuals for advanced analytics

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file.

## Author

Created as part of a Data Analytics portfolio focused on GCC economic analysis.

## Acknowledgments

- World Bank for open economic data
- Power BI community for DAX patterns
- GCC statistical agencies

---

**Star this repository** if you find it useful for learning Power BI!
