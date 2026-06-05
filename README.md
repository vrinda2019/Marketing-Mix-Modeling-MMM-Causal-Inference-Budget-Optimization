# Marketing Mix Modeling (MMM), Causal Inference & Budget Optimization

## Overview

This project develops an end-to-end **marketing measurement and optimization framework** that combines **Media Mix Modeling (MMM)**, **causal inference**, and **budget optimization** to evaluate advertising effectiveness and support marketing investment decisions.

The objective is to estimate the impact of marketing channels on business outcomes, measure incremental lift, and identify optimal budget allocations under spending constraints.

---

## Business Problem

Marketing teams invest across multiple channels such as TV, Search, and Social Media, but answering the following questions remains challenging:

- Which marketing channels drive the most value?
- How much of observed sales can be attributed to advertising?
- What is the incremental impact of a campaign?
- How should marketing budgets be allocated to maximize returns?

This project addresses these questions using econometric and causal inference techniques.

---

## Project Architecture

```text
Simulated Marketing Data
        ↓
Exploratory Data Analysis
        ↓
Media Mix Modeling (MMM)
        ↓
Incrementality Measurement
(Difference-in-Differences)
        ↓
Budget Optimization
        ↓
Executive Reporting
```

---

## Key Components

### 1. Media Mix Modeling (MMM)

Built a classical MMM framework to estimate channel-level contributions using:

- TV Advertising
- Search Advertising
- Social Media Advertising
- Promotions
- Seasonality
- Trend Effects

#### Marketing Transformations

**Adstock**

Models carryover effects where advertising continues influencing consumer behavior after the initial exposure.

**Saturation**

Models diminishing returns where additional spend produces progressively smaller gains.

---

### 2. Exploratory Data Analysis

Conducted diagnostic analysis to understand:

- Spend distributions
- Channel behavior over time
- Correlation structure
- Lag effects
- Channel-sales relationships
- Marketing contribution patterns

---

### 3. Incrementality Measurement

Implemented **Difference-in-Differences (DiD)** to estimate causal campaign lift.

#### Objective

Measure:

> What would have happened if the campaign had not been launched?

Approach:

- Treatment vs Control groups
- Pre-period vs Post-period comparison
- Incremental sales estimation

---

### 4. Budget Optimization

Developed a constrained optimization engine to identify optimal media allocations.

#### Features

- Fixed budget constraints
- ROI-driven recommendations
- Scenario planning
- Spend reallocation analysis

Example business question:

> How should a fixed marketing budget be distributed across TV, Search, and Social channels to maximize sales?

---


## Author

**Vrinda Tibrewal**

**Focus Areas:** Marketing Analytics, Marketing Science, Causal Inference, Data Science, Applied Machine Learning
