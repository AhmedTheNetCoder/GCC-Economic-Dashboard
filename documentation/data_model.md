# Data Model Documentation

## Overview

This Power BI dashboard uses a **star schema** data model with one fact table and three dimension tables.

## Schema Diagram

```
                    ┌─────────────────┐
                    │  dim_countries  │
                    │─────────────────│
                    │ country_code PK │
                    │ country_name    │
                    │ capital         │
                    │ currency        │
                    │ population_2023 │
                    │ region          │
                    └────────┬────────┘
                             │
                             │ 1:M
                             │
┌─────────────────┐          │          ┌─────────────────┐
│   dim_date      │          │          │ dim_indicators  │
│─────────────────│          │          │─────────────────│
│ year PK         │          │          │ indicator_code  │
│ decade          │          │          │ indicator_name  │
│ period          │          │          │ category        │
│ is_pandemic     │          │          │ unit            │
│ is_oil_crisis   │          │          │ description     │
└────────┬────────┘          │          └────────┬────────┘
         │                   │                   │
         │ 1:M               │                   │ 1:M
         │                   │                   │
         │          ┌────────┴────────┐          │
         └──────────┤  fact_economic  ├──────────┘
                    │─────────────────│
                    │ country_code FK │
                    │ indicator_code  │
                    │ year FK         │
                    │ value           │
                    └─────────────────┘
```

## Tables

### Fact Table: gcc_economic_data.csv

| Column | Type | Description |
|--------|------|-------------|
| country_code | Text | Foreign key to dim_countries |
| country_name | Text | Country name (denormalized) |
| indicator_code | Text | Foreign key to dim_indicators |
| indicator_name | Text | Indicator name (denormalized) |
| year | Integer | Foreign key to dim_date |
| value | Decimal | Measured value |

**Records**: ~3,168 rows

### Dimension: dim_countries.csv

| Column | Type | Description |
|--------|------|-------------|
| country_code | Text | Primary key (ISO 2-letter) |
| country_name | Text | Full country name |
| capital | Text | Capital city |
| currency | Text | Currency code |
| population_2023 | Decimal | Population in millions |
| region | Text | Region (GCC) |
| subregion | Text | Subregion |

**Records**: 6 rows (one per GCC country)

### Dimension: dim_indicators.csv

| Column | Type | Description |
|--------|------|-------------|
| indicator_code | Text | Primary key (World Bank code) |
| indicator_name | Text | Full indicator name |
| category | Text | Category grouping |
| unit | Text | Unit of measurement |
| description | Text | Detailed description |

**Records**: 22 rows (one per indicator)

**Categories**:
- Economic Output (GDP metrics)
- Trade (imports/exports)
- Employment (labor metrics)
- Prices (inflation)
- Demographics (population)
- Energy (oil, energy use)
- Fiscal (government finance)
- Investment (FDI)
- Tourism

### Dimension: dim_date.csv

| Column | Type | Description |
|--------|------|-------------|
| year | Integer | Primary key |
| decade | Text | Decade grouping |
| period | Text | Economic period |
| is_pandemic | Text | COVID-19 indicator |
| is_oil_crisis | Text | Oil crisis indicator |
| description | Text | Period description |

**Records**: 24 rows (2000-2023)

## Relationships

Configure these relationships in Power BI:

| From Table | From Column | To Table | To Column | Cardinality |
|------------|-------------|----------|-----------|-------------|
| gcc_economic_data | country_code | dim_countries | country_code | Many-to-One |
| gcc_economic_data | indicator_code | dim_indicators | indicator_code | Many-to-One |
| gcc_economic_data | year | dim_date | year | Many-to-One |

## Power Query Transformations

### gcc_economic_data
```powerquery
// No transformations needed - data is clean
```

### dim_countries
```powerquery
// Change population_2023 to decimal type
= Table.TransformColumnTypes(Source, {{"population_2023", type number}})
```

### dim_date
```powerquery
// Change year to integer type
= Table.TransformColumnTypes(Source, {{"year", Int64.Type}})
```
