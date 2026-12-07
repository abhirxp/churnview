# ChurnView

**Predictive Customer Retention & Churn Analytics for SMBs**

ChurnView turns a standard 7-column customer spreadsheet into instant churn risk scores, Random Forest driver diagnostics, and step-by-step retention playbooks—built for subscription businesses that need predictive analytics without enterprise pricing.

🔗 **Live Demo:** [churnview.vercel.app](https://churnview.vercel.app)

---

## Features

- **Zero-Code Data Ingestion:** Upload CSV/Excel files, enter customers manually, download a 10-row Excel template, or test immediately with the built-in 120-row Demo Dataset.
- **ML-Powered Churn Scoring:** Uses a Python `scikit-learn` Random Forest model to calculate per-customer churn probabilities and rank top churn drivers.
- **Interactive Analytics Dashboard:** Overview KPIs, Risk Distribution Donut Chart, Top Churn Drivers, and a ranked High-Risk Customers table.
- **What-If Retention Simulator:** Adjust contract type, support tickets, activity recency, tenure, and monthly spend in real time to see how interventions impact churn risk.
- **Point-Wise Retention Playbook:** Generates tailored, action-oriented retention steps based on simulated customer risk factors.
- **Flexible Access & Auth:** Zero-friction **Guest Mode** from the landing page, plus **Manual (Email/Password)** and **Google OAuth** authentication.
- **3-Tier Hybrid Monetization:**
  - **Free (₹0/mo):** Guest Mode or signed-in access, Demo Dataset & uploads, core analytics, What-If Simulator, top 3 high-risk customer rows, and ad-supported experience (banners + timed pop-ups).
  - **Ad-Free (₹199/mo):** 100% ad-free workspace for clean team and client demos.
  - **Pro (₹499/mo):** Unlocks all high-risk customer rows, the full Point-Wise Retention Playbook, higher dataset limits, persistent cloud storage, and exports.

---

## Required Dataset Schema (7 Columns)

To upload your own CSV or Excel file, include the following columns:

| Column | Type | Description |
| :--- | :--- | :--- |
| `customer_id` | String / ID | Unique customer identifier |
| `tenure_months` | Number | Months the customer has been subscribed |
| `monthly_spend` | Number | Monthly recurring revenue from the customer |
| `support_tickets` | Number | Number of support tickets raised |
| `contract_type` | String | `Monthly`, `Quarterly`, or `Annual` |
| `days_since_last_activity` | Number | Days since the customer's last recorded activity |
| `churned` | Binary (`0` / `1`) | Historical churn label (`1` = churned, `0` = active) |

---

## Tech Stack

- **Frontend:** React (Vite), Tailwind CSS / Dark-Green UI, deployed on **Vercel**
- **Backend & ML:** Python, FastAPI, Pandas, Scikit-learn (Random Forest), SQLite (ephemeral Free tier), deployed on **Render**
- **Authentication:** Local account auth + Google OAuth (`@react-oauth/google`)

---

## Project Structure

```text
churnview/
├── backend/        # FastAPI server, ML scoring pipeline, schema validation & SQLite handling
├── frontend/       # React (Vite) dashboard, What-If Simulator, Auth & Pricing UI
└── .gitignore
