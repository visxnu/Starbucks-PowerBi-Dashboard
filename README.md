# Starbucks Beverage Nutrition Dashboard (Power BI)

An interactive Power BI dashboard that compares the nutrition of **242 Starbucks drink variations** across 9 beverage categories, so customers and menu planners can see which drinks are high in calories, sugar or caffeine.

**Tools:** Power BI Desktop · Power Query · DAX

<!--
  Add a screenshot here: in Power BI Desktop, File → Export → Export to PDF (or take a screenshot),
  save it as images/dashboard.png, then remove this comment and the two lines around it.
  ![Dashboard](images/dashboard.png)
-->

---

## Business questions
1. Which beverage categories are the most calorie- and sugar-heavy?
2. Which drinks carry the most caffeine?
3. How do size and milk choice (preparation) change a drink's nutrition?

## Dashboard contents
| Element | What it shows |
|---|---|
| **KPI cards** | Total beverages, average calories, average sugar and average caffeine (DAX measures) |
| **Line chart** | Total calories by beverage category |
| **Donut chart** | Share of drinks in each beverage category |
| **Column chart** | Caffeine by beverage category |
| **Bar chart** | Calories by individual beverage |
| **Slicers** | Filter by preparation (size / milk type) and protein content |

## Key insights (from the data)
- **The average drink has 194 calories, 33 g of sugar and 90 mg of caffeine.**
- **Smoothies (282 cal) and Frappuccino Blended Coffee (277 cal) are the most calorie-dense categories.** Frappuccinos also have the most sugar, at 57 g on average.
- **The highest-calorie drink is the White Chocolate Mocha made with 2% milk**, at 510 calories and 74 g of sugar.
- **Plain brewed coffee has the most caffeine (up to 410 mg for a Venti) with almost no calories.** Caffeine and calories don't go together.
- **Frappuccino Blended Crème drinks have no caffeine,** which is useful for customers avoiding it.

## Data
| File | Rows | Description |
|---|---|---|
| `Resourses/starbucks.csv` | 242 | Nutrition facts per drink and preparation: calories, fats, sodium, carbs, sugars, protein, vitamins and caffeine |
| `Resourses/directory.csv` | 25,600 | Starbucks store locations in 73 countries (loaded in the model for future location analysis) |

**Data notes:**
- Several column names in the raw CSV have leading or trailing spaces.
- 23 caffeine values are recorded as "Varies" or left blank. The caffeine averages above leave them out.

## How to open
1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Download `Starbucks.pbix` and open it.
3. If Power BI asks for the data source, point it to the CSV files in `Resourses/`.

## Possible next steps
- Add a map page using `directory.csv` to show store density by country and city.
- Add a "healthier swap" table that suggests a lower-sugar drink in the same category.
