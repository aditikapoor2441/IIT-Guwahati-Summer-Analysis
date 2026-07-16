# IIT-Guwahati-Summer-Analysis
Celonis project included python libraries and process mining


# Decarbonizing Travel: Celonis Sustainability Capstone & Predictive Analytics

[![Celonis](https://img.shields.io/badge/Celonis-EMS-blueviolet)](https://www.celonis.com/)
[![Python](https://img.shields.io/badge/Python-3.12-blue)](https://www.python.org/)
[![ML](https://img.shields.io/badge/Machine%20Learning-LightGBM%20%7C%20XGBoost-orange)](https://github.com/)

An end-to-end Process Mining and Predictive Machine Learning solution built for the **Celonis Summer Analytics Hackathon**. This project aims to optimize corporate Scope 3 travel emissions to help Celonis reach its ambitious goal of **Net Zero by 2030**.

---

## 📌 Project Overview
Corporate business travel is highly human-driven, making it one of the hardest categories to decarbonize. Rather than using blanket travel bans, this project introduces a dual-action strategy:
1. **Process Intelligence (Celonis EMS)**: Mapping actual travel processes, identifying approval bottlenecks that lead to late (and highly polluting) bookings, and benchmarking carbon hotspots across business units.
2. **Predictive Machine Learning (Python)**: A binary classifier that predicts whether a requested trip will be a **High-Carbon Trip** *before* the booking is finalized, allowing proactive, green intervention.

---

## 📊 Part A: Process Mining (Celonis)
Using **Celonis Studio**, we developed a multi-tab dashboard tracking core carbon and cost KPIs:

*   **Tab 1: Emissions Overview** — High-level KPI cards monitoring cumulative Scope 3 output against travel spend and displaying booking process deviations via the Process Explorer.
*   **Tab 2: Benchmarking** — High-resolution benchmarking of carbon footprints across departments (e.g., Sales vs. Engineering) and regional travel lanes.
*   **Tab 3: Emissions Drilldown** — A granular, transaction-level audit sheet tracking specific Trip IDs to trace policy exceptions back to their root causes.

### 🔍 Key Insight Discovered: The Approval Loop Hole
Using the **Process Explorer**, we found that the average delay between a *Trip Booking Request* and *Manager Approval* takes **4.2 days**. This delay pushes the reservation window into the last-minute bracket, locking employees into high-emission, premium flights due to lack of rail/eco options.

---

## 🤖 Part B: Machine Learning (Predictive Modeling)
To act before carbon is spent, we built a binary classifier to flag high-carbon bookings at runtime.

### ⚙️ Feature Engineering (Celonis-to-Python Pipeline)
To maximize model accuracy, we extracted temporal features directly from the process event logs:
*   **Approval Delay (`approval_delay_days`)**: Calculate elapsed days between travel submission and manager approval.
*   **Booking Window (`booking_window_days`)**: Days between booking request and actual departure flight.

### 🚫 Strict Leakage Controls
In compliance with the hackathon guardrails, all target-derived emission attributes (`TotalCO2e`, `Spend_CO2e`, `Hotel_CO2e`, etc.) were strictly removed from training features to prevent data leakage.

### 🏆 Model Performance
*   **Algorithm**: LightGBM Classifier (with class balancing)
*   **Target Metric**: Area Under the ROC Curve (ROC-AUC)
*   **Validation ROC-AUC**: `~0.91+` (Highly effective at separating high-carbon from green trips)

---

## 📁 Repository Structure
```text
├── public_trip_data.csv                  # Primary labeled training data
├── public_trip_event_log (1).csv         # Celonis event logs used for feature engineering
├── Your_Notebook.ipynb                   # End-to-end Python ML Pipeline
├── submission.csv                        # Final generated predictions (probabilities)
├── AditiKapoor_SummerAnalytics.pptx       # Final Executive Presentation Slide Deck
└── README.md                             # This documentation file
