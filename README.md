\# Patient Health Records: Data Cleaning \& Preprocessing Pipeline



An end-to-end data preprocessing project in Python. It takes a synthetic patient health dataset containing \*\*missing values\*\* and \*\*outliers\*\*, cleans it using multiple techniques, compares the results, and delivers a \*\*machine learning-ready dataset\*\* with a profiling summary.



\---



\## Project Overview



Real-world healthcare data is rarely clean. This project shows a complete cleaning workflow:



1\. \*\*Handle missing values\*\* with six imputation strategies and compare them.

2\. \*\*Detect and treat outliers\*\* with four methods and compare dataset quality before vs after.

3\. \*\*Produce a final clean, ML-ready dataset\*\* with a profiling summary and a short report.



\## Dataset



`patient\_health\_records.csv` is a synthetic dataset of \*\*1,000 patients\*\*, with missing values and outliers added on purpose.



| Column | Type | Description | Issues added |

|---|---|---|---|

| `patient\_id` | String | Unique patient identifier | None |

| `age` | Integer | Age in years | Missing (5%) |

| `gender` | Categorical | Male / Female | Missing (4%) |

| `region` | Categorical | North / South / East / West | Missing (5%) |

| `bmi` | Float | Body Mass Index | Missing (6%) + outliers |

| `blood\_pressure` | Float | Systolic blood pressure (mmHg) | Outliers |

| `cholesterol` | Float | Cholesterol (mg/dL) | Missing (7%) + outliers |

| `glucose` | Float | Fasting glucose (mg/dL) | Missing (6%) + outliers |

| `disease\_risk` | Binary | Target: 0 = Low Risk, 1 = High Risk | None |



\## Techniques Used



\*\*Missing value imputation\*\*

\- Simple Imputer, numerical (mean / median)

\- Simple Imputer, categorical (most frequent)

\- Most Frequent imputation

\- Missing Indicator + Random Sample imputation

\- KNN Imputer

\- MICE (Iterative Imputer)



\*\*Outlier handling\*\*

\- Z-score method (cholesterol, glucose)

\- IQR method (BMI)

\- Percentile capping (1st and 99th percentile)

\- Winsorization (5% on each side)



\## Repository Structure



```

.

├── patient\_health\_records.csv           # Raw dataset (missing values + outliers)

├── PartA\_Simple.py                      # Missing value analysis and imputation

├── PartA\_Missing\_Values.py              # Detailed version of Part A (plots + accuracy test)

├── PartB\_Simple.py                      # Outlier detection and treatment

├── PartC\_Simple.py                      # Final dataset checks + brief report

├── PartD\_Simple.py                      # ML-ready dataset + profiling summary

├── patient\_health\_records\_imputed.csv   # Output of Part A

├── patient\_health\_records\_clean.csv     # Output of Part B (final cleaned dataset)

├── patient\_health\_records\_ml\_ready.csv  # Output of Part D (encoded, model-ready)

├── final\_report.txt                     # Brief report (Part C)

├── profiling\_summary.txt                # Dataset profile (Part D)

└── requirements.txt

```



\## Getting Started



\*\*Requirements:\*\* Python 3.9+



```bash

git clone https://github.com/ravindra-data/healthcare-data-preprocessing-pipeline.git

cd healthcare-data-preprocessing-pipeline

pip install -r requirements.txt

```



\*\*Run the pipeline in order:\*\*



```bash

python PartA\_Simple.py   # 1. Impute missing values

python PartB\_Simple.py   # 2. Handle outliers

python PartC\_Simple.py   # 3. Verify final dataset + report

python PartD\_Simple.py   # 4. ML-ready dataset + profiling

```



Each script reads the output of the previous one, so run them in this order.



\## Key Results



| Metric | Result |

|---|---|

| Missing values | 330 → \*\*0\*\* |

| Outliers (IQR check) | bmi 25 → 0, blood\_pressure 21 → 0, cholesterol 22 → 0, glucose 23 → 0 |

| Rows kept | 1,000 of 1,000 (Winsorization keeps every row) |

| Target balance | 57% Low Risk / 43% High Risk |



\*\*Imputation comparison\*\* (error when hiding 10% of known BMI values, lower is better):



| Method | RMSE |

|---|---|

| Mean | 4.86 |

| Median | 4.86 |

| MICE | 4.87 |

| KNN | 5.72 |

| Random Sample | 7.37 |



\*\*Outlier method comparison:\*\*



| Method | Rows after treatment |

|---|---|

| Z-score (removal) | 965 |

| IQR (removal) | 975 |

| Percentile capping | 1,000 |

| Winsorization | 1,000 |



\## Key Takeaways



\- Mean, Median and MICE performed equally well on BMI here. This is because BMI was generated independently of the other columns in this synthetic data. MICE is still preferred on real data with correlated features.

\- Removal methods (Z-score, IQR) lose patients, while capping methods (Percentile, Winsorization) keep all rows.

\- Winsorization removed all extreme values but also changes some normal tail values. Percentile capping at 1% and 99% changes fewer values but leaves some extreme ones.

\- Missing-indicator columns (`\*\_missing`) are kept so a model can learn from the missingness itself.



\## Tech Stack



Python, Pandas, NumPy, scikit-learn, SciPy, Matplotlib



\## Note



The dataset is \*\*synthetic\*\* and made for learning. It does not contain real patient information and should not be used for medical decisions.



\## License



MIT (add a `LICENSE` file to the repository).

