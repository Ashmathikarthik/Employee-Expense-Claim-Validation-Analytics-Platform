# Employee-Expense-Claim-Validation-Analytics-Platform


# Employee Expense Claim Validation & Analytics Platform

A Streamlit-based application for **submitting, validating, managing, and analyzing employee expense claims**.

## Features

* 👤 Employee expense claim submission
* ✅ Automatic claim validation
* ⚠️ Policy violation detection
* 🛠️ Admin approval/rejection
* 📊 Expense analytics dashboard
* 📈 KPI metrics and charts
* 📁 CSV/Excel file upload
* 💾 SQLite database
* 📥 Download validated reports

## Tech Stack

* Python
* Streamlit
* Pandas
* Plotly
* SQLite
* OpenPyXL

## Project Structure

```text
validation/
├── app.py
├── requirements.txt
├── database.db
├── database/
│   └── db.py
├── validation/
│   └── validator.py
└── data/
```

## Run Locally

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd validation
pip install -r requirements.txt
streamlit run app.py
```

## Workflow

```text
Submit Claim → Validate → Store → Admin Review → Approve/Reject → Analytics
```

## Author

**Ashmathi K**
