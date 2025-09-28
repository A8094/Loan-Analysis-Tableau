## [Tableau Dashboard – Loan Analysis](https://public.tableau.com/views/LOANANALYSIS_17589121466280/Story1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link/)

## 🔎 Introduction  

This project analyzes **loan applications, approvals, customer demographics, and credit risk factors** using data sourced from [Kaggle](https://www.kaggle.com/) and visualized in **Tableau**.  

The goal is to uncover insights such as:  
- Approval trends by loan purpose and borrower profile  
- Risk drivers, including **credit score, debt-to-income ratio, and defaults**  
- Growth and demand trends between 2018–2025  
- Key metrics for portfolio health and lending strategy  

---

## 📂 Repository Contents  

- `loan_data.csv` → Raw dataset exported from Kaggle
- `loan_datasource.csv` → Data source from Tableau stored in Excel
- `loan_dashboard.twbx` → Tableau workbook file  
- `analysis.pptx` → Snapshot of dashboards  
- `README.md` → Project documentation  

---

## 🛠️ Tools & Technologies  

- **[Tableau](https://www.tableau.com/)** → Interactive dashboards & visualizations  
- **[Excel](https://www.microsoft.com/en-us/microsoft-365/excel)** → Data exploration and preparation  
- **CSV (Kaggle dataset)** → Raw loan application data  

---

## 📊 Dashboard Overviews, Analysis & Purpose  

### 1️⃣ Loan Applications & Approvals Overview  

**Overview (Charts Included):**  
- **Approval Rate by Loan Purpose (Bar Chart)**  
- **Loan Amount vs Credit Score (Scatter/Line Chart)**  
- **Total Applications Over Time (Line Chart)**  

**Analysis:**  
- Home & Education loans show the **highest approval rates (~20%)**.  
- Higher credit scores correlate with **larger loan amounts**.  
- Applications steadily grow from 2018–2025, indicating **stable market demand**.  

**Purpose:**  
Helps understand **loan demand trends, approval patterns by purpose, and relationship between credit scores and loan amounts**.\image

<img width="2000" height="1125" alt="image" src="https://github.com/user-attachments/assets/c8601dc1-a557-40e7-9dd7-2a02b1f33271" />


---

### 2️⃣ Customer Demographics & Financial Health  

**Overview (Charts Included):**  
- **Age Distribution vs Loan Approved (Bar Chart)**  
- **Credit Score by Employment Status (Bar Chart)**  
- **Loan Approval by Home Ownership (Bar Chart)**  
- **Experience vs Loan Amount (Line Chart)**  
- **Debt-to-Income Ratio by Year & Approval (Line Chart)**  

**Analysis:**  
- Peak approvals in ages **30–40**.  
- **Employed applicants** have highest credit scores; unemployed lag.  
- Mortgage holders receive higher approvals; renters lower.  
- Longer professional experience correlates with larger loans.  
- Approved applicants maintain **DTI ratios below 60%**.  

**Purpose:**  
Evaluates **borrower profiles and financial health**, helping lenders target the safest demographic segments.\image

<img width="2000" height="1110" alt="image" src="https://github.com/user-attachments/assets/fbb988e8-5a38-419f-943e-f1a4b17cc6ae" />


---

### 3️⃣ Risk & Credit Insights  

**Overview (Charts Included):**  
- **Credit Score Ranges vs Approval Rate (Bar Chart)**  
- **Monthly Debt Payments vs Monthly Income (Line/Bar Chart)**  
- **Defaults vs Loan Approval (Bar Chart)**  
- **Loan Amount & Approval by Risk Category (Bar Chart)**  

**Analysis:**  
- Approval rates drop sharply for **credit scores <600**.  
- Healthy income–debt gap for approved borrowers.  
- Previous defaults drastically reduce approval likelihood.  
- High-risk applicants request **larger loans** but receive few approvals.  

**Purpose:**  
Highlights the **credit risk framework**, helping lenders minimize default risk while maintaining growth. \image

<img width="2000" height="1125" alt="image" src="https://github.com/user-attachments/assets/1875ece9-1dd5-4dcc-a5ca-ec2290a5e7b6" />


---

### 4️⃣ Loan Overall Analysis Dashboard  

**Overview (Charts Included):**  
- **Key Metrics (Cards):** Total Applications, Credit Utilization, Defaults, Avg. Credit Score, Avg. Loan Amount, Approval Rate  
- **Year-wise Loan Trend (Line Chart)**  
- **Age-bin Table (Table)**  
- **House Type vs Avg. Loan Approved (Bar Chart)**  
- **Loan Purpose vs Avg. Loan Application (Bar Chart)**  
- **Target vs Actual Credit Utilization (Histogram)**  
- **Employment Status (Pie Chart)**  
- **Risk Category vs Application Date (Area Chart)**  
- **Avg. Loan Duration vs Monthly Income (Scatter Plot)**  

**Analysis:**  
- **Key Metrics:** 2,922 applications; approval rate 23.44%; avg. credit score 572.4; 10% defaults; credit utilization 28%; avg. loan amount 24,810.  
- Age 30–45 is strongest financially (assets, savings, credit lines).  
- Homeowners have higher approvals than renters.  
- Debt Consolidation & Home loans slightly lead among loan purposes.  
- High-risk borrowers consistently present, but slightly declining.  
- Credit utilization peaks mid-age, then drops.  
- Income vs loan duration shows **no strong correlation**.  

**Purpose:**  
Provides a **portfolio-wide snapshot**, enabling:  
- Monitoring of **risk and defaults**  
- Understanding **borrower demographics and behavior**  
- Tracking **loan purpose and utilization trends**  
- Supporting **strategic lending decisions**  \image

<img width="2000" height="1110" alt="image" src="https://github.com/user-attachments/assets/79d293ec-4951-4c00-9d0d-d2007fbf3755" />


---

## 📸 Dashboard Snapshot  

[Dashboard Preview](https://github.com/A8094/Loan-Analysis-Tableau/blob/main/Loan%20analysis%202.pptx/)

## Tableau Public link
[loan analysis viz](https://public.tableau.com/views/LOANANALYSIS_17589121466280/Story1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link/)


---

## 📈 Key Insights  

- Home & Education loans dominate approvals.  
- Strong correlation between **credit score and loan amounts**.  
- Peak borrower age is **30–45**, mostly employed.  
- **Defaults remain low (~10%)**, but approval rates are strict (~23%).  
- Credit utilization rises in mid-age, then falls post-50.  
- Portfolio shows steady application growth and improving credit quality.  

---

## 🚀 How to Use This Repository  

1. Clone or download the repository:  
   ```bash
     https://github.com/A8094/Loan-Analysis-Tableau
2.Open `loan_dashboard.twbx` in Tableau Desktop to explore dashboards interactively.

3.Review `loan_data.csv` to analyze raw inputs.

4'Review `loan_datasource.csv` to analyze datasource from tabuleau.

5.Check `analysis.pptx` for a visual snapshot.

6.Refer to `README.md` for methodology and dashboard context.

----------
## 📌 References

Dataset: Kaggle – Loan Applications Dataset

Tool: Tableau, Excel

     
