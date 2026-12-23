# COVID-19 Data Analysis

A beginner-friendly exploratory data analysis project using Python to examine a country-level COVID-19 dataset.

## Project overview

This project explores reported COVID-19 cases, deaths, recoveries, active cases, testing figures, and geographic differences across countries and regions. It uses **Pandas**, **Matplotlib**, and **Seaborn**.

**Important:** The supplied CSV contains 209 country/region records and represents a snapshot, not a daily time series. This project compares countries and regions; it does not analyze changes over time.

## Repository structure

```text
covid-19-data-analysis/
├── data/
│   └── worldometer_data.csv
├── notebooks/
│   └── COVID_19_Data_Analysis.ipynb
├── .gitignore
├── README.md
└── requirements.txt
```

## How to run

### Option 1: Google Colab
1. Download or clone this repository.
2. Open `notebooks/COVID_19_Data_Analysis.ipynb` in Google Colab.
3. If the relative data path does not resolve in Colab, upload `data/worldometer_data.csv` and update `DATA_PATH` in the data-loading cell to the uploaded file's path.

### Option 2: Run locally
1. Install Python 3.9 or later.
2. Open a terminal in the repository folder.
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Start Jupyter:

   ```bash
   jupyter notebook
   ```

5. Open `notebooks/COVID_19_Data_Analysis.ipynb` and run the cells from top to bottom.

## Analysis included

- Dataset inspection and missing-value assessment
- Data preparation and duplicate-row removal
- Top 10 countries by reported total cases
- Top 10 countries by reported total deaths
- Case distribution by WHO region
- Case distribution by continent
- Top 15 countries by active cases

## Dataset

File: `data/worldometer_data.csv`

The CSV has 209 rows and 16 columns, including country/region, continent, population, total cases, deaths, recoveries, active cases, testing metrics, and WHO region. Three daily-change fields (`NewCases`, `NewDeaths`, and `NewRecovered`) are excluded from the main analysis because they are almost entirely missing in this copy of the dataset.

**Source attribution:** Add the original dataset URL, publisher, and access date here before publishing if you can identify them from your course materials. Do not guess the source.

## Data quality and limitations

- Some columns contain substantial missing data.
- Missing values are not automatically replaced with zero; an unavailable value may not mean zero.
- Regional and country comparisons reflect the supplied snapshot and its reporting practices.
- The dataset is not suitable for time-series conclusions.

## Tools

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

## Author

Add your preferred public name and course details here if you want. Do **not** publish student registration numbers, university roll numbers, email addresses, or other private identifiers.
