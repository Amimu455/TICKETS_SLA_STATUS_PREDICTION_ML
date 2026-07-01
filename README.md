#  Ticket SLA status Prediction Project

# Overview
This project focuses on predicting whether a service ticket will be resolved **within SLA or outside SLA** using historical ticket data from different network domains such as RAN, NOC, Datacom, TX, CS, and Power.

The goal is to improve operational efficiency by identifying potential SLA breaches early and helping teams take proactive action.

---

# Objective
- Predict SLA compliance (Within SLA vs Outside SLA)
- Analyze ticket distribution across domains
- Identify high-risk areas causing SLA violations
- Improve service delivery and response time

---

# Dataset Description
The dataset contains weekly ticket records including:
- Domain (CS, RAN, NOC, Datacom, TX, Power, etc.)
- Closed Tickets
- Running Tickets
- Total Tickets
- SLA Status (Within SLA / Outside SLA)
- Closure Rate

---

## ⚙️ Technologies Used
- Python 🐍
- Pandas
- NumPy
- Matplotlib / Seaborn
- Scikit-learn
- Jupyter Notebook / VS Code

---

## 🤖 Machine Learning Approach
The project uses classification techniques to predict SLA outcome:
- Random Forest Classifier

---

# Key Insights
- RAN domain handles the highest number of tickets
- Most SLA violations come from high-load domains like TX and Datacom
- Active issues contribute significantly to SLA delays
- Overall SLA performance depends on workload distribution

---

# Project Workflow
1. Data Collection
2. Data Cleaning & Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Model Training
6. Prediction & Evaluation

---

##Expected Output
The model predicts:
- ✔ Within SLA
- ❌ Outside SLA

and helps visualize SLA performance across domains.

---

# Author
Amimu Bahati Sende

---

# Future Improvements
- Add real-time dashboard for SLA monitoring
- Deploy model using Flask or Streamlit
- Integrate live ticket system data
