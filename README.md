# Causal-Analysis-of-Delivery-Delays-on-Customer-Ratings


## Overview

Delivery experience is a critical component of customer satisfaction in e-commerce platforms. Late deliveries can significantly impact how customers rate their purchases, but measuring this impact using observational data is challenging due to potential confounding factors such as shipping distance, product characteristics, and seasonal effects.

This project conducts a **causal analysis** to quantify the impact of delivery delays on customer ratings using real-world e-commerce order data.

To estimate credible treatment effects, we combine:

- **Propensity Score Matching (PSM)**
- **Causal Machine Learning (Causal Forest)**

The goal is not only to estimate the **average causal effect** of delivery delays but also to understand **heterogeneous treatment effects** across different types of orders.

---

# Dataset

The dataset contains approximately **115,000 e-commerce orders**.

Each observation corresponds to an order with information about delivery performance, product attributes, and customer ratings.

### Key Variables

| Variable | Description |
|---|---|
| Rating | Customer rating (1–5 stars) |
| is_delivery_late | Whether the order was delivered late |
| distance_km | Shipping distance |
| freight_value | Shipping cost |
| product_price | Product price |
| product_weight_kg | Product weight |
| month | Order month |
| product_category_name_encoded | Product category |

### Treatment Variable

```

is_delivery_late

```

### Outcome Variable

```

Rating

```

### Covariates

```

distance_km
freight_value
product_price
product_weight_kg
month
product_category_name_encoded

```

These variables capture **logistics and product characteristics** that may influence both delivery delays and customer ratings.

---

# Research Question

This project aims to answer the following questions:

- What is the **causal impact of delivery delays** on customer ratings?
- How large is the **average treatment effect**?
- Does the effect vary across different types of orders?
- Which orders are **most sensitive to delivery delays**?

---

# Methodology

The analysis follows a **causal inference pipeline** consisting of the following steps:

1. Exploratory Data Analysis (EDA)
2. Propensity Score Estimation
3. Propensity Score Matching
4. Matching Diagnostics
5. Treatment Effect Estimation
6. Heterogeneous Treatment Effect Analysis

---

# 1. Exploratory Data Analysis

Initial analysis examines:

- Distribution of customer ratings
- Frequency of late deliveries
- Relationships between logistics variables and ratings
- Correlation across key features

Key observations:

- Most customer ratings are **4–5 stars**
- Late deliveries occur in roughly **6% of orders**
- Shipping distance and freight cost vary substantially across orders

---

# 2. Propensity Score Matching

Delivery delays are **not randomly assigned**.

For example:

- Long-distance orders are more likely to be delayed
- High-value products may have different logistics handling
- Seasonal effects may influence delivery performance

Directly comparing ratings between delayed and non-delayed orders may therefore produce **biased estimates**.

To address this issue, we apply **Propensity Score Matching (PSM)**.

### Step 1: Estimate Propensity Scores

The propensity score is defined as:

```

P(T = 1 | X)

```

where

```

T = is_delivery_late
X = covariates

```

These scores represent the probability that an order experiences a delivery delay given its characteristics.

---

### Step 2: Perform Matching

We perform **1:1 nearest neighbor matching** between treated and control units based on propensity scores.

This creates matched pairs of orders that are **similar in observable characteristics** but differ in delivery delay status.

---

# Treatment Effect Estimation

After matching, we estimate three causal quantities:

| Estimator | Interpretation |
|---|---|
| ATT | Average Treatment Effect on Treated |
| ATC | Average Treatment Effect on Controls |
| ATE | Average Treatment Effect |

### Estimated Effects

```

ATT ≈ -1.97
ATC ≈ -1.90
ATE ≈ -1.90

```

### Interpretation

Late deliveries reduce customer ratings by approximately **1.9 stars on average**.

This indicates that delivery delays have a **substantial negative impact on customer satisfaction**.

---

# Matching Quality Diagnostics

To ensure credible causal inference, we evaluate the quality of the matched sample.

## Covariate Balance

We compute **Standardized Mean Differences (SMD)** before and after matching.

Goal:

```

|SMD| < 0.1

```

Results show that after matching, all covariates fall within acceptable balance thresholds, indicating that the treatment and control groups are **comparable**.

---

## Propensity Score Overlap

We examine the distribution of propensity scores in treatment and control groups.

Adequate overlap ensures **common support**, meaning that comparable observations exist across both groups.

This condition is necessary for valid causal inference using matching methods.

---

# Causal Machine Learning

While PSM estimates the **average treatment effect**, it does not capture how treatment effects vary across observations.

To explore **heterogeneous treatment effects**, we apply **Causal Forest**.

Library used:

```

econml

```

Model:

```

CausalForestDML

```

This model estimates the **Conditional Average Treatment Effect (CATE)**:

```

τ(x) = E[Y(1) − Y(0) | X = x]

```

---

# Results

### Average Conditional Treatment Effect

```

Average CATE ≈ -1.81

```

This result confirms the negative effect of delivery delays on customer ratings.

---

# Heterogeneous Treatment Effects

Causal Forest reveals that treatment effects vary across different types of orders.

Key drivers of heterogeneity include:

- Shipping distance
- Freight cost
- Product characteristics

Visualization analysis includes:

- Distribution of treatment effects
- Feature importance for treatment effects
- Treatment effect vs shipping distance
- Treatment effect across distance quantiles

---

# Key Insight

Orders with:

- **Longer shipping distances**
- **Higher shipping costs**

tend to experience **stronger negative impacts from delivery delays**.

This suggests that customers receiving long-distance shipments may be **more sensitive to delivery disruptions**.

---

# Business Implications

These findings can inform operational strategies such as:

### Logistics Prioritization

Orders predicted to be more sensitive to delays can be prioritized in logistics planning.

### Customer Experience Management

Platforms may provide proactive notifications or compensation for high-risk orders.

### Risk Monitoring

E-commerce platforms can identify orders where delivery delays would have the largest negative impact on customer satisfaction.

---

# Tech Stack

Python

Libraries used:

```

pandas
numpy
scikit-learn
DoWhy
econml
matplotlib
seaborn
statsmodels

```

---

# Project Structure

```

project
│
├── data-exploration.ipynb
│
├── propensity-score-matching.ipynb
│
├── causal-forest.ipynb
│
├── processed_data
│
└── README.md

```

---

# Key Techniques Used

- Causal inference
- Propensity score matching
- Covariate balance diagnostics
- Propensity score overlap analysis
- Causal machine learning
- Causal forest
- Heterogeneous treatment effect estimation

---

# Future Work

Possible extensions include:

- Sensitivity analysis for unobserved confounding
- Alternative causal estimators (IPW, doubly robust methods)
- Uplift modeling for targeted interventions
- Integration with logistics decision systems
```

---


