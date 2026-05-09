# synent-task3-eda-monicaasarewaabotwe

**SYNET Tech Internship — Task 3: Exploratory Data Analysis (EDA)**
**Author:** Monica Asarewaa Botwe

---

## Problem Statement

Before building any model or drawing conclusions, it is essential to understand the structure and content of a dataset. This task performs Exploratory Data Analysis on the Netflix Titles dataset to understand the data distribution, identify patterns, and prepare categorical features for numerical analysis through encoding.

---

## Dataset Details

- **Dataset:** Netflix Titles (`netflix_titles.csv`)
- **Size:** 8807 rows × 12 columns
- **Features:**

| Column | Description | Type |
|---|---|---|
| show_id | Unique identifier for each title | object |
| type | Movie or TV Show | object |
| title | Title of the content | object |
| director | Director name | object |
| cast | Cast members | object |
| country | Country of production | object |
| date_added | Date added to Netflix | object |
| release_year | Year of original release | int |
| rating | Content rating (e.g., TV-MA, PG-13) | object |
| duration | Duration (minutes for movies, seasons for TV shows) | object |
| listed_in | Genre categories | object |
| description | Brief synopsis | object |

- **Missing values:** director (2634), cast (825), country (831), date_added (10), rating (4)
- **Content split:** ~70% Movies, ~30% TV Shows

---

## Approach

1. **Loaded the dataset** using `pandas`
2. **Inspected the data** — reviewed shape, column types, null counts, and summary statistics
3. **Encoded categorical columns** using `LabelEncoder` from scikit-learn:
   - Transformed: show_id, type, title, director, cast, country, date_added, rating, duration, listed_in, description
   - Added encoded versions as new columns (e.g., `type_encoded`, `rating_encoded`)
4. **Generated summary statistics** on both original and encoded columns
5. **Inspected the transformed DataFrame** to confirm encoding was applied correctly

---

## Results

- Dataset spans content from **1925 to 2021**, with most titles added between **2015–2021**
- **Movies dominate** the catalog (~70%) vs TV Shows (~30%)
- Label encoding successfully converted all 11 categorical columns to numeric equivalents
- The expanded dataset has **23 columns** (12 original + 11 encoded)
- The most common rating was **TV-MA**, indicating a majority of mature content on the platform

---

## Files

```
synent-task3-eda-monicaasarewaabotwe/
├── EDA.ipynb               # Jupyter notebook with EDA and encoding steps
├── netflix_titles.csv      # Dataset
└── README.md
```
