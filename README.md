# Medical Appointment No-Show — EDA (Week 3)

Portfolio-ready exploratory data analysis (EDA) project on the **No-Show Medical Appointments** dataset.  
This repository covers **data cleaning**, **feature engineering**, and **EDA visualizations** (Matplotlib + Seaborn), and produces an **ML-ready CSV** for future modeling.

## Project Structure

```
medical-no-show-analysis/
├── data/
│   └── raw/                      # original Kaggle CSV (optional to keep in repo)
├── clean/
│   └── medical_no_show_clean.csv  # cleaned dataset (generated)
├── final/
│   └── medical_no_show_ml_ready.csv
├── notebooks/
│   ├── week3_day13_data_cleaning.ipynb
│   ├── day14_visualization_matplotlib.ipynb
│   ├── day15_visualization_seaborn.ipynb
│   ├── day16_feature_selection.ipynb
│   └── week3_medical_no_show_eda.ipynb   # ⭐ final polished notebook
├── requirements.txt
└── README.md
```


## Setup

### 1) Create a virtual environment (recommended)
```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate
```

### 2) Install dependencies
```bash
pip install -r requirements.txt
```

### 3) Run notebooks
Open Jupyter and run notebooks in order:
1. `week3_day13_data_cleaning.ipynb`
2. `day14_visualization_matplotlib.ipynb`
3. `day15_visualization_seaborn.ipynb`
4. `day16_feature_selection.ipynb`
5. `week3_medical_no_show_eda.ipynb` (final)

## Key Outputs

- `clean/medical_no_show_clean.csv` — cleaned + engineered dataset
- `final/medical_no_show_ml_ready.csv` — selected features + target
- Final report notebook: `notebooks/week3_medical_no_show_eda.ipynb`

## Technologies Used

- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Author

Nicolas — Data Science / Machine Learning Engineer (portfolio project)
