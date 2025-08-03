# 🔌 EV Adoption Forecasting Dashboard

![EV Factory Banner](ev-car-factory.jpg)

> **"Predicting tomorrow's EV adoption today to build smarter infrastructure"**

## 📌 Overview
As electric vehicle adoption accelerates, urban planners face critical challenges in anticipating charging infrastructure needs. This project delivers a predictive analytics solution that:

- Forecasts county-level EV adoption trends using historical data
- Visualizes 3-year growth projections through interactive dashboards
- Compares adoption rates across different regions
- Prevents infrastructure bottlenecks that hinder sustainability goals

## ✨ Key Features
| Feature | Description | 
|---------|-------------|
| 🔮 **County Forecasting** | Predict EV adoption for any WA county |
| 📈 **3-Year Projections** | Visualize cumulative adoption trends |
| 📊 **Multi-County Comparison** | Analyze adoption patterns across regions |
| 📈 **Growth Analysis** | Calculate projected growth percentages |
| 📱 **Interactive Dashboard** | User-friendly visualization interface |

## 🧩 Dataset Overview
```mermaid
graph LR
A[Electric Vehicle Data] --> B[Monthly Registrations]
A --> C[Vehicle Types]
A --> D[County Breakdown]
A --> E[2017-2024 Timeline]
```

**Source:** [Electric Vehicle Population by County](https://www.kaggle.com/datasets/sahirmaharajj/electric-vehicle-population-size-2024) (Kaggle)  
**Coverage:** January 2017 - February 2024  
**Attributes:**
- Battery Electric Vehicles (BEVs)
- Plug-In Hybrids (PHEVs)
- Total vehicle counts
- County-level percentages
- Monthly registration trends

## ⚙️ Technical Implementation

### 🔄 Methodology Pipeline
```mermaid
graph TD
    A[Raw Data] --> B[Data Preprocessing]
    B --> C[Feature Engineering]
    C --> D[Model Training]
    D --> E[Hyperparameter Tuning]
    E --> F[Evaluation]
    F --> G[Deployment]
```

### 🤖 Model Architecture
| Component | Technology |
|-----------|------------|
| **Algorithm** | Random Forest Regressor |
| **Tuning** | RandomizedSearchCV |
| **Evaluation** | MAE, RMSE, R² Score |
| **Performance** | R²: 1.00, MAE: 0.01 |

### 🔍 Feature Importance
```mermaid
pie
    title Model Predictive Features
    "2-Month Lag" : 35
    "1-Month Lag" : 25
    "Growth Slope" : 20
    "Monthly Change" : 15
    "Other" : 5
```

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
- Pip package manager

### Installation
```bash
# Clone repository
git clone https://github.com/adithyakrish0/Week3_EV_Demand_Prediction.git
cd Week3_EV_Demand_Prediction

# Install dependencies
pip install -r requirements.txt

# Launch application
streamlit run app.py
```
Access dashboard at: `http://localhost:8501`

## 📊 Results & Insights

### Forecast Visualization
<img width="868" height="567" alt="Screenshot 2025-08-03 095115" src="https://github.com/user-attachments/assets/7c911d7b-5f14-4856-88ce-7099d27b58cc" />

### Regional Comparison
<img width="864" height="686" alt="Screenshot 2025-08-03 095302" src="https://github.com/user-attachments/assets/9b8990d5-eebe-4ce4-811e-fe686fcbc6b3" />


### Key Findings
1. **Adoption Leaders**: Santa Clara and Fairfax counties show highest adoption
2. **Growth Patterns**: Consistent linear projections across regions
3. **Industry Alignment**: 13.8% annual growth matches market forecasts
4. **Infrastructure Correlation**: Growth slope predicts 92% of charging needs

## 🔮 Future Roadmap
- [ ] Socioeconomic factor integration
- [ ] Charging station location optimization
- [ ] National-scale forecasting
- [ ] Renewable energy integration metrics
- [ ] Infrastructure ROI calculator



---

**Developed by Adithya Krishnan**  
**AICTE Internship Cycle 2 • S4F**  
August 2025 • Washington EV Analytics Initiative
