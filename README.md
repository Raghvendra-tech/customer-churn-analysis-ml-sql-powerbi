#  Churn Analysis & Prediction – Power BI + SQL + Python  

##  Overview  
Customer churn is one of the biggest challenges businesses face today. This project combines **ETL (SQL Server)**, **Power BI dashboards**, and **Machine Learning (Random Forest in Python)** to analyze customer data, identify churn drivers, and predict future churners.  

The end-to-end solution includes:  
- ETL pipeline to clean and structure raw data in SQL Server.  
- Interactive **Power BI dashboard** for demographic, geographic, account, and service-level insights.  
- A **Random Forest ML model** to predict future churners.  
- Integration of predicted churn results back into Power BI for visualization.  

---

##  Objectives  
- Understand customer demographics, contracts, services, and payment patterns.  
- Identify churn drivers and create customer profiles for targeted campaigns.  
- Predict at-risk customers using machine learning.  
- Provide actionable insights for reducing churn and improving retention.  

---

##  Project Workflow  

### **Step 1 – ETL Process (SQL Server)**  
- Created database `db_Churn`.  
- Imported CSV into staging tables.  
- Cleaned null values & transformed data.  
- Created production tables and SQL views for Power BI.  

### **Step 2 – Power BI Data Transformation**  
- Added calculated columns (Churn Status, Monthly Charge Range, Age & Tenure Groups).  
- Created unpivoted tables for services.  

### **Step 3 – Power BI Measures**  
- KPIs: Total Customers, New Joiners, Total Churn, Churn Rate.  

### **Step 4 – Power BI Dashboard**  
- **Summary Page:** KPIs, demographic churn, contract/tenure analysis.  
- **Churn Distribution:** Categories & reasons.  
- **Service Usage:** Internet type & service-level churn.  

### **Step 5 – ML Model (Python, Jupyter Notebook)**  
- Built Random Forest classifier with **scikit-learn**.  
- Feature encoding, train/test split, evaluation (confusion matrix & classification report).  
- Feature importance visualization.  

### **Step 6 – Churn Prediction Visualization**  
- Imported predicted churn data into Power BI.  
- Created additional dashboard page for **predicted churners**.  

---

##  Dashboard Features  

### **1. Churn Analysis Dashboard**  
- KPI cards for customer summary.  
- Churn rate breakdown by **age, gender, contract type, tenure, and state**.  
- Tooltip-based drilldowns into churn reasons.  
- Service usage analysis (internet type, add-ons).  

### **2. Prediction Dashboard (Customers at Risk)**  
This page highlights customers most likely to churn, based on the Random Forest model.  
Key insights:  
- **Predicted Churners Count:** 378  
- **Gender Split:** 246 Female vs. 132 Male  
- **Age Groups:** Highest churn in 35–50 & 50+ groups.  
- **Tenure Groups:** Customers with tenure ≥ 24 months most likely to churn.  
- **Marital Status:** Nearly balanced between married & non-married.  
- **Payment Method:** Credit card users show higher churn tendency.  
- **Contracts:** Majority of churners are on month-to-month contracts.  
- **State-wise Distribution:** Top states include Uttar Pradesh, Maharashtra, and Tamil Nadu.  

 **Prediction Dashboard Snapshot**  
![Dashboard Preview](https://drive.google.com/uc?export=view&id=1n_ktGgD8vGFTpUTpI6C2r4eL2y7MB-aC)    

---

##  Tech Stack  
- **Database:** SQL Server (SSMS for ETL & data management)  
- **Visualization:** Power BI  
- **Programming:** Python (pandas, numpy, matplotlib, seaborn, scikit-learn, joblib)  
- **Machine Learning:** Random Forest Classifier  
- **DAX (Data Analysis Expressions)** – Used for calculated measures, dynamic visuals, and conditional logic.
- **Data Modeling** – Relationships established among tables (index,date table ) to enable cross-filtering and aggregation.
- **File Format** – .pbix for development and .png for dashboard previews.
- **git** - git commond to upload repo

---

##  Installation & Setup  

### **1. Database Setup**  
- Install [SQL Server & SSMS](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms).  
- Create database `db_Churn`.  
- Import raw CSV data into staging tables.  
- Run provided SQL scripts to clean & transform data.  

### **2. Power BI Setup**  
- Open Power BI Desktop.  
- Connect to SQL Server views (`vw_ChurnData`, `vw_JoinData`).  
- Apply transformations & load measures.  

### **3. Machine Learning Model**  
Install dependencies:  
```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```
### Run the Jupyter Notebook to:
- Train Random Forest model.  
- Evaluate performance.  
- Generate churn predictions for new joiners.  

---

##  Results & Insights  
- Built an **interactive dashboard** for both historical & predicted churn analysis.  
- Identified **key drivers of churn** such as contract type, tenure, and payment method.  
- Successfully predicted **future churners** for proactive retention strategies.  

---

##  Color Palette  
- `#4A44F2`  
- `#9B9FF2`  
- `#F2F2F2`  
- `#A0D1FF`  

---

##  Future Improvements  
- Deploy ML model as an API for real-time predictions.  
- Automate ETL pipeline for live dashboards.  
- Add segmentation-based retention strategies.  

---

##  Dashboard Preview  
![Dashboard Preview](https://drive.google.com/uc?export=view&id=1g9HBMsL4eQx2OSxAA-sFAN8arEAJVFQx)
![Dashboard Preview](https://drive.google.com/uc?export=view&id=1n_ktGgD8vGFTpUTpI6C2r4eL2y7MB-aC)  

---

##  Acknowledgements  
- Microsoft SQL Server for ETL.  
- Power BI for visualization.  
- Python (scikit-learn) for ML model.  


## linkedin profile 

[![linkedin](https://www.linkedin.com/in/raghvendra-choudhary-9bb39a281)](https://www.linkedin.com/)


