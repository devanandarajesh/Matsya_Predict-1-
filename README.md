# മത്സ്യPredict

**KLWIC Business Analytics Hackathon**  
Theme: Empowering MSMEs through Data-Driven Intelligence

## Basic Details

**Team Name:** Coffee

**Team Members:**
- Hanna Nasrin CA - Adi Shankara Institute of Engineering and Technology

- Devananda Rajesh - Adi Shankara Institute of Engineering and Technology

**Hosted Project Link (if available):** [Link]

## Project Description
മത്സ്യPredict is a seafood business intelligence and forecasting platform designed to empower seafood wholesalers and traders with data-driven insights. Using seven-day business data, it analyses sales, prices, inventory, freshness, and demand trends to generate intelligent forecasts and smarter business recommendations.

## Problem Statement
Seafood MSMEs often struggle to manage fluctuating fish prices, unpredictable demand, seasonal availability, inventory and freshness due to limited access to data-driven insights. മത്സ്യPredict addresses these challenges by analysing business data and providing sales analytics, demand forecasting, price intelligence and smart procurement recommendations to support better business decisions.

## Proposed Solution
മത്സ്യPredict transforms seven-day seafood business data into actionable insights through interactive dashboards, sales and price analytics, demand forecasting, inventory tracking and freshness alerts. Its unique features include an AI-powered business advisor, smart procurement recommendations and a what-if simulator, helping seafood MSMEs make smarter, data-driven decisions and reduce potential business losses.

## Key Features
1. 7-Day Business Data Analysis – Collects and analyses daily seafood business data.
2. Sales & Purchase Analytics – Tracks revenue, expenditure and estimated gross profit.
3. Seafood Intelligence – Analyses variety-wise sales, quantities and profitability.
4. Demand Forecasting – Identifies demand patterns and predicts short-term trends.
5. Price Intelligence – Monitors seafood purchase and selling price fluctuations.
6. Smart Inventory Management – Tracks stock levels, purchases and sales.
7. Freshness & Spoilage Alerts – Identifies batches requiring priority inspection and attention.
8. Catch & Traceability – Tracks seafood from fishing and landing to purchase and sale.
9. Seasonal Availability Calendar – Displays seafood availability patterns.
10.Supplier Analytics – Compares supplier performance and purchase prices.
11.Customer Insights – Analyses customer preferences and purchasing patterns.
12.AI Business Advisor – Generates automated business insights and recommendations.
13.Smart Procurement Recommendations – Suggests purchasing decisions based on demand and stock.
14.What-if Business Simulator – Evaluates hypothetical price and sales changes.
15.Financial Reports & Export – Generates business summaries and downloadable reports.
   
## Technical Details
- **Languages:**
- HTML5
- CSS3
- JavaScript
- **Frameworks and Libraries:**
- Chart.js – Interactive data visualisations and graphs.
- Font Awesome / Lucide Icons – Interface icons.
- Google Fonts – Typography (if included in the project).
- **Database and Tools:**
- Database: Not used (frontend-only prototype).
- Visual Studio Code – Development environment.
- Git and GitHub – Version control and project hosting.
- Live Server – Local website preview.
- Browser LocalStorage – Optional client-side data persistence.
- CSV – Data upload and export.

### System Architecture
Data Input [Seven-day manual entry / CSV upload] -> JavaScript Data Processing [Validation, calculations and data analysis] -> Business Intelligence Engine [Sales, inventory, pricing and demand analysis] -> Interactive Dashboard [Charts, KPIs, alerts and forecasting insights] -> മത്സ്യPredict [Smarter Business Decisions Recommendations, reports and simulations]

## Data Analytics and AI
*Dataset:* Synthetic demonstration data generated in script.js; it does not come from a real business or market. It has 63 batch records covering 9 seafood categories over 7 days (22–28 December 2026), including quantities, prices, fishing and landing dates, suppliers, customers and storage temperature. Users can replace it through manual entry or CSV upload.

*Data Analysis:* Data is validated and processed in the browser using JavaScript. We calculate revenue, purchase expenditure, estimated gross profit, margin, sell-through rate and remaining stock, grouped by day, seafood, supplier and customer. Demand and price trends compare the first 3 days with the last 3, using a 10% threshold. Freshness alerts use days since landing and storage temperature, and are prompts for inspection, not food safety results.

*AI and Forecasting:* The Business Advisor is a rule-based assistant, not a machine learning model or live AI service. Demand is forecast for 3 days using a least-squares linear trend on total daily sales. In a one-day-ahead test on days 5–7, its mean absolute percentage error was about 8.8%. Simply repeating the previous day's sales did better, at about 6.5%. The forecast is therefore indicative only and needs more real data.

*Insights and Recommendations (demo data):*
- Sales were ₹9.78 lakh, with an estimated gross profit of ₹2.30 lakh (23.6% margin) and 95% sell-through.
- Prawns led revenue (₹2.29 lakh) and gross profit (₹50,862).
- Sardine sold the most by weight (803 kg), while Clams had the highest margin (32.5%).
- Review the next purchase quantities for Mackerel, Squid, Cuttlefish, Clams, Seer fish and Other seafood, which show declining demand.
- Inspect the 5 kg Cuttlefish batch flagged High risk before any sale, and prioritise the batches on Watch.
  
## Business Impact
മത്സ്യPredict helps seafood MSMEs see sales, stock, margins and ageing batches in one place. This can support better purchase quantities, earlier action on unsold stock and closer attention to low-margin products. These benefits have not yet been measured with a real business.

*Feasibility:* The prototype runs in a web browser with no server or database, so it is cheap to try. Chart and icon libraries need an internet connection.

*Scalability:* Data is currently stored in one browser. Wider use would need a secure database, user accounts, multiple sales per batch and integration with billing systems. Forecasting should be retrained and tested on several months of real data, including seasonal and festival effects.

## Installation and Setup

### Installation
No packages or build step are needed. You need Git, a modern web browser and an internet connection for Chart.js and Font Awesome.

bash
git clone https://github.com/devanandarajesh/Matsya_Predict(1).git
cd Matsya_Predict(1)
### Run

## Screenshots

![Dashboard](Dashboard.jpeg)

## Project Demo
[Demo video link, if available.]

## Team Contributions
- Hanna Nasrin CA - Frontend development and analytics | Website layout and navigation, JavaScript calculations, charts, data entry and CSV upload, demand forecast and what-if simulator. 

- Devananda Rajesh - Business research, data and testing | Problem research, seafood business requirements, sample data review, testing, business impact, documentation and presentation. 

---
Built at the KLWIC Business Analytics Hackathon.
