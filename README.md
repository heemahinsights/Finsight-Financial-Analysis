# FinSight Financial Performance Analysis (2024–2025)

## Table of Contents

• [Project Overview](#project-overview)

• [Business Problem](#business-problem)

• [Project Objectives](#project-objectives)

• [Data Source](#data-source)

• [Data Cleaning](#data-cleaning)

• [Data Modeling](#data-modeling)

• [DAX Measures](#dax-measures)

• [Dashboard Overview ](#dashboard-overview)

• [key Findings](#key-findings)

• [Strategic Recommendations](#strategic-recommendations)

• [Limitations](#limitations)

• [Tools Used](#tools-used)

### Project Overview

This project analyses the financial performance of FinSight Distribution & Consumer Products Ltd. between 2024 and 2025 using Microsoft Power BI.

The analysis investigates why significant revenue growth did not translate into proportional profit growth. It examines revenue, cost of sales, operating expenses, branch performance and departmental performance to identify the major factors affecting profitability.

### Business Problem

Despite experiencing substantial revenue growth in 2025 compared with 2024, the company recorded a significant decline in its net financial position.

Management required an interactive financial reporting solution to understand the factors behind this performance and support better financial and operational decisions.

### Project Objectives

•	Analyze financial performance between 2024 and 2025.

•	Compare revenue, cost of sales, operating expenses and profitability.

•	Identify major operating and cost-of-sales drivers.

•	Evaluate financial performance across branches and departments.

•	Develop actionable recommendations for management.

### Data Source

The analysis uses a financial transactions dataset for FinSight Distribution & Consumer Products Ltd., covering the 2024 and 2025 financial years.

### Data Cleaning

Data preparation was carried out using Power Query.

Key activities included:

•	Reviewing data quality and column structures.

•	Handling missing department and cost centre identifiers.

•	Creating Unknown categories for records with missing identifiers.
  
•	Preparing and standardizing data for financial analysis.

•	Creating a date table for time-based reporting.

### Data Modeling 

A relational data model was developed using:
	
•	FactFinancialTransactions
	
•	DimAccount
	
•	DimCostCentre
	
•	DimBranch
	
•	DimDepartment
	
•	DateTable

The model uses one-to-many relationships between the dimension tables and the financial transaction fact table.

### DAX Measures

DAX was used to calculate key financial metrics, including:

•	Total Revenue
	
•	Total Cost of Sales
	
•	Gross Profit
	
•	Operating Expenses
	
•	Other Expenses
	
•	Other Income
	
•	Operating Profit
	
•	Final Net Profit/Loss
	
•	Gross Profit Margin
	
•	Net Profit Margin

### Dashboard Overview

The Power BI report consists of six interactive dashboard pages designed to provide insights into the financial performance of FinSight Distribution & Consumer Products Ltd. between 2024 and 2025.

#### Executive Dashboard

Provides a high-level overview of the company’s financial performance, highlighting key financial indicators and year-on-year comparisons.

<img width="1293" height="688" alt="image" src="https://github.com/user-attachments/assets/ebe9a28a-7116-405b-b9a5-dc6fdeba38d1" />

#### Profit & Loss Summary

Presents a summarized view of the company’s income and expenses, showing how revenue, cost of sales and operating expenses affect overall profitability.

<img width="1261" height="673" alt="image" src="https://github.com/user-attachments/assets/f83b3e88-6b46-4980-ac82-09b18a8d2d6a" />

#### Branch Analysis

Examines financial performance across the company’s branches, allowing comparisons of revenue, expenses and profitability.

<img width="1300" height="685" alt="image" src="https://github.com/user-attachments/assets/25275feb-c514-425e-8270-b8000368f6a1" />

#### Department Analysis

Evaluates financial performance across departments, providing insights into departmental revenue, gross profit, operating expenses and net profit or loss.

<img width="1246" height="678" alt="image" src="https://github.com/user-attachments/assets/50972cb3-92f7-4d82-b9cf-937f9ef9d4d8" />

#### Operating Analysis

Highlights the top five operating expense categories, comparing their financial impact across 2024 and 2025 to identify the major drivers of operating costs.

<img width="1254" height="679" alt="image" src="https://github.com/user-attachments/assets/3e99e037-7a8c-4014-a3e6-b40bfe0aae9b" />

#### Cost of Sales Analysis

Presents the top five cost of sales categories, showing their contributions to total cost of sales and helping identify the major cost drivers between 2024 and 2025.

<img width="1264" height="687" alt="image" src="https://github.com/user-attachments/assets/8eafa67a-2d65-4b04-a06b-a371f429da1d" />

### Key Findings

•	Revenue increased from approximately ₦1.41 billion in 2024 to ₦2.15 billion in 2025.
	
•	Revenue grew by approximately 52.63%.

•	Cost of sales increased by approximately 61.92%.
	
•	Gross profit increased by only approximately 6.41%.
	
•	Operating expenses increased by approximately 78%.
	
•	Gross profit margin declined from 16.73% in 2024 to 11.67% in 2025.
	
•	Net loss worsened from approximately ₦691.10 million in 2024 to ₦1.38 billion in 2025.

The findings indicate that rising cost of sales and operating expenses significantly weakened the company’s profitability despite revenue growth.

### Strategic Recommendations

1. Strengthen Cost Control and Operational Efficiency

Management should introduce stronger cost-monitoring measures, particularly for cost of sales, diesel and fuel, freight and delivery, staff salaries and warehouse expenses. Regular budget-versus-actual reviews should be conducted to identify excessive spending, reduce operational waste and improve resource utilisation.

2. Improve Revenue Quality and Protect Profit Margins

The company should review procurement costs, supplier pricing, importation expenses and selling prices to ensure that revenue growth translates into improved gross profit. Management should also assess product-level profitability and focus on sales activities that generate sustainable margins rather than concentrating only on increasing revenue.

3. Strengthen Financial Accountability and Data-Driven Decision-Making

Management should improve transaction coding by ensuring that every financial transaction is assigned to the correct department and cost centre. Branch and departmental performance should be monitored regularly through the Power BI dashboard, with clear responsibility for financial targets and corrective actions where performance falls below expectations.

### Limitations
	
•	Some transactions contained missing department and cost centre identifiers.
	
•	The analysis covers only the 2024 and 2025 financial periods.
	
•	External economic factors such as inflation, exchange rate movements and fuel price changes were not independently established.
	
•	The analysis is intended for management reporting and does not constitute an independent financial audit.

### Tools Used
	
•	Microsoft Power BI
	
•	Power Query
	
•	DAX
