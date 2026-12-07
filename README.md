# Exploratory Data Analysis (EDA) on the Titanic Dataset

**InternCircle Project 01 | Data Science & AI**

A beginner-friendly, fully documented exploratory data analysis of the Titanic passenger dataset using
Python, Pandas, NumPy, Matplotlib and Seaborn.

## Project overview

The notebook loads 891 Titanic passenger records, checks data quality, cleans missing values (with a written reason for
every decision), and compares survival rates by **gender**, **passenger class** and **age group**. It saves five
charts, a written summary and a self-contained HTML report.

This is a pure data-analysis project: there is no website, web app or backend.

## Objectives

Answer three questions using calculated values from the data:

1. Did women survive more frequently than men?
2. Did passenger class influence survival rates?
3. Was passenger age related to survival?

## Dataset information

* Source: `sns.load_dataset("titanic")` (downloaded automatically by Seaborn the first time)
* 891 rows (passengers) and 15 columns; the target is `survived` (1 = survived)
* Missing values: `age` (177), `deck` (688), `embarked` (2)
* Full column dictionary: [`data/README.md`](data/README.md)

## Technologies used

| Tool | Purpose |
|---|---|
| Python 3.11 | Programming language |
| Pandas | Data cleaning, `groupby`, `agg`, `pd.cut`, `sort_values` |
| NumPy | Numerical operations |
| Matplotlib | Charts |
| Seaborn | Dataset, styling and the correlation heatmap |
| SciPy | Chi-square tests (is a difference likely to be chance?) |
| Jupyter Notebook + VS Code | Interactive development |

## Project folder structure

```
Titanic_EDA_Project/
|-- notebooks/
|   `-- Titanic_EDA_Analysis.ipynb     <- main analysis (run this)
|-- data/
|   `-- README.md                      <- dataset description
|-- outputs/
|   |-- visualizations/
|   |   |-- survival_distribution.png
|   |   |-- survival_by_gender.png
|   |   |-- survival_by_class.png
|   |   |-- survival_by_age.png
|   |   `-- correlation_heatmap.png
|   `-- reports/
|       |-- EDA_Report.html            <- full 12-section report (open in a browser)
|       `-- EDA_Summary.md             <- short written summary of the 3 findings
|-- requirements.txt
|-- README.md
`-- .gitignore
```

## Installation (Windows, VS Code)

1. Install **Python 3.11** from <https://www.python.org/downloads/> (tick **"Add python.exe to PATH"** in the installer) and **VS Code** from <https://code.visualstudio.com/>.
2. In VS Code, install the **Python** and **Jupyter** extensions (Extensions icon on the left, search, Install).
3. Open the project folder: **File > Open Folder...** and choose `Titanic_EDA_Project`.
4. Open a terminal: **Terminal > New Terminal**, then run:

```powershell
py -3.11 -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

If PowerShell refuses to activate the environment ("running scripts is disabled"), run
`Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once, then activate again.
The prompt should now start with `(.venv)`.

## How to run the notebook in VS Code

1. Open `notebooks/Titanic_EDA_Analysis.ipynb`.
2. Click **Select Kernel** (top right) > **Python Environments** > choose the `.venv` environment.
3. Click **Restart** and then **Run All** (top toolbar). The first run needs internet to download the dataset.
4. Wait for every cell to finish (this usually takes well under a minute). Each cell shows a green tick when done.
5. Check that the five PNG files appear in `outputs/visualizations/` and open `outputs/reports/EDA_Report.html` in a browser.

The last cells re-create the PNG graphs, `EDA_Summary.md` and `EDA_Report.html` every time you run the notebook.

## Analysis performed

* Loaded the data and inspected it with `head()`, `tail()`, `shape`, `info()`, `describe()` and `columns`
* Measured missing values (counts and percentages)
* Cleaned the data:
  * `age` filled with the median age of the same class and sex (177 values)
  * `deck` column dropped (77.2% missing)
  * `embarked` filled with the most frequent value, `S` (2 values)
  * 118 duplicate rows examined and **kept**: the data has no unique passenger ID, so identical rows are probably different people; removing them would change survival rates by at most 3.1 percentage points
* Fixed data types (categories for text columns, ordered `class`)
* Compared survival with `groupby()`, `agg()`, `sort_values()` and `pd.cut()` age bands
* Checked robustness (age results using only recorded ages) and ran chi-square tests
* Ran 20 automatic validation checks inside the notebook

## Key findings

| Question | Result |
|---|---|
| Overall | 342 of 891 passengers survived (**38.4%**) |
| 1. Women vs men | Women **74.2%** (233 of 314) vs men **18.9%** (109 of 577) |
| 2. Passenger class | First **63.0%**, Second **47.3%**, Third **24.2%** |
| 3. Age | Child (0-12) **58.0%**, Teen **42.9%**, Adult **36.0%**, Middle-aged **39.1%**, Senior **22.7%** |

* Sex showed the strongest link with survival (correlation +0.54), then class (-0.34), then age (-0.06).
* Women survived more often than men in every passenger class.
* Age matters mainly at the extremes (children highest, seniors lowest); small groups such as Seniors (n = 22) are less reliable.
* **Correlation is not causation.** This is observational data; the results show associations, not proof of why individuals survived.

## Visualisation previews

| | |
|---|---|
| ![Overall survival](outputs/visualizations/survival_distribution.png) | ![By gender](outputs/visualizations/survival_by_gender.png) |
| ![By class](outputs/visualizations/survival_by_class.png) | ![By age](outputs/visualizations/survival_by_age.png) |

![Correlation heatmap](outputs/visualizations/correlation_heatmap.png)

## Conclusion

Women, First-class passengers and children survived at much higher rates than men, Third-class passengers and seniors.
About 20% of ages were estimated from class and sex medians, so age results are somewhat less certain. A natural next
step would be a statistical model (such as logistic regression) that examines sex, class and age together.

## Limitations

* Ages for 19.9% of passengers were estimated, not observed.
* No unique passenger ID, so duplicate rows could not be confirmed as true duplicates.
* Results are associations in historical observational data.

---
*Project completed for InternCircle (Data Science & AI, Project 01).*
