# 🗳️ Tamil Nadu Assembly Election 2026 — Data Analysis & Power BI Dashboard

An end-to-end data analytics project on the **Tamil Nadu Legislative Assembly Election 2026** results. Covers raw data ingestion, data cleaning & feature engineering, exploratory data analysis (EDA) with Python visualizations, and an interactive Power BI dashboard.

---

## 📁 Project Structure

```
├── eci_results_tamilnadu_2026.csv           # Raw election results data
├── cleaned_eci_results_tamilnadu_2026.csv   # Cleaned & feature-engineered dataset
├── winners_summary.csv                      # Constituency-wise winner summary
├── data_cleaning.ipynb                      # Data cleaning & preprocessing notebook
├── EDA.ipynb                                # Exploratory Data Analysis notebook
└── EDA2.pbix                                # Power BI interactive dashboard
```

---

## 📊 Dataset Overview

| Attribute | Details |
|-----------|---------|
| **Source** | Election Commission of India (ECI) |
| **Election** | Tamil Nadu Legislative Assembly Election 2026 |
| **Total Records** | 4,257 rows |
| **Constituencies** | 234 |
| **Total Candidates** | 3,871 (excluding NOTA) |
| **Parties Contested** | 104 |

### Columns in Cleaned Dataset
`Code`, `Constituency`, `Candidate`, `Party`, `EVM Votes`, `Postal Votes`, `Total Votes`, `% Votes`, `Round`, `Last Updated Time`, `Last Updated Date`, `Winner`, `Winning Party`, `Winner Votes`, `IS_WINNER`, `Rank`

---

## 🏆 Key Results

| Party | Seats Won |
|-------|-----------|
| **Tamilaga Vettri Kazhagam (TVK)** | **107** |
| DMK | 60 |
| AIADMK | 47 |
| INC | 5 |
| Pattali Makkal Katchi (PMK) | 4 |
| Others | 11 |

**Biggest Victory Margin:** Madavaram — 98,110 votes
**Closest Race:** Thiruvidaimarudur — won by just 30 votes

---

## 🔧 Data Cleaning Steps (`data_cleaning.ipynb`)

- Loaded raw ECI CSV and checked for null values
- Parsed and standardized `Last Updated Date` to datetime format
- Stripped and title-cased party names; applied manual party name mapping for consistency
- Filtered out NOTA rows for winner calculation
- Identified winners per constituency using `groupby + idxmax` on Total Votes
- Merged winner info back into the main dataframe
- Engineered new columns:
  - `IS_WINNER` — Boolean flag for the winning candidate
  - `Rank` — Candidate rank within each constituency by votes
  - `Vote Margin` — Winner votes minus runner-up votes
  - `Win Percentage(%)` — Party's share of total seats won
  - `Seats Won` — Aggregated seats per party
- Exported `cleaned_eci_results_tamilnadu_2026.csv` and `winners_summary.csv`

---

## 📈 EDA Highlights (`EDA.ipynb`)

Charts and analyses performed:

- **Bar Chart** — Winner votes by each party (`matplotlib`)
- **Catplot** — Winner votes distribution per party (`seaborn`)
- **Total Votes Bar** — Aggregate votes received by each winning party
- **Pie Chart** — Party-wise win percentage share

---

## 📊 Power BI Dashboard (`EDA2.pbix`)

Interactive dashboard built on the cleaned datasets featuring:

- Party-wise seat distribution visuals
- Constituency-level winner cards
- Vote margin leaderboard
- EVM vs Postal vote breakdown

> Open with **Power BI Desktop** (free download from [Microsoft](https://powerbi.microsoft.com/desktop/))

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python (pandas, numpy) | Data cleaning & feature engineering |
| Matplotlib & Seaborn | Data visualization |
| Jupyter Notebook | Interactive analysis |
| Power BI Desktop | BI dashboard |

---

## 🚀 Getting Started

```bash
# Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# Launch notebooks in order
jupyter notebook data_cleaning.ipynb
jupyter notebook EDA.ipynb
```

Then open `EDA2.pbix` in Power BI Desktop.

---

## 👤 Author

**Rizwan** — Data Science Undergraduate | Aspiring Data Scientist

## 📄 License

For educational and portfolio purposes only. Election data sourced from the public domain via ECI.
