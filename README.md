# Indonesian Province Ranking using DSS (SAW & WP Methods)

This repository contains an implementation of a Decision Support System (DSS) for ranking provinces in Indonesia. This analysis is based on 2022 economic data and compares two popular DSS methods: **Simple Additive Weighting (SAW)** and **Weighted Product (WP)**.

## 🎯 Project Objective

The primary objective of this analysis is to build an objective ranking model for 34 provinces in Indonesia (excluding "Indonesia" as an entity). This ranking is based on four key economic criteria to identify the province with the most "ideal" economic conditions based on predefined criteria and weights.

## 📊 Dataset and Criteria

This analysis uses 2022 data sourced from four separate CSV files:

* `gk.df.csv` (Poverty Line)
* `ump.df.csv` (Provincial Minimum Wage)
* `peng.df.csv` (Average Expenditure per capita)
* `upah.df.csv` (Average Wage/Salary per hour)

Data from these four sources were combined and processed to produce a single final dataset used by the DSS model.

### Criteria, Weights, and Types

The following are the criteria, weights, and types used in the DSS calculation:

| Code | Criteria | Weight | Type | Description |
| :--- | :--- | :--- | :--- | :--- |
| **C1** | `Poverty-Line` | 20% | `Cost` | The lower the value, the better. |
| **C2** | `Monthly-Minimum-Wage`| 25% | `Benefit`| The higher the value, the better. |
| **C3** | `Monthly-Expenditure` | 20% | `Cost` | The lower the value, the better. |
| **C4** | `Avg-Monthly-Salary` | 35% | `Benefit`| The higher the value, the better. |

*Note: `Avg-Monthly-Salary` is a derived column calculated from `Avg-Hourly-Wage` multiplied by 173 (assuming monthly working hours).*

## ⚙️ Methodology

This project implements and compares two DSS methods:

### 1. Simple Additive Weighting (SAW)
The SAW method (also known as the weighted sum method) works by:
1.  Normalizing the decision matrix (province data) based on the criteria type (`benefit` or `cost`).
2.  Multiplying the normalized matrix by the criteria weight vector.
3.  Summing the multiplication results for each criterion to get the final score for each alternative.
4.  The rank is determined based on the highest final score.

### 2. Weighted Product (WP)
The WP method works by using weighted multiplication:
1.  Normalizing the criteria weights.
2.  Raising the value of each criterion to the power of its weight (positive weight for `benefit`, negative weight for `cost`).
3.  Calculating the S-Vector (preference) value for each alternative by multiplying all the exponentiation results.
4.  Calculating the V-Vector (relative preference) value by dividing each alternative's S-Vector by the total S-Vector sum.
5.  The rank is determined based on the highest V-Vector value.

## 🏆 Analysis Results

Both methods provide consistent results, especially for the top ranks.

### Top Rankings (SAW Method)
| Rank | Province | Final Score |
| :--- | :--- | :--- |
| **1** | DKI JAKARTA | 0.785601 |
| **2** | SULAWESI SELATAN | 0.722477 |
| **3** | SULAWESI UTARA | 0.719183 |

### Top Rankings (WP Method)
| Rank | Province | V-Value |
| :--- | :--- | :--- |
| **1** | DKI JAKARTA | 0.034611 |
| **2** | SULAWESI UTARA | 0.033431 |
| **3** | SULAWESI SELATAN | 0.033198 |

**Conclusion:** Based on both methods with the predefined criteria and weights, **DKI JAKARTA** ranks first as the most ideal province.

## 🛠️ Technologies Used

* **Python 3**
* **Google Colab**
* **Pandas:** For data manipulation and cleaning.
* **Numpy:** For numerical computations.
* **Matplotlib & Seaborn:** For data visualization (although not used for final output in this notebook).
