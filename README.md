# 📊 MIS Executive Decision Support System

A professional **Excel-based Management Information System (MIS)** designed to combine data from multiple business departments into one centralized executive dashboard.

The system integrates **Sales, Finance, Inventory, Employees, and KPI Analysis** to help management monitor business performance, identify problems, compare results against targets, and make better data-driven decisions.

---

## 🎯 Project Objective

The purpose of this project is to demonstrate how a **Management Information System** transforms raw business data into useful information for management.

The system follows a simple MIS process:

**Business Data → Data Processing → KPI Analysis → Dashboard → Management Decision**

Instead of reviewing information from different departments separately, managers can use the Executive Dashboard to quickly understand the overall performance of the business.

---

## 📂 Workbook Structure

The Excel workbook contains **7 connected worksheets**:

### 1. 📊 Executive Dashboard

The Executive Dashboard provides management with a high-level overview of business performance.

Main KPIs include:

* Total Revenue
* Net Profit Margin
* Inventory Value
* Number of Employees
* Revenue Performance
* Low Stock Alerts
* Revenue per Employee
* Overall MIS Status
* Monthly Revenue Trend
* Management Attention Areas

The dashboard helps managers quickly identify which areas are performing well and which require attention.

---

### 2. 💰 Sales

The Sales sheet stores information about company sales.

Data includes:

`Month | Region | Product | Category | Units Sold | Revenue | Cost | Gross Profit | Margin`

The system automatically calculates:

**Gross Profit = Revenue − Cost**

and:

**Gross Margin = Gross Profit ÷ Revenue**

This information helps management analyze sales performance across products, categories, regions, and time periods.

---

### 3. 💵 Finance

The Finance sheet monitors the company's financial performance.

It includes:

* Revenue
* Operating Expenses
* Payroll
* Other Expenses
* Total Expenses
* Net Profit
* Net Profit Margin

The system automatically calculates:

**Total Expenses = Operating Expenses + Payroll + Other Expenses**

**Net Profit = Revenue − Total Expenses**

**Net Profit Margin = Net Profit ÷ Revenue**

These indicators help management understand the profitability and cost structure of the business.

---

### 4. 📦 Inventory

The Inventory sheet monitors company stock.

Information includes:

`SKU | Product | Category | Current Stock | Reorder Level | Unit Cost | Inventory Value | Status`

The system automatically calculates:

**Inventory Value = Current Stock × Unit Cost**

Products are classified as:

* 🟢 **OK** — Stock level is healthy
* 🟡 **REORDER** — Stock has reached the reorder level
* 🔴 **OUT OF STOCK** — No stock is available

This allows management to quickly identify products requiring purchasing attention.

---

### 5. 👥 Employees

The Employees sheet provides basic HR performance information.

It includes:

* Employee ID
* Employee Name
* Department
* Role
* Monthly Salary
* Performance Score
* Attendance %
* Employee Status

Employees are automatically classified as:

* 🟢 **High Performer**
* 🟡 **Good**
* 🔴 **Needs Attention**

This provides management with a simple view of workforce performance.

---

## 📈 6. KPI Analysis

The KPI Analysis sheet acts as the analytical engine of the MIS system.

It collects information from the other worksheets and converts it into management KPIs.

The system analyzes:

### Revenue

Compares actual revenue against the company's revenue target.

### Net Profit Margin

Measures how much profit remains after company expenses.

### Inventory Value

Shows the financial value currently invested in inventory.

### Low Stock Items

Identifies products requiring purchasing attention.

### Employee Count

Shows the current workforce size.

### Revenue per Employee

Measures business productivity using:

**Revenue per Employee = Total Revenue ÷ Number of Employees**

---

## 🚦 KPI Status System

Important KPIs are automatically classified into management statuses.

### 🟢 On Target

Performance meets or exceeds the target.

### 🟡 Attention Required

Performance is close to the target but should be monitored.

### 🔴 Below Target

Performance is significantly below expectations and management action may be required.

This makes the system easier for managers to understand without reviewing every calculation.

---

## ⚙️ 7. Settings

The Settings sheet allows important management targets to be changed.

Examples include:

* Company Name
* Reporting Year
* Revenue Target
* Net Profit Margin Target
* Inventory Alert Threshold
* Employee Productivity Target

Changing these targets automatically affects the KPI analysis and management status.

---

## 🧠 Management Decision Support

The system does more than display numbers.

It identifies business areas that require management attention and provides recommended actions.

For example:

**Problem:** Inventory items have reached their reorder level.

**System Alert:** 🟡 Attention Required

**Recommended Action:** Reorder products at or below the defined reorder level.

This demonstrates how MIS supports the decision-making process:

**Identify → Analyze → Report → Recommend → Decide**

---

## 🛠️ Excel Skills Demonstrated

This project demonstrates practical use of:

* Excel formulas
* `IF`
* `AND`
* `COUNTIF`
* `SUM`
* Automated calculations
* KPI calculations
* Target vs Actual analysis
* Conditional formatting
* Excel Tables
* Business logic
* Financial analysis
* Inventory analysis
* Employee performance analysis
* Charts and data visualization
* Executive dashboard design
* Management reporting
* Decision-support logic

---

## 💼 Business Value

An MIS Executive Dashboard can help management:

* Monitor overall business performance
* Centralize information from multiple departments
* Track financial performance
* Monitor sales results
* Identify inventory problems
* Analyze employee performance
* Compare KPIs against targets
* Detect areas requiring attention
* Improve management reporting
* Support data-driven decision-making

---

## 🔄 How the System Works

The project follows this information flow:

**Sales Data**
**Finance Data**
**Inventory Data**
**Employee Data**

↓

**Excel Processing & Business Logic**

↓

**KPI Analysis**

↓

**Executive Dashboard**

↓

**Management Alerts**

↓

**Recommended Actions**

↓

### 🎯 Better Management Decisions

---

## 🚀 Future Improvements

Future versions could include:

* Power Query automation
* SQL database integration
* Power BI integration
* Automated monthly data imports
* Department-specific dashboards
* Budget vs Actual analysis
* Sales forecasting
* Cash flow forecasting
* Advanced inventory analysis
* Employee productivity trends
* Customer analytics
* Interactive slicers and filters
* Automated management reports
* AI-generated business insights

---

## 🎓 Project Purpose

I developed this project as part of my **Management Information Systems (MIS), Business Analysis, Excel, and Data Analytics portfolio**.

The objective was to demonstrate how business information from different departments can be centralized, analyzed, and transformed into useful management insights.

This project demonstrates the connection between **technology, data, business processes, analytics, and management decision-making**, which are key areas of Management Information Systems.

---

## 👤 Author

**Vincent Zeitouny**

MIS | Business Analysis | Excel | Data Analytics | Finance | FinTech
