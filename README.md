# Taofeek Salami | Data Analyst

I analyse customer, product and credit-risk data and turn it into recommendations a business can act on. My work spans SQL, Python, Excel and Tableau, from data-quality checks and statistical testing to clear findings.

**Focus areas:** Credit Risk Analytics · Product Analytics · CRM & Customer Analytics  
**Location:** Ilorin, Nigeria (WAT, UTC+1) · **Availability:** Remote · Full-time or contract

[![Portfolio](https://img.shields.io/badge/Portfolio-taofeeksalami.com-1F2937?style=for-the-badge)](https://taofeeksalami.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/taofeek-salami-460a93245)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:salamitaofeek92@gmail.com)
[![DataCamp Certified](https://img.shields.io/badge/DataCamp-Certified%20Associate%20Data%20Analyst-05192D?style=for-the-badge)](https://www.datacamp.com/certificate/DAA0015344805241)

---

## How I Approach Analysis

- **Start with the decision.** Define the business question, success measures and decision criteria before interpreting results.
- **Validate before reporting.** Check row counts, joins, filters and calculated metrics against their underlying outputs.
- **Make limitations visible.** Distinguish what the data supports from what it cannot establish.
- **Document the process.** Follow a phase-based workflow in my [Data Analysis Playbook](https://github.com/HarjiiBoss/analytics-playbook), with six check tools that verify every published figure and stop unfinished work from going public. Three of them run on every commit.

---

## Client Work

### 📋 Baseline Survey Analysis — Private Client
*Excel · Word · Sep–Nov 2026*

End-to-end analysis of a 788-record, 221-column KoboCollect export covering three respondent groups, built entirely in Excel at the client's request. Details are anonymised and no data is shared, as agreed with the client.

- Split the export into one cleaned dataset per respondent group; kept the raw export unmodified and recorded every change in a data-cleaning log.
- Ran 66 significance tests (t-tests, ANOVA and chi-square) with effect sizes and a Bonferroni threshold.
- Built an interactive dashboard in which every result is a formula traceable to the cleaned data, plus a step-by-step guide so a colleague could reproduce the analysis.
- Wrote the final report in Word at the client's request: methodology, results, recommendations and appendices on cleaning decisions and statistical tests.

### 🧾 Barcode Sales & Inventory System — Online Seller
*Excel · VBA · Dec 2026–present*

A paid system for a repeat client who sells online, after earlier sales tracking in Excel; live with about 229 products in 14 categories. Details are anonymised and no client data is shared.

- Built a sales file that scans each product, saves the sale, updates stock and prints a receipt, with buttons to cancel or correct a receipt.
- Kept cost prices and profit in a separate encrypted file, so the sales rep never sees them, with a dashboard of profit by date range, product, category and sales channel.
- Set up the laptop, receipt printer and scanner, and trained the client remotely.
- Agreed a paid monthly business report and analysis as follow-on work.

---

## Featured Projects

### 🏠 Mortgage Credit Risk — Where Should the Cut-Off Sit, and What Loss Remains?
*DuckDB SQL · Python · statsmodels · scikit-learn · Tableau*

Built a mortgage application score on Freddie Mac loan-level data (50,000 sampled loans per origination year, 2006–2008 and 2016–2019) and set out three cut-off options with their expected loss. Default means 90 or more days delinquent, REO acquisition or a credit-loss termination within 24 months of the first payment; the definition was fixed before the data was loaded.

- On **24,289** later loans the score was not built on, its AUC was **0.809** (95% CI: 0.775–0.841) against a pass mark of 0.70 set in advance, and predicted default rates fell inside the observed 95% interval in all **10** risk bands.
- Declining the riskiest band (**12.1%** of loans) and referring the next (**11.2%**) leaves an accepted default rate of **0.225%**, against **0.552%** for all loans.
- Expected loss is **0.0135%** of original balance at base-case loss severity and **0.200%** at the 2006–2008 level, so the level of loss depends on the severity assumed.
- **Recommendation:** Choose one of the three cut-off options against underwriting capacity, price at both loss severities, and check stability and back-test every quarter.

[Repository](https://github.com/HarjiiBoss/mortgage-credit-risk-expected-loss) · [Project page](https://taofeeksalami.com/mortgage-credit-risk-expected-loss) · [Tableau dashboard](https://public.tableau.com/app/profile/taofeek.salami/viz/MortgageCreditRiskExpectedLoss/DB01-Cut-offOptionsandExpectedLoss)

### 🛍️ Online Retail CRM — Which Customers to Protect, Win Back or Leave Alone?
*DuckDB SQL · Python · PyMC-Marketing · scikit-learn · Tableau*

Analysed two years of invoice lines from a UK-based online retailer (1,067,371 lines, 5,839 customers) to size how much revenue sits with customers who are probably no longer active and to set an action for each customer segment. Every definition and threshold was fixed before the data file was opened.

- An estimated **£242,648** of the past year's revenue (**3.04%**) sits with customers who are probably no longer active; counting purchases as invoices instead of days puts it at **£330,813**.
- Only **37 of 4,247** customers who bought in the past year are more likely gone than still buying; Hibernating (**£76,331**) and At risk (high value) (**£67,808**) hold the most revenue at risk.
- The MBG/NBD purchase model passed a holdout test set before the fit: **7,591** predicted against **7,720** actual purchases (ratio **0.983**). The **993 Champions** hold **67.56%** of the past year's revenue.
- **Recommendation:** Protect the Champions and the largest accounts, give At risk (high value) customers a personal win-back contact, use low-cost contact for Hibernating customers, and test each contact against a control group before scaling it.

[Repository](https://github.com/HarjiiBoss/online-retail-crm-analytics) · [Project page](https://taofeeksalami.com/online-retail-crm-analytics) · [Tableau dashboard](https://public.tableau.com/app/profile/taofeek.salami/viz/RevenueatRiskOnlineRetailCRM/DB01-RevenueatRisk)

### 🛒 GA4 E-Commerce Funnel — Which Step to Test First, and for Whom?
*BigQuery SQL · Python · statsmodels · Tableau*

Analysed Google's obfuscated GA4 sample of the Google Merchandise Store (360,129 sessions) to find where the checkout funnel loses the most sessions and whether any visitor group falls short at that step. The rules for what counts as a gap were fixed before any data was examined.

- **78.61%** of sessions end without viewing an item, the step where the funnel loses the most sessions.
- New-visitor sessions view an item at **19.97%** against **25.13%** for returning sessions—a gap of **−5.16 percentage points** (95% CI: −5.53 to −4.79), the only one of eight segment gaps that meets the rules, holding in both sensitivity checks.
- Standard errors clustered by user, because one user can have several sessions; Benjamini-Hochberg correction across the eight comparisons.
- **Recommendation:** Run an A/B test at the product-view step aimed at new visitors, after checking that the events it relies on are recorded completely.

[Repository](https://github.com/HarjiiBoss/ga4-ecommerce-funnel-analysis) · [Project page](https://taofeeksalami.com/ga4-ecommerce-funnel-analysis) · [Tableau dashboard](https://public.tableau.com/app/profile/taofeek.salami/viz/GA4FunnelWheretoTestFirst/DB01-WheretoTestFirst)

### 💳 Fintech Credit Risk Analysis
*SQL · MySQL · Python · pandas · scikit-learn · Tableau*

Built a bureau-independent behavioural risk segmentation and custom Exposure Index for 149,999 borrowers. This was the capstone project for the 3MTT Data Analysis & Visualization programme and was selected as one of Kwara State's top 10 finalists for the 3MTT Airtel NextGen Knowledge Showcase 2.0 (Financial Inclusion track).

- The Critical behavioural-risk tier had a **47.11%** default rate, compared with **2.23%** in the Low tier. Borrowers classified as Critical on both risk and exposure had a **55.0%** default rate.
- Investigated placeholder delinquency codes rather than automatically discarding them. The 269 affected borrowers had a **54.65%** default rate.
- A logistic-regression model using the tiers achieved **0.83 AUC** on held-out data and identified **72% of defaulters** at the evaluated threshold.
- Missing income affected **19.82%** of borrowers; these records were retained in an explicit `Indeterminate` category rather than imputed.

[Repository](https://github.com/HarjiiBoss/fintech-credit-risk-analysis) · [Project page](https://taofeeksalami.com/fintech-credit-risk-analysis) · [Tableau dashboard](https://public.tableau.com/views/FintechCreditRiskAnalysisDashboard/DB01-ExecutiveOverview) · [Live risk check](https://f4872123.mydala.app)

---

## More Projects

### 🎮 Cookie Cats A/B Test — Should the First Gate Stay at Level 30?
*BigQuery SQL · Python · SciPy · statsmodels · Tableau*

Analysed an A/B test involving 90,189 mobile-game players to assess whether moving the first progression gate from level 30 to level 40 affected seven-day retention. Decision criteria were defined before the outcome data was examined.

- Seven-day retention was **19.0%** for the level-30 group and **18.2%** for the level-40 group—a difference of **−0.8 percentage points** for level 40 (95% CI: −1.3 to −0.3 percentage points; *p* = 0.002).
- **Recommendation:** Keep the first gate at level 30 based on the retention evidence.
- Checked the result with a sample-ratio test, power analysis, a bootstrap confidence interval and three sensitivity checks.
- **Scope limitation:** The analysis evaluates retention, not revenue or in-app purchases.

[Repository](https://github.com/HarjiiBoss/cookie-cats-ab-test) · [Project page](https://taofeeksalami.com/cookie-cats-ab-test) · [Tableau dashboard](https://public.tableau.com/views/CookieCats-ShouldtheFirstGateStayatLevel30/CookieCatsShouldtheFirstGateStayatLevel30)

### 📉 Telco Customer Churn Analysis
*SQL · MySQL · Excel · Power Query*

Created 22 SQL queries and 17 analysis-ready datasets to support a four-dashboard Excel reporting suite covering customers, revenue and churn risk.

- Overall churn rate was **26.54%**.
- **55.5%** of churned customers (1,037 of 1,869) left within their first 12 months.
- Month-to-month customers had a **42.71%** churn rate.
- Fibre-optic customers contributed **62.11%** of monthly revenue and had the highest service-level churn rate (**41.89%**).
- Churned customers had been paying about **£1.67M a year** in charges, 30.50% of total monthly charges.

[Repository](https://github.com/HarjiiBoss/Telco_Customer_Churn_Analysis) · [Project page](https://taofeeksalami.com/Telco_Customer_Churn_Analysis)

### 🚚 Logistics Operations Performance Analysis
*Python · pandas · SciPy · Tableau · TS Academy capstone*

Analysed more than 85,000 trip records across 14 tables, covering drivers, routes and fleet maintenance.

- On-time delivery rate was **44.6%**; a chi-square test found no statistically significant difference in on-time rates between drivers (*p* = 0.41).
- Traced an apparent **−609% route margin** to a faulty fuel join. After estimating fuel cost from gallons used, route-level revenue remaining after fuel ranged from **59% to 78%** (median **72.0%**).
- Analysed **$5.7M** in maintenance spend across 120 trucks; the highest-cost 10% of trucks accounted for **15.2%** of spend.

[Repository](https://github.com/HarjiiBoss/logistics-analysis) · [Project page](https://taofeeksalami.com/logistics-analysis) · [Tableau dashboard](https://public.tableau.com/app/profile/taofeek.salami/viz/LogisticsOperation/LogisticsOperationsDashboard)

### 🛒 Superstore Sales Database Exploration
*Python · MySQL · SQLAlchemy · pandas · Matplotlib*

Designed a normalised MySQL schema and Python/SQLAlchemy ETL pipeline for 8,399 order lines from 2009–2012, then used pandas to answer 10 business questions.

- **50.8%** of order lines were loss-making despite **$14.9M** in revenue.
- Furniture generated a **2.3%** margin on **$5.18M** in sales; Tables recorded a **$99.1K loss**.
- December and January accounted for **9.84%** and **9.69%** of sales, respectively.

[Repository](https://github.com/HarjiiBoss/Superstore_Database) · [Project page](https://taofeeksalami.com/Superstore_Database)

### 📈 Quantium Chip Category & Trial Store Uplift
*Python · pandas · Forage job simulation*

- Cleaned 264,836 transactions to 246,740 chip purchases and joined them with 72,637 loyalty-customer records.
- Budget Older Families were the highest-selling segment, with **$157K** in sales.
- Matched trial stores to control stores using correlation; Store 77 showed the largest uplift, with **32.9% sales uplift**.

[Repository](https://github.com/HarjiiBoss/forage-quantium-data-analytics) · [Project page](https://taofeeksalami.com/forage-quantium-data-analytics)

### 👥 Northwind — Employee Performance & Sales Analysis
*SQL · MySQL*

- The three busiest employees processed **100 of 196 orders (51%)**; the busiest active employee processed 6.7 times as many orders as the least busy.
- **52 of 74 customers (70%)** placed repeat orders.
- **82%** of same-country supplier pairs were in the USA and Europe.

[Repository](https://github.com/HarjiiBoss/Employee-Performance-Sales-Analysis) · [Project page](https://taofeeksalami.com/Employee-Performance-Sales-Analysis)

### 🧾 Northwind — Customer & Product Performance Analysis
*SQL · MySQL*

- **17 customers** had never placed an order: nine in Europe, six in North America and two in Argentina.
- Product prices ranged from **$2.50 to $263.50**; the average was **$28.87**.
- The top 10 customers placed **62 orders**.

[Repository](https://github.com/HarjiiBoss/northwind-customer-analysis) · [Project page](https://taofeeksalami.com/northwind-customer-analysis)

---

## Skills & Tools

| Area | Skills and tools |
|---|---|
| **SQL & databases** | SQL, MySQL, Google BigQuery, joins, CTEs, window functions, subqueries |
| **Python & analysis** | pandas, NumPy, SciPy, statsmodels, scikit-learn, Matplotlib, seaborn, SQLAlchemy, Jupyter |
| **Statistics** | A/B testing, hypothesis testing, confidence intervals, power analysis, bootstrap methods, chi-square tests, logistic regression |
| **Reporting & visualisation** | Tableau, Excel dashboards, Power Query, PivotTables, executive summaries |
| **Workflow** | Git, GitHub, VS Code, MySQL Workbench, TablePlus |
| **AI workflow** | AI-assisted coding and documentation, with automated checks that verify every published figure |

---

## Certifications & Training

| Certification or programme | Issuer | Date |
|---|---|---|
| [Associate Data Analyst](https://www.datacamp.com/certificate/DAA0015344805241) | DataCamp | Jul 2026 |
| Data Analysis & Visualization programme (capstone: Fintech Credit Risk Analysis) | 3MTT (NITDA) | Sep 2026 |
| Data Analytics Programme (capstone: Logistics Operations Performance Analysis) | TS Academy | Jul 2026 |
| Job simulations: Quantium Data Analytics, Deloitte Australia Data Analytics, BCG Data for Decision Makers | Forage | May–Jun 2026 |
| Data Analytics Pathway (seven courses) | IBM SkillsBuild | Jan–Mar 2026 |

---

![GitHub Stats](github-metrics.svg)

---

## Contact

I'm open to **Data Analyst opportunities in credit risk, product and CRM/customer analytics**, including remote full-time and contract roles.

- **Email:** [salamitaofeek92@gmail.com](mailto:salamitaofeek92@gmail.com)
- **LinkedIn:** [taofeek-salami](https://linkedin.com/in/taofeek-salami-460a93245)
- **Portfolio:** [taofeeksalami.com](https://taofeeksalami.com) — project pages, dashboards and certificates
