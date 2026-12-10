# ms-dhoni-cricket-dashboard
Power BI dashboard on M.S. Dhoni's international batting statistics (Test, ODI, T20I)
# MS Dhoni Cricket Career Dashboard (Power BI)

An interactive Power BI dashboard analyzing M.S. Dhoni's international batting statistics across Test, ODI and T20I (2004-2019).

## Dashboard
![Dashboard](dashboard.png)

## Data
- Year-by-year batting statistics for Test, ODI and T20I (40 rows)
- Columns: Year, Format, Innings, Runs, Balls, Outs, Average, Strike Rate, Highest Score, 50s, 100s, 4s, 6s, Dot %
- Source: [add your source here]
- Note: international matches only, no IPL data

## What the dashboard shows
- KPI cards: innings, runs, hundreds, fifties
- Runs by year, with a line for each format
- Runs by format (donut chart)
- Strike rate by format
- Hundreds and fifties by format
- Slicers for format and year

## DAX measures
Strike Rate = DIVIDE(SUM(Sheet1[Runs]), SUM(Sheet1[Balls])) * 100

## Key insights
- 17,266 runs in 525 innings, with 16 hundreds and 108 fifties
- ODI made up about 62% of his runs
- Strike rate rises with the format: Test 61.9, ODI 87.5, T20I 126.1
- The best ODI year was 2009, with 1,198 runs

## Tools
Power BI, DAX, Google Sheets

## Files
- `MS Dhoni Dashboard.pbix`: the Power BI report
- `dashboard.png`: dashboard screenshot
