# Data

This project uses the **Titanic passenger dataset** that is bundled with the Seaborn library.

## How the data is loaded

No file needs to be downloaded manually. The notebook loads it with one line:

```python
import seaborn as sns
df = sns.load_dataset("titanic")
```

The first time this runs, Seaborn downloads a small CSV file (internet connection required) and caches it in a
`seaborn-data` folder in your home directory. After that it loads from the cache. This is why the `data/` folder
contains no CSV file - and why `.gitignore` excludes `*.csv`.

## Dataset facts

| Item | Value |
|---|---|
| Rows (passengers) | 891 |
| Columns | 15 |
| Target variable | `survived` (0 = did not survive, 1 = survived) |
| Columns with missing values | `age` (177), `deck` (688), `embarked` (2), `embark_town` (2) |

## Column dictionary

| Column | Meaning |
|---|---|
| `survived` | 0 = did not survive, 1 = survived |
| `pclass` | Ticket class: 1 = First, 2 = Second, 3 = Third |
| `sex` | `male` or `female` |
| `age` | Age in years (fractions for infants) |
| `sibsp` | Number of siblings / spouses aboard |
| `parch` | Number of parents / children aboard |
| `fare` | Ticket price paid |
| `embarked` | Port of embarkation: C = Cherbourg, Q = Queenstown, S = Southampton |
| `class` | Ticket class as a label (First / Second / Third) |
| `who` | `man`, `woman` or `child` |
| `adult_male` | True if the passenger is an adult male |
| `deck` | Deck letter of the cabin |
| `embark_town` | Full name of the embarkation port |
| `alive` | `yes` / `no` (same information as `survived`) |
| `alone` | True if travelling without family |

## Note on the data

The data is historical and incomplete, and it contains no unique passenger identifier. See the cleaning section of the
notebook for how missing values and duplicate rows were handled and why.
