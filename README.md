# House Price Analysis Dashboard

![House Price Analysis Dashboard](House_Price_Dashboard.png)

**Summary:** An Excel dashboard analyzing 1,875 homes to show which property features are most closely associated with sale price.

## Data
Housing dataset provided for a graduate course assignment at Anderson University. It contains 1,875 homes with 10 property variables (overall quality, overall condition, year built, basement size, living area, full baths, half baths, bedrooms, total rooms, and garage area) plus sale price. The dataset has no missing values. The raw dataset is not included in this repository.

## Key Metrics (all 1,875 homes)
- Average Sale Price: $190,595
- Median Sale Price: $167,000
- Number of Homes: 1,875
- Average Living Area: 1,529 sq ft
- Average Year Built: 1972

## Analysis
The dashboard examines:
- Average sale price by overall quality
- Living area compared with sale price
- Average sale price by number of bedrooms (1 to 5 bedrooms)
- Year built compared with sale price

Correlations between sale price and each of these four features were calculated in the workbook's Analysis sheet.

## Key Findings
- **Overall quality has the strongest relationship with price.** Average sale price rises from about $81,500 at quality 1 to $453,284 at quality 10, and the correlation with sale price is 0.82 (R² ≈ 0.67).
- **Living area is the second strongest.** Correlation with sale price is 0.74 (R² ≈ 0.55). The relationship is weaker for the very largest homes: three of the five homes above 4,000 sq ft sold for only about $160,000–$185,000 despite a top quality rating.
- **Year built matters, but less.** Correlation is 0.57 (R² ≈ 0.32). Homes built in the 2000s averaged about $261,000, compared with roughly $130,000–$143,000 for homes built between the 1920s and 1940s. Prices stay fairly flat until about 1950 and rise from there.
- **Bedroom count is a weak predictor.** Correlation is 0.20 (R² ≈ 0.04). Average price does not rise steadily with bedrooms: 2-bedroom homes averaged $163,642, 3-bedroom $186,269, and 4-bedroom $242,581.
- **A few high-priced homes pull the average up.** The average sale price ($190,595) is about $23,600 above the median ($167,000), and prices range from $50,000 to $755,000.

## Business Value
Buyers, sellers, and agents could use these patterns to see that quality and living area line up with price much more consistently than bedroom count does. This suggests that comparing homes by quality and size is more informative than comparing them by number of bedrooms.

## Limitations
- These are associations from descriptive analysis, not proof that one factor causes higher prices.
- Quality, living area, and year built likely overlap with each other, so their effects can't be separated without a regression model.
- Some groups are very small: only 1, 2, and 17 homes have quality ratings of 1, 2, and 3, so those averages are less reliable. The bedroom chart excludes the 2 homes with 0 bedrooms for the same reason.
- Bedroom averages for 1-bedroom and 5-bedroom homes are based on small groups (34 and 28 homes), so they should be interpreted cautiously.
- A handful of unusually large homes sold well below the overall pattern and may affect the living-area scatterplot.

## Tools and Skills
Microsoft Excel (PivotTables, PivotCharts, scatterplots, formulas, CORREL), KPI reporting, data visualization, business insight interpretation.

## Repository Files
- `House_Price_Analysis_Dashboard.xlsx`: source analysis, KPIs, PivotTables, and dashboard
- `House_Price_Dashboard.png`: preview image of the completed dashboard
- `README.md`: project documentation
