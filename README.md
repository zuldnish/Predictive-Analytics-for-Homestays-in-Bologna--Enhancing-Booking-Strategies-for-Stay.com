# 🏠 Predictive Analytics for Homestays in Bologna
### Enhancing Booking Strategies for Stay.com using RapidMiner

> A data analytics project applying the **CRISP-DM** methodology to predict pricing strategies and guest preferences from real-world homestay listing data.

---

## 👥 Authors

| Name | Programme | Institution |
|---|---|---|
| Dzul Danish Ar-Rahman | B.IT (Hons) Internet of Things | UniKL MIIT |
| Wan Muhammad Aqlan | B.IT (Hons) Internet of Things | UniKL MIIT |

---

## 📌 Overview

This project analyzes homestay listings in Bologna registered on Stay.com to identify key factors influencing guest booking behaviour. Using **RapidMiner Studio**, we processed multi-source datasets and built a **Naive Bayes classification model** to generate actionable insights for pricing optimization and occupancy improvement.

**Goals:**
- Increase occupancy rates and revenue through data-driven pricing strategies
- Identify listings most likely to attract guest bookings
- Deliver interpretable predictions for Stay.com stakeholders

---

## 📂 Dataset

Three datasets were used and merged for this analysis:

| Dataset | Rows | Attributes | Types |
|---|---|---|---|
| Listing Bologna | 4,785 | 18 | Integer, Nominal, Real, Date-time |
| Neighborhood Bologna | 6 | 2 | Nominal |
| Reviews Bologna | 242,026 | 2 | Integer, Date-time |

**Key attributes:** `price`, `room_type`, `neighborhood`, `availability_365`, `number_of_reviews`, `reviews_per_month`, `minimum_nights`

---

## ⚙️ Methodology

### 1. Data Preparation
- **Joined** all three datasets using RapidMiner's Join operator (resulting in 19 attributes)
- **Removed** irrelevant attributes (e.g. `host_id`, `latitude`, `longitude`, `license`) using Select Attributes operator
- **Filtered** rows with missing prices, zero availability, and inactive listings
- **Removed duplicates** using the Remove Duplicate operator

### 2. Feature Engineering

Seven new derived attributes were generated:

| New Attribute | Description |
|---|---|
| `price_category` | Classifies price as `low` (<125), `medium` (<300), or `high` |
| `review_rate` | % of reviews received in the last 12 months |
| `neighbourhood_value` | Flags listings in high-price neighbourhoods |
| `above_50%_availability` | 1 if availability ≥ 167 days/year |
| `above_50%_review_rate` | 1 if review_rate > 50% |
| `price_reevaluation` | 1 if price-to-value mismatch is detected |
| `high_guest_choice` | 1 if listing has high availability, recent reviews & moderate price |

### 3. Modelling
- **Algorithm:** Naive Bayes (efficient, interpretable, handles categorical data well)
- **Validation:** k-fold Cross Validation to ensure generalizable results
- **Targets:** Two binary classification labels — `price_reevaluation` and `high_guest_choice`

---

## 📊 Results

### `price_reevaluation` — Accuracy: **94.06% ± 1.09%**

| | Predicted False | Predicted True | Precision |
|---|---|---|---|
| Actual False | 2301 | 141 | 94.23% |
| Actual True | 77 | 1154 | 93.74% |
| **Recall** | 96.76% | 89.11% | |

### `high_guest_choice` — Accuracy: **98.67% ± 0.74%**

| | Predicted False | Predicted True | Precision |
|---|---|---|---|
| Actual False | 2825 | 49 | 98.30% |
| Actual True | 0 | 799 | 100.00% |
| **Recall** | 100.00% | 94.22% | |

---

## 💡 Key Findings

- Properties with **competitive pricing, high availability, and strong recent reviews** are significantly more likely to attract bookings.
- **Dynamic pricing** based on neighbourhood value and review trends is critical for maximising occupancy, especially during peak periods.
- Listings in the **low-to-medium price range** with active guest engagement consistently scored higher as guest-preferred choices.
- Positive reviews are a major driver of guest preference, reinforcing the importance of service quality for repeat bookings.

---

## 🛠️ Tools & Technologies

![RapidMiner](https://img.shields.io/badge/RapidMiner-Studio-orange)
![Method](https://img.shields.io/badge/Methodology-CRISP--DM-blue)
![Algorithm](https://img.shields.io/badge/Algorithm-Naive%20Bayes-green)

- **RapidMiner Studio** — data preparation, feature engineering, modelling, evaluation
- **CRISP-DM** — project methodology framework
- **Naive Bayes** — classification algorithm

---

## 📁 Repository Structure

```
├── data/
│   ├── listing_BOLOGNA.csv
│   ├── neighborhood_BOLOGNA.csv
│   └── reviews_BOLOGNA.csv
├── process/
│   └── rapidminer_process.rmp
├── report/
│   └── Technical_Report.pdf
└── README.md
```

---

## 📄 License

This project was developed for academic purposes at **Universiti Kuala Lumpur (UniKL MIIT)**.