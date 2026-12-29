# Superstore Sales and Profitability Analysis

## Project Overview

This project examines Superstore's sales and profitability performance between 2014 and 2017 to identify where the business generates the most profit, where profitability is underperforming, and how discounting relates to financial performance.

While strong sales figures indicate business activity, they do not always translate into strong profitability. This analysis looks beyond revenue to evaluate how effectively Superstore converts sales into profit across its product categories and geographical regions.

The objective is to provide management with actionable insights that can support better pricing decisions, improve profitability, and guide more informed business strategies.

## Business Problem

Superstore generates revenue across multiple product categories and geographical regions, but its profitability is not consistent across the business.

Management needs to understand:

- Which product categories contribute most to overall profit?
- Where is the business experiencing weak profitability?
- How does discounting relate to profit performance?
- Is the business becoming more profitable over time?

The analysis addresses these questions to identify opportunities for improving financial performance.

## Project Objectives

1. Evaluate overall sales and profitability trends from 2014 to 2017.
2. Identify high-performing and underperforming product categories.
3. Compare profitability across geographical regions.
4. Examine the relationship between discounting and profit margins.
5. Develop business recommendations based on the findings.

## Tools and Technologies

- **MySQL:** Data querying, aggregation, and analysis.
- **Power BI:** Data modelling, DAX measures, interactive dashboards, and visual analysis.

## Key Performance Indicators

The analysis focuses on the following metrics:

- Total Sales
- Total Profit
- Profit Margin
- Total Orders
- Units Sold
- Average Discount

Profit margin is calculated as total profit divided by total sales.

## Key Findings

### 1. Overall Business Performance

![Sales and Profitability analysis Overview](images/first-overview)

Between 2014 and 2017, Superstore generated:

| Metric | Performance |
|---|---:|
| Total Sales | $2.3M |
| Total Profit | $286.40K |
| Average Profit Margin | 12.47% |
| Units Sold | ~38K |
| Orders | ~5K |

Sales and total profit increased throughout the period. However, profit margin declined in 2017 after reaching its highest level in 2016, indicating that revenue growth did not translate into continuous margin improvement.

### 2. Product Category Profitability

Technology was the largest contributor to total profit, generating $145.46K, approximately 50.8% of overall profit.

Office Supplies recorded the highest sales volume, with approximately 23,000 units sold, while maintaining a strong 17.04% profit margin.

Furniture presented the most significant profitability concern. Despite generating $742K in sales, it produced only $18.45K in profit, representing a margin of just 2.49%.

### 3. Regional Profitability

<img width="985" height="559" alt="image" src="https://github.com/user-attachments/assets/25287183-a3f8-4a21-948a-2893d49b6b2e" />



Regional performance varied considerably.

| Region | Sales | Profit | Profit Margin |
|---|---:|---:|---:|
| West | $725.46K | $108.42K | 14.94% |
| East | $678.78K | $91.52K | 13.48% |
| South | $319.72K | $46.75K | 11.93% |
| Central | $501.24K | $39.71K | 7.92% |

The West recorded the strongest profitability, while Central had the weakest margin despite generating more sales than the South.

Central also recorded the highest average discount at 24.04%, making it an important area for further commercial review.

### 4. Discounting and Profitability

The analysis identified a relationship between higher discount levels and weaker profit margins. Average profit margins declined into negative territory at discount levels above 20%.

This highlights the importance of evaluating discounts based on their contribution to profitability rather than sales volume alone.

![Sales and Profitability analysis Overview](images/second-overview)

## Business Recommendations

Based on the findings, the following actions are recommended:

1. **Review Furniture profitability:** Investigate pricing, product mix, discounting, and costs to identify the reasons for its weak margin.
2. **Improve Central region performance:** Review regional discounting practices and identify products or transactions contributing to low profitability.
3. **Protect high-performing categories:** Maintain the strong profitability of Technology and Office Supplies while identifying opportunities for profitable growth.
4. **Strengthen discount controls:** Evaluate discounts based on their effect on profit margins and profit per order.
5. **Monitor profitability alongside revenue:** Track sales, total profit, and profit margin together to ensure that business growth translates into stronger financial performance.

## Power BI Dashboards

The Power BI dashboards provide interactive views of Superstore's performance across annual trends, product categories, and geographical regions.

<!-- Add dashboard screenshots here -->

## Project Files

| File | Description |
|---|---|
| SQL Scripts | Queries used for data extraction, aggregation, and analysis. |
| Power BI Dashboard | Interactive dashboard containing the performance analysis. |
| Business Report | Detailed report covering findings, business implications, and recommendations. |

<!-- Add links to the relevant files here -->

## Conclusion

The analysis shows that Superstore achieved consistent growth in total profit between 2014 and 2017, but profitability varied significantly across its products and geographical markets.

Technology and Office Supplies were the strongest contributors to profit, while Furniture and the Central region presented important areas for improvement.

The findings highlight an opportunity for Superstore to improve financial performance by focusing not only on generating more sales, but also on ensuring that those sales translate into sustainable profit.
