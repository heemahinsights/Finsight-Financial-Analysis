# FinSight Financial Performance Analysis (2024–2025)

## Table of Contents

• [Project Overview](#project-overview)

• [Business Problem](#business-problem)

• [Project Objectives](#project-objectives)

• [Data Source](#data-source)

• [Data Cleaning](#data-cleaning)

• [Data Modeling](#data-modeling)

• [DAX Measures](#dax-measures)

• [Analysis and Dashboard Development](#analysis-and-dashboard-development)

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

<img width="1293" height="688" alt="image" src="https://github.com/user-attachments/assets/47563e7c-558c-4ff5-9398-a27150255509" />


### Analysis and Dashboard Development

Microsoft Power BI was used to develop interactive financial reports covering:
	
  1.	Executive Financial Performance Dashboard
	
  2.	Branch Financial Performance Analysis
	
  3.	Department Financial Performance Analysis
	
  4.	Standardised Profit and Loss Statement
	
  5.	Profit and Loss Summary
	
  6.	Operating Expenses Analysis
	
  7.	Cost of Sales Analysis

The reports provide financial comparisons, expense breakdowns, performance indicators and time-based analysis.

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
