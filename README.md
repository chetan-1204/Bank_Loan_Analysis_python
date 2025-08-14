# 📊 Bank Loan Analysis

## 📌 Project Overview
This project analyzes financial loan data to uncover key insights into loan performance, borrower characteristics, and potential risk factors.  
Using Python, Pandas, and data visualization techniques, we explored trends, repayment behavior, and factors influencing loan defaults.

## 📂 Dataset
- **Source:** financial_loan.xlsx  
- **Rows:** 38,576  
- **Columns:** 24  
- **Key Columns:**
  - `loan_status`: Loan repayment status  
  - `loan_amount`: Amount borrowed  
  - `annual_income`: Borrower’s annual income  
  - `int_rate`: Interest rate on loan  
  - `dti`: Debt-to-income ratio  
  - `grade` & `sub_grade`: Loan quality ratings  
  - `issue_date`: Loan issued date  

## 🔍 Objectives
1. Analyze the distribution of loans by grade, purpose, and term.  
2. Identify factors influencing loan defaults.  
3. Study borrower demographics and income distribution.  
4. Explore relationships between interest rates, loan amounts, and default probability.

## 📈 Key Insights
- Higher loan grades (A & B) have lower default rates.  
- Borrowers with higher **DTI** ratios tend to default more often.  
- Most loans are issued for **36-month terms**.  
- Certain purposes, such as **small business loans**, carry higher risks.

## 🛠️ Technologies Used
- **Language:** Python  
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn  
- **Notebook:** Jupyter  

## 📊 Visualizations
- Loan status distribution  
- Grade vs. default rate  
- Loan amount vs. interest rate  
- Income distribution of borrowers  
- DTI ratio analysis  

## 🚀 How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/bank-loan-analysis.git
