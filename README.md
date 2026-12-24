![Power BI course exercises](images/banner.png)

# Power BI course exercises

Twelve small reports I built while taking a Power BI course. Each one practises a specific skill: loading and cleaning data in Power Query, linking tables, writing DAX measures, or choosing and formatting visuals. The data comes from training datasets and one public web page.

**Start with:** [Financial statistics](#financial-statistics-with-dax) for DAX, [World events](#world-events) for data modelling, [COVID-19 cases](#covid-19-cases) for Power Query.

## Reports

| Report | What it practises | Data |
|---|---|---|
| [Financial statistics](#financial-statistics-with-dax) | DAX measures, KPI cards | 700 rows, Excel |
| [World events](#world-events) | Snowflake model of 4 tables | 459 events, Excel |
| [Movies analysis](#movies-analysis) | Conditional formatting, visual filters | 1,200 films, Excel |
| [COVID-19 cases](#covid-19-cases) | Web source, cleaning in Power Query | 231 countries and territories, web |
| [Financial overview](#financial-overview) | Map, stacked columns, monthly trend | 700 rows, Excel |
| [Financial date hierarchy](#financial-date-hierarchy) | Drill-down from year to day | 700 rows, Excel |
| [Movie income](#movie-income) | Decomposition tree | 144 rows, comma-separated text |
| [Sleep trend](#sleep-trend-and-forecast) | Trend line, reference lines, forecast | 52 weeks, CSV |
| [Running distance](#running-distance) | Constant line as a target | 12 months, comma-separated text |
| [Conditional formatting](#conditional-formatting) | Four ways to format a table | 32,471 purchases, Excel |
| [Animal sales](#animal-sales-model) | Relationships between 5 tables | 32,471 purchases, Excel |
| [Student data model](#student-data-model) | One-to-one and many-to-one links | 3 small tables, typed in |

> The images below were redrawn from the data and visual settings inside each `.pbix` file, with the layout tidied. They are not Power BI screenshots, so the reports look slightly different when opened.

### Financial statistics with DAX

Six measures describe the sales distribution, and each chart on the page uses one of them. The mean (170K) is almost five times the median (35.5K), so a few large deals pull the average up.

![Financial statistics report](images/financial-statistics-dax.png)

<details>
<summary><b>DAX measures</b></summary>

```dax
Mean Sales = AVERAGE(Financials[Sales])

Median Sales = MEDIAN(Financials[Sales])

Mode Sales =
VAR T =
    SUMMARIZE(
        Financials,
        Financials[Sales],
        "CountSales", COUNT(Financials[Sales])
    )
RETURN
    MAXX(
        TOPN(1, T, [CountSales], DESC),
        Financials[Sales]
    )

Range Sales = MAX(Financials[Sales]) - MIN(Financials[Sales])

StdDev Sales = STDEV.P(Financials[Sales])

Variance Sales = VAR.P(Financials[Sales])
```

</details>

File: [`financial-statistics-dax.pbix`](reports/financial-statistics-dax.pbix)

### World events

Historical events by category, country and continent. The `Event` table links to `Category` and `Country`, and `Country` links on to `Continent`.

![World events report](images/world-events.png)

```mermaid
erDiagram
    Category ||--o{ Event : "CategoryID"
    Country ||--o{ Event : "CountryID"
    Continent ||--o{ Country : "ContinentID"
```

File: [`world-events.pbix`](reports/world-events.pbix)

### Movies analysis

Oscar wins by certificate and genre, film length, and the number of films by language. Bars are shaded by average wins per film, the tables use icons and data bars, and English is filtered out of the language chart so the smaller groups are visible.

![Movies report](images/movies-analysis.png)

File: [`movies-analysis.pbix`](reports/movies-analysis.pbix)

### COVID-19 cases

Case totals loaded from the [Worldometer](https://www.worldometers.info/coronavirus/) table. Power Query extracts the HTML table, removes the continent and world totals, and converts the number formats.

![COVID-19 report](images/covid-19-cases.png)

**Known issues**
- Missing values in `TotalRecovered` were replaced with 1, so 47 rows, including India and Japan, show almost no recoveries.
- `Tot Cases/1M pop` was read with the wrong decimal separator, so its values are 1,000 times too small. The donut also adds up per-country rates, which does not give a continent's rate.

File: [`covid-19-cases.pbix`](reports/covid-19-cases.pbix)

### Financial overview

Profit by month and country, and sales by product and segment, on Microsoft's Financial Sample dataset.

![Financial overview report](images/financial-overview.png)

File: [`financial-overview.pbix`](reports/financial-overview.pbix)

### Financial date hierarchy

The same dataset with a date hierarchy: the profit chart drills down from year to quarter, month and day.

![Financial date hierarchy report](images/financial-date-hierarchy.png)

File: [`financial-date-hierarchy.pbix`](reports/financial-date-hierarchy.pbix)

### Movie income

A decomposition tree that breaks average box office down by certificate, genre and director.

![Movie income decomposition tree](images/movie-income-decomposition-tree.png)

File: [`movie-income-decomposition-tree.pbix`](reports/movie-income-decomposition-tree.pbix)

### Sleep trend and forecast

Weekly sleep readings for 2021 with minimum and maximum lines, a trend line and a 10-step forecast at 95% confidence. Power BI calculates the forecast when the report is open, so the image leaves it out.

![Sleep trend report](images/sleep-trend-forecast.png)

File: [`sleep-trend-forecast.pbix`](reports/sleep-trend-forecast.pbix)

### Running distance

Distance run each month against a 45 km line. Months are sorted by distance, not by date.

![Running distance report](images/running-distance.png)

File: [`running-distance.pbix`](reports/running-distance.pbix)

### Conditional formatting

The same table formatted four ways: a colour scale, colours taken from a field, data bars and icons.

![Conditional formatting report](images/conditional-formatting.png)

File: [`conditional-formatting.pbix`](reports/conditional-formatting.pbix)

### Animal sales model

Purchases linked to products, animal families and habitats, compared with a table of totals typed in by hand. A second page lists product IDs by habitat.

![Animal sales report](images/animal-sales-model.png)

File: [`animal-sales-model.pbix`](reports/animal-sales-model.pbix)

### Student data model

A modelling exercise with no visuals: active and inactive one-to-one links, and a many-to-one link.

![Student data model](images/student-data-model.png)

File: [`student-data-model.pbix`](reports/student-data-model.pbix)

## How to open

1. Install [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (free, Windows only).
2. Download a file from [`reports/`](reports) and open it.

The data is stored inside each file, so everything works without the sources. **Refresh** will fail in reports built from local files, because the original Excel and CSV files are not in this repository.

## Author

**Almat Kobeibek**, Big Data Analysis student at Astana IT University · [GitHub](https://github.com/lokerbek)

The reports are my own work. The README, file structure and preview images were made with [Claude](https://claude.ai).
