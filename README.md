# Superstore Sales, Profit & Returns Analysis | Microsoft Power BI

![Power BI](https://img.shields.io/badge/Microsoft-Power%20BI-F2C811)
![DAX](https://img.shields.io/badge/DAX-Calculations-blue)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Preparation-green)
![Financial Analysis](https://img.shields.io/badge/Analytics-Financial%20Analysis-orange)
![Data Modelling](https://img.shields.io/badge/Data-Modelling-purple)
![Business Intelligence](https://img.shields.io/badge/Business-Intelligence-blue)

## Project Overview

This project presents an interactive retail sales, profitability and order returns analysis developed using Microsoft Power BI and the Sample Superstore dataset.

The project combines relational data modelling, DAX calculations, time intelligence, financial performance analysis and geographical visualisations to deliver a consolidated view of retail business performance.

The dashboard enables business stakeholders to monitor revenue, evaluate profitability, compare current and previous-year sales, investigate geographical performance and assess customer segment contributions.

The objective is to transform detailed transactional data into meaningful management information that supports commercial planning, financial decision-making and operational improvements.

## Dashboard Preview

![Superstore Sales Profit and Returns Dashboard](Dashboard_Preview.PNG)

## Executive Summary

The dashboard evaluates five core areas of retail business performance.

| Analytical Area | Business Purpose |
|---|---|
| Sales Performance | Monitor overall revenue generation |
| Profitability | Evaluate financial performance across products and markets |
| Order Returns | Monitor the proportion of returned customer orders |
| Historical Sales Trends | Compare current and previous-year revenue |
| Customer Segmentation | Evaluate sales contributions across customer groups |

Combining sales, profit and returns provides a more comprehensive assessment of commercial performance than relying exclusively on revenue.

High revenue does not necessarily translate into strong profitability. Similarly, returned orders may indicate operational or customer experience issues requiring further investigation.

The interactive Power BI report provides a centralised environment for exploring these relationships.

## Business Problem

Retail organisations generate substantial volumes of transactional data across products, customer segments and geographical markets.

Without consolidated analytical reporting, management may struggle to:

- Identify changes in sales performance over time.
- Determine which products generate stronger or weaker profits.
- Evaluate geographical differences in financial performance.
- Identify customer segments contributing most significantly to revenue.
- Monitor returned orders.
- Recognise potential commercial and operational risks.
- Develop effective product and market strategies.

This project addresses these challenges through a Power BI reporting solution integrating sales, profitability and returns analysis.

## Project Objectives

- Analyse overall retail sales performance.
- Evaluate total profitability.
- Calculate and monitor returned order percentages.
- Compare current sales with previous-year sales.
- Identify monthly and annual sales patterns.
- Analyse profit across product categories and subcategories.
- Investigate geographical profitability across US states.
- Evaluate revenue contributions by customer segment.
- Develop a structured relational data model.
- Create reusable DAX measures.
- Apply time intelligence techniques.
- Present financial performance through interactive visualisations.
- Develop commercially relevant business recommendations.

## Tools and Technologies

| Tool / Technique | Application |
|---|---|
| Microsoft Power BI Desktop | Interactive business intelligence reporting |
| Microsoft Excel | Source dataset storage |
| Power Query | Data connectivity and preparation |
| DAX | Financial and operational KPI calculations |
| Relational Data Modelling | Organisation of analytical tables |
| Date Dimension | Historical and time-based analysis |
| Time Intelligence | Previous-year performance comparisons |
| Measure Table | Centralised DAX measure organisation |
| Shape Maps | Geographical profitability analysis |
| Line Charts | Historical sales trend analysis |
| Column Charts | Product profitability comparisons |
| Donut Charts | Customer segment revenue distribution |
| KPI Cards | Headline financial performance reporting |
| GitHub | Project documentation and version control |

## Dataset Overview

The project uses the Sample Superstore dataset supplied in Microsoft Excel format.

The dataset contains retail order information and associated commercial attributes, including sales, profit, product classifications, customer segments, geographical locations and order returns.

### Key Analytical Fields

| Field | Analytical Purpose |
|---|---|
| Order ID | Identifying customer orders |
| Order Date | Time-based sales analysis |
| Sales | Revenue measurement |
| Profit | Profitability measurement |
| Category | High-level product classification |
| Sub-Category | Detailed product profitability analysis |
| Segment | Customer segment classification |
| State/Province | Geographical performance analysis |
| Returned | Identification of returned orders |

These fields enable retail performance to be evaluated across multiple commercial, financial and operational dimensions.

## Data Model

![Superstore Power BI Data Model](Data_Model.PNG)

The Power BI report references four primary analytical tables.

| Table | Function |
|---|---|
| Orders_Fact | Central retail transaction table |
| Return_Dim | Supporting returned order information |
| Date_Dim | Date-based analytical dimension |
| _Measures | Centralised DAX measure storage |

### Orders Fact Table

The Orders_Fact table contains the principal retail transaction records and supports sales, profitability, geographical and customer segment analysis.

### Returns Dimension

The Return_Dim table provides supporting information for identifying returned orders.

A single customer order may contain multiple transaction lines. Consequently, returns analysis should distinguish individual orders from order-line records.

Distinct order counting is important when calculating order return percentages.

### Date Dimension

The Date_Dim table provides a dedicated structure for historical sales analysis.

A date dimension supports:

- Monthly sales comparisons.
- Annual performance analysis.
- Previous-year sales comparisons.
- Consistent chronological reporting.
- Time intelligence calculations.
- Potential future year-to-date analysis.

### Measures Table

The _Measures table provides centralised organisation of DAX calculations.

Separating analytical measures from transactional columns improves model readability and supports more maintainable business intelligence reporting.

## Analytical Workflow

```mermaid
flowchart TD
    A[Superstore Excel Dataset] --> B[Power Query]
    B --> C[Relational Data Model]
    C --> D[Orders Fact Table]
    C --> E[Returns Dimension]
    C --> F[Date Dimension]
    D --> G[DAX Measures]
    E --> G
    F --> G
    G --> H[Interactive Power BI Dashboard]
    H --> I[Sales and Profitability Analysis]
    H --> J[Returns and Customer Analysis]
    I --> K[Business Recommendations]
    J --> K
```

## Analytical Methodology

### 1. Data Connectivity and Preparation

Microsoft Power BI connects to the Excel-based Superstore dataset.

Power Query provides the data preparation and transformation layer, supporting the organisation of source information into analytical tables.

Important data quality considerations include:

- Consistent financial data types.
- Valid order identifiers.
- Appropriate date formats.
- Consistent product category classifications.
- Accurate geographical labels.
- Reliable identification of returned orders.
- Prevention of unintended duplication during table relationships.

These considerations are important for maintaining reliable financial and operational reporting.

### 2. Relational Data Modelling

The report organises transactional records, return information and date-based analysis into separate analytical tables.

This approach provides a structured alternative to relying exclusively on one flattened dataset.

The model supports the calculation of financial measures and analysis across time, product categories, geographical locations and customer segments.

The accompanying model screenshot provides a visual representation of the implemented table structure and relationships.

### 3. KPI Development

The report contains three headline performance measures.

| KPI | Business Purpose |
|---|---|
| Total Sales | Measures recorded retail revenue |
| Total Profit | Measures recorded retail profit |
| % Returned Orders | Measures the proportion of returned orders |

These KPIs provide management with an immediate overview of commercial performance and order return activity.

### 4. Time Intelligence

The sales trend visual compares Total Sales with PY Sales using year and month information from the date dimension.

Previous-year analysis allows stakeholders to evaluate current revenue against an equivalent historical period.

This approach provides more meaningful context than reviewing current-period sales in isolation.

### 5. Product Profitability Analysis

A column chart evaluates Total Profit across product categories and subcategories.

The product hierarchy supports investigation of profitability at different levels of detail.

This enables management to distinguish between broad category performance and individual product-group performance.

### 6. Geographical Analysis

A US state shape map displays Total Profit by State/Province.

Geographical visualisation enables stakeholders to investigate regional differences in profitability and identify locations that may require further commercial investigation.

### 7. Customer Segment Analysis

A donut chart displays Total Sales by customer segment.

This provides a comparative view of revenue distribution across customer groups and supports investigation of customer segment concentration.

## DAX Measures and Calculation Logic

The Power BI report contains the following referenced DAX measures:

- Total Sales
- Total Profit
- % Returned Orders
- PY Sales

The following DAX examples illustrate equivalent calculation approaches.

They are explanatory examples rather than independently extracted copies of the report's original DAX expressions.

### Total Sales

```dax
Total Sales =
SUM(Orders_Fact[Sales])
```

This measure aggregates recorded sales values within the applicable report filter context.

### Total Profit

```dax
Total Profit =
SUM(Orders_Fact[Profit])
```

This measure aggregates recorded profit values.

Profitability provides additional financial context beyond revenue generation.

### Total Orders

A supporting measure can count unique orders rather than individual transaction lines.

```dax
Total Orders =
DISTINCTCOUNT(Orders_Fact[Order ID])
```

Distinct counting prevents orders containing multiple products from being counted repeatedly.

### Previous-Year Sales

```dax
PY Sales =
CALCULATE(
    [Total Sales],
    SAMEPERIODLASTYEAR(Date_Dim[Date])
)
```

This example demonstrates how the date dimension can support equivalent previous-year revenue comparisons.

Correct results depend on a suitable date table and valid relationships with the transaction table.

### Returned Order Percentage

The conceptual calculation is:

Returned Order Percentage =
Distinct Returned Orders / Distinct Total Orders × 100

This metric should count individual returned orders rather than returned transaction lines.

The precise DAX implementation depends on the structure and filter behaviour of the returns table.

### Potential Additional Measure — Profit Margin

```dax
Profit Margin =
DIVIDE(
    [Total Profit],
    [Total Sales],
    0
)
```

Profit margin would provide a useful additional metric for comparing profitability across products, customer segments and geographical markets.

This is a proposed enhancement and is not claimed as an existing dashboard KPI.

## Dashboard Components

| Visual | Analytical Purpose |
|---|---|
| Multi-KPI Card | Total sales, total profit and returned order percentage |
| Sales Trend Line Chart | Current and previous-year sales comparison |
| Product Profitability Column Chart | Profit by category and subcategory |
| US State Shape Map | Geographical profit analysis |
| Customer Segment Donut Chart | Revenue contribution by customer segment |

The dashboard consolidates financial and operational reporting into a single report page, allowing users to investigate related business performance indicators.

## Analytical Insights and Business Interpretation

### 1. Sales and Profitability Should Be Evaluated Together

Sales measure the amount of revenue generated, while profit provides additional context regarding financial performance.

Products generating substantial revenue may not necessarily generate proportionately high profits.

**Business implication:** Management should evaluate sales alongside profit and profit margin before prioritising products or expanding commercial activity.

### 2. Previous-Year Comparisons Provide Historical Context

The dashboard compares current revenue with previous-year sales across monthly reporting periods.

This enables stakeholders to investigate:

- Changes in revenue performance.
- Potential seasonal purchasing patterns.
- Periods of improving or weakening sales.
- Differences between comparable reporting periods.

**Business implication:** Financial planning should consider equivalent historical periods rather than relying exclusively on isolated revenue figures.

### 3. Product Profitability Requires Detailed Investigation

The category and subcategory visual supports investigation of financial performance across different product groups.

Aggregated category performance can conceal individual subcategories generating comparatively weak profits or losses.

**Business implication:** Product-level profitability reviews should investigate pricing, discounting, purchasing costs and product mix before making commercial decisions.

### 4. Geographical Profitability Supports Market Evaluation

The state-level profit map provides an accessible way to investigate financial performance across US geographical markets.

Regional profitability differences may reflect variations in product mix, discounting, fulfilment costs or local demand.

The dashboard does not independently establish which factors cause these differences.

**Business implication:** Management could investigate less profitable markets before committing additional resources or making geographical expansion decisions.

### 5. Customer Segment Revenue Supports Commercial Planning

The customer segment visual enables stakeholders to evaluate revenue distribution across customer groups.

Understanding customer segment contributions can support more targeted commercial and marketing analysis.

However, revenue concentration does not necessarily establish customer segment profitability.

**Business implication:** Segment-level revenue analysis should be supplemented with profitability and return-rate analysis when evaluating customer strategies.

### 6. Order Returns Provide an Operational Performance Indicator

The returned order percentage provides visibility into a potentially important operational and customer experience metric.

Returned orders may arise from product quality concerns, fulfilment issues, customer preferences or other factors.

The underlying reasons require additional investigation.

**Business implication:** Returns should be monitored alongside sales and profitability to identify potential commercial and operational risks.

### Results Validation

The analytical areas described above are supported by the report's visual definitions and referenced measures.

Exact financial KPI values, product rankings and geographical findings should be obtained directly from the interactive report.

No unsupported numerical findings or causal conclusions are presented in this documentation.

## Business Recommendations

| Analytical Area | Recommended Action | Potential Business Benefit |
|---|---|---|
| Overall profitability | Monitor revenue, profit and profit margin together | More comprehensive financial reporting |
| Previous-year sales | Investigate significant changes between comparable periods | Improved financial planning |
| Product categories | Review category-level commercial performance regularly | Better product portfolio management |
| Product subcategories | Investigate low-profit or loss-making product groups | More informed pricing and product decisions |
| Geographical performance | Conduct targeted reviews of weaker geographical markets | Improved regional commercial planning |
| Customer segments | Combine segment sales with profitability analysis | More effective customer targeting |
| Returned orders | Investigate return patterns by product and customer segment | Potential reduction in avoidable returns |
| Financial reporting | Establish consistent reporting definitions and review periods | Improved management information |
| Data modelling | Validate relationships and distinct order calculations | More reliable analytical results |

These recommendations represent potential actions supported by the project's analytical framework.

They are not presented as implemented initiatives or confirmed financial improvements.

## Practical Business Applications

### Financial Analysis

- Monitoring sales and profitability.
- Evaluating product-level financial performance.
- Investigating historical financial trends.
- Supporting profit margin analysis.

### Commercial Analysis

- Evaluating product category performance.
- Investigating customer segment contributions.
- Supporting product portfolio reviews.
- Informing market performance discussions.

### Performance Analysis

- Monitoring key business performance indicators.
- Comparing performance across reporting periods.
- Identifying potential financial and operational exceptions.

### Management Information Reporting

- Developing reusable business performance measures.
- Presenting financial information through interactive dashboards.
- Supporting management decision-making.
- Providing consolidated commercial reporting.

### Customer and Operations Analysis

- Monitoring order return activity.
- Investigating customer segment performance.
- Supporting further returns analysis.
- Identifying potential customer experience improvements.

## Analytical Limitations

- The project uses a sample retail dataset rather than live operational data.
- Historical performance should not be interpreted as current commercial conditions.
- Sales revenue does not independently establish profitability.
- Returned orders do not necessarily identify the underlying reason for return.
- Order-level returns must be distinguished from individual transaction lines.
- Profit margin is proposed as an enhancement rather than an existing headline KPI.
- Geographical profitability differences may reflect differences in sales volumes and product mix.
- Customer segment revenue does not independently establish customer profitability.
- Previous-year comparisons depend on appropriate date table configuration.
- Exact saved DAX expressions have not been independently extracted for validation.
- Numerical dashboard results have not been independently reconciled against the original workbook.
- Observed patterns do not establish causal relationships.
- Recommendations require further operational and financial investigation before implementation.

## Opportunities for Further Development

Potential enhancements include:

- Profit margin analysis.
- Year-over-year revenue growth calculations.
- Year-to-date sales and profit reporting.
- Month-to-date and quarter-to-date analysis.
- Rolling 12-month performance reporting.
- Sales target versus actual analysis.
- Budget variance reporting.
- Product-level discount analysis.
- Return rates by category and subcategory.
- Return rates by customer segment.
- State-level profitability comparisons adjusted for revenue.
- Customer lifetime value analysis where appropriate data is available.
- Customer purchasing frequency analysis.
- Drill-through product performance pages.
- Dynamic financial KPI selection.
- Automated data refresh.
- Financial forecasting.
- Exception-based management reporting.

## Repository Structure

| File | Description |
|---|---|
| [Superstore_Sales_Analysis.pbix](Superstore_Sales_Analysis.pbix) | Completed interactive Power BI report |
| [Superstore_Dataset.xls](Superstore_Dataset.xls) | Original Excel-based Superstore dataset |
| [Dashboard_Preview.PNG](Dashboard_Preview.PNG) | Visual preview of the completed dashboard |
| [Data_Model.PNG](Data_Model.PNG) | Power BI data model preview |
| README.md | Project documentation and analytical methodology |

## How to Explore the Dashboard

### Prerequisites

- Microsoft Power BI Desktop
- Repository files
- Microsoft Excel or compatible spreadsheet software if reviewing the original dataset

### Instructions

1. Download Superstore_Sales_Analysis.pbix.
2. Open the file using Microsoft Power BI Desktop.
3. Review the headline sales, profit and returned order KPIs.
4. Explore the current and previous-year sales trend visual.
5. Investigate profitability across categories and subcategories.
6. Review the geographical profit distribution.
7. Explore sales contributions across customer segments.
8. Open Model View to inspect the table structure.
9. Review the DAX measures stored within the _Measures table.

The dashboard screenshot also provides a static preview for users without Power BI Desktop.

## How to Refresh the Source Data

The report uses an Excel-based source dataset.

To refresh the report on another computer:

1. Download Superstore_Dataset.xls.
2. Save the dataset to an accessible local folder.
3. Open Superstore_Sales_Analysis.pbix.
4. Navigate to Home > Transform Data > Data Source Settings.
5. Identify the existing Excel source connection.
6. Select Change Source.
7. Locate the downloaded Superstore_Dataset.xls file.
8. Apply the updated source connection.
9. Refresh the report.
10. Validate the headline financial KPIs and analytical visualisations.

The source file has been renamed for repository organisation, so updating the original connection may be necessary.

The source refresh process on a separate computer has not been independently tested.

## Skills Demonstrated

### Technical Skills

- Microsoft Power BI Desktop
- Microsoft Excel data connectivity
- Power Query
- DAX calculations
- Relational data modelling
- Fact and dimension tables
- Date dimension implementation
- Time intelligence
- Previous-year sales analysis
- Centralised measure organisation
- Financial KPI development
- Data visualisation
- Geographical shape maps
- Product hierarchy analysis
- Interactive business intelligence reporting

### Financial and Commercial Skills

- Retail sales analysis
- Financial performance analysis
- Profitability analysis
- Product performance analysis
- Order returns analysis
- Customer segment analysis
- Geographical performance analysis
- Historical performance comparison
- Management information reporting
- Commercial decision-making
- Business recommendation development
- Analytical problem-solving
- Critical evaluation of analytical limitations

## Conclusion

This project demonstrates how Microsoft Power BI can transform retail transaction information into an interactive financial and commercial reporting solution.

By combining relational data modelling, DAX measures, historical sales comparisons and geographical visualisations, the dashboard provides a consolidated approach to evaluating retail business performance.

The analysis establishes a foundation for investigating profitability, product performance, customer segment contributions and order returns.

The project demonstrates transferable analytical and technical capabilities relevant to data analysis, financial analysis, commercial analysis, management information, reporting, performance analysis and business intelligence roles.

## Data Source and Acknowledgements

Dataset: Sample Superstore

Source file: sample_-_superstore.xls

The Sample Superstore dataset was supplied as part of a practical Power BI learning and portfolio development exercise.

Credit is given to the original dataset creators and any associated learning resources used during project development.

The precise dataset distribution source, original tutorial attribution and redistribution permissions have not been independently confirmed.

The dataset remains subject to its original ownership and distribution terms.

This project is intended for educational and professional portfolio demonstration purposes.

The accompanying project documentation was prepared with AI-assisted technical review.
