# Predictive-Analytics-Project

<img width="731" height="411" alt="image" src="https://github.com/user-attachments/assets/84d4128d-3808-4f60-8aed-f5f30136d312" />


# 📊 Telco Customer Churn Prediction & Risk Scoring Pipeline

**An End-to-End Predictive Analytics Project Using IBM SPSS Modeler 18.0 and CHAID Decision Tree**

---

## 📌 Project Overview

Customer churn is one of the major challenges faced by telecommunications companies. Losing existing customers directly impacts revenue, profitability, and long-term business growth.

This project implements an end-to-end **Customer Churn Prediction and Risk Scoring Pipeline** using **IBM SPSS Modeler 18.0**. It applies the **CHAID (Chi-squared Automatic Interaction Detection) Decision Tree** algorithm to identify customer churn patterns from historical telecom data and generate confidence-based predictions for new customer records.

The primary objective is to identify customers who are likely to discontinue telecom services so that businesses can implement proactive customer retention strategies.

The project follows the **CRISP-DM (Cross-Industry Standard Process for Data Mining)** methodology, covering data understanding, preparation, modeling, evaluation, and deployment.

---

## 🎯 Project Objectives

- Analyze historical telecom customer records to understand churn behavior.
- Identify key factors influencing customer churn.
- Build a predictive model using the CHAID Decision Tree algorithm.
- Discover high-risk customer segments through decision tree analysis.
- Apply the trained model to unseen deployment data.
- Generate churn predictions with associated confidence scores.
- Export a risk-ranked customer list for targeted retention campaigns.

---

## 🛠️ Technology Stack

| Component | Technology / Details |
|---|---|
| Analytics Platform | IBM SPSS Modeler 18.0 |
| Programming / Modeling Environment | Visual Data Mining Workflow |
| Methodology | CRISP-DM |
| Machine Learning Algorithm | CHAID Decision Tree |
| Training Dataset | `telco x modeling data.xlsx` |
| Deployment Dataset | `telco x deployment data.xlsx` |
| Training Records | 31,769 |
| Training Fields | 23 |
| Target Variable | `churn` |
| Prediction Output | `$R-churn` |
| Prediction Confidence | `$RC-churn` |
| Export Format | `.dat` (Flat File) |

---

## 📂 Dataset Description

The project uses two datasets:

### 1. Training Dataset

**File:** `telco x modeling data.xlsx`

- Total Records: 31,769
- Total Fields: 23
- Purpose: Historical customer analysis and CHAID model training.

### 2. Deployment Dataset

**File:** `telco x deployment data.xlsx`

- Contains customer records for model scoring.
- Used to generate churn predictions using the trained model.
- Does not require the target variable for prediction.

### Important Predictive Features

| Feature | Description |
|---|---|
| `gender` | Customer gender |
| `age` | Customer age |
| `tariff` | Customer tariff plan |
| `dropped_calls` | Number of dropped calls |
| `handset` | Customer handset type |
| `peak_mins` | Peak-hour usage minutes |
| `churn` | Target variable indicating customer churn status |

**Target Variable:** `churn`

The target class represents two customer states:

- **Active:** Customer continues using the telecom service.
- **Churned:** Customer has discontinued the telecom service.

---

## ⚙️ Workflow Architecture

The entire solution was developed in IBM SPSS Modeler 18.0 using a structured stream containing separate training and deployment branches.

### Phase 1: Workspace Setup & Data Ingestion

- Configured the working directory as `Vishal_IBM`.
- Imported `telco x modeling data.xlsx` using an Excel Source node.
- Verified the dataset structure and record count using a Table node.
- Confirmed 31,769 records and 23 fields.

### Phase 2: Data Filtering & Metadata Preparation

- Created a Select node named `data_known` to filter valid records.
- Added a Type node to configure field metadata.
- Assigned appropriate measurement levels:
  - Flag
  - Nominal
  - Continuous
- Defined `churn` as the target variable.

### Phase 3: CHAID Decision Tree Modeling

- Configured the CHAID Decision Tree model node.
- Trained the model using historical customer records.
- Examined decision tree splits across different customer attributes.
- Identified churn patterns involving handset types, tariff plans, gender, and dropped calls.

### Phase 4: Deployment & Model Scoring

- Imported `telco x deployment data.xlsx` into a separate deployment branch.
- Cloned the `data_known` Select node to maintain consistent preprocessing.
- Connected the deployment data to the trained CHAID Model Nugget.
- Generated churn predictions and prediction confidence scores.

### Phase 5: Risk Filtering & Export

- Created a `customer@risk` Select node using scored predictions.
- Applied a Filter node to exclude unnecessary `gadget_*` fields.
- Retained relevant customer information and prediction fields.
- Exported the final customer risk list using a Flat File node.

---

## 🌳 Machine Learning Algorithm: CHAID

**CHAID (Chi-squared Automatic Interaction Detection)** is a decision tree algorithm that uses statistical significance testing to identify relationships between a target variable and its predictors.

In this project, CHAID was used to identify customer groups with different churn probabilities.

### Why CHAID?

- Identifies statistically significant relationships between customer attributes and churn.
- Supports segmentation across categorical customer features.
- Produces interpretable decision trees.
- Helps discover high-risk customer segments.
- Provides actionable insights for customer retention strategies.

The resulting tree highlighted interactions between handset types, tariff categories, gender, and dropped-call behavior.

---

## 📈 Key Insights & Findings

The CHAID model revealed substantial differences in churn behavior across specific customer segments.

### 1. High-Risk Customer Segments

Some specific handset and tariff combinations demonstrated a churn proportion of approximately **94.83%**.

### 2. Low-Risk Customer Segments

Other customer segments showed approximately **95.39% Active customers**, indicating significantly lower churn tendencies.

### 3. Important Churn Factors

The decision tree identified relevant segmentation patterns involving:

- Handset types
- Tariff plans
- Dropped calls
- Gender
- Customer usage behavior

These patterns demonstrate how customer characteristics and service-related factors can help distinguish between active and churned customers.

*Note: The percentages represent observed segment-level churn distributions, not overall model accuracy or independently validated predictive performance.*

---

## 🚀 Model Deployment & Prediction Outputs

After training, the CHAID model was applied to the deployment dataset through the Model Nugget.

Two important prediction fields were generated:

| Field | Description |
|---|---|
| `$R-churn` | Predicted customer churn class |
| `$RC-churn` | Confidence associated with the predicted class |

These fields enable customer segmentation based on predicted churn status and model confidence.

### Final Deliverable

**Output File:** `customers at risk.dat`


The exported file contains relevant customer records along with their predicted churn classes and confidence scores.

This output can support:

- Customer retention campaigns
- Proactive customer outreach
- High-risk account identification
- Targeted promotional offers
- Data-driven customer relationship management

---

## 🔄 CRISP-DM Methodology

The project follows the CRISP-DM framework:

| Phase | Implementation |
|---|---|
| Business Understanding | Identify and reduce telecom customer churn |
| Data Understanding | Explore historical customer records |
| Data Preparation | Filter records and configure metadata |
| Modeling | Train CHAID Decision Tree |
| Evaluation | Inspect decision tree splits and churn distributions |
| Deployment | Score deployment records and export risk predictions |

---

## 📁 Project Structure

The recommended repository structure is:

```text
Telco-Customer-Churn-Prediction/
│
├── README.md
│
├── dataset/
│   ├── telco x modeling data.xlsx
│   └── telco x deployment data.xlsx
│
├── model/
│   └── CHAID_Model_Nugget/
│
├── output/
│   └── customers at risk.dat
│
├── screenshots/
│   ├── workflow_architecture.png
│   ├── chaid_decision_tree.png
│   ├── model_configuration.png
│   └── customer_risk_output.png
│
└── documentation/
    └── project_report.pdf
```

*Note: This is a suggested repository structure. Include only the files and folders available in your actual project.*

---

## 💡 Business Impact

This predictive analytics solution demonstrates how telecom companies can use historical customer information to anticipate churn and take preventive action.

By combining decision tree segmentation with confidence-based prediction scoring, the pipeline provides a practical foundation for:

- Reducing customer attrition.
- Improving customer retention.
- Prioritizing retention outreach.
- Identifying vulnerable customer segments.
- Supporting data-driven business decisions.

---

## 👨‍💻 Author

**Vishal Kumar Singh**

- **Roll Number:** 1240258499
- **Batch:** BCADS35
- **University:** Babu Banarasi Das University
- **Course:** Predictive Analytics (BCADSN15301)
- **Academic Session:** 2026–27

**Submitted To:** Mr. Karan Raj

---

## 📚 Project Information

| Attribute | Details |
|---|---|
| Project Title | Telco Customer Churn Prediction & Risk Scoring Pipeline |
| Domain | Predictive Analytics |
| Platform | IBM SPSS Modeler 18.0 |
| Algorithm | CHAID Decision Tree |
| Methodology | CRISP-DM |
| Project Type | End-to-End Predictive Modeling & Deployment |

---

## ⭐ Acknowledgment

This project was developed as part of the Predictive Analytics coursework at Babu Banarasi Das University. It demonstrates the practical application of data mining, decision tree modeling, customer segmentation, and predictive scoring using IBM SPSS Modeler 18.0.

**If you find this project interesting, feel free to explore the workflow and its implementation.**
