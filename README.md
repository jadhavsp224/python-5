# Academic Performance Analytics Dashboard

Coursework project that imports and cleans student marks and attendance, analyzes outcomes with NumPy and Pandas, and creates a visual dashboard with Matplotlib and Seaborn.

## Run

Install Python 3.10 or later, then from this folder:

```sh
python -m pip install -r requirements.txt
python src/build_dashboard.py
```

Open `dashboard/index.html` in a browser. The script also writes the cleaned dataset, JSON analysis results, charts, and reports. The included dashboard is built from fictional sample records.

## Project contents

- `data/raw_student_records.csv` is the intentionally messy source dataset.
- `data/cleaned_student_records.csv` is the normalized dataset after cleaning.
- `notebooks/numpy_analysis.ipynb` and `notebooks/pandas_analysis.ipynb` provide analysis notebooks.
- `src/analytics.py` cleans records and calculates statistics and insights.
- `src/build_dashboard.py` writes seven chart types and the HTML dashboard.
- `dashboard/` contains the ready-to-open dashboard and chart files.
- `reports/` contains the data cleaning, exploratory analysis, and visualization reports.
- `docs/` contains the technical guide, algorithms, flowcharts, dashboard guide, user manual, and future work.
- `presentation/` contains the final project presentation.

The sample uses a long-form table with one row per student, semester, and subject. See `docs/dataset_description.md` for fields and cleaning rules.

For a prebuilt SVG dashboard without installing extra packages, run python src/build_static_preview.py. To generate Matplotlib/Seaborn PNG charts and run the full analytics pipeline, install equirements.txt and run python src/build_dashboard.py.
