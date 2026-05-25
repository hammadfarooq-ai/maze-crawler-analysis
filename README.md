# 🎮 Maze Crawler — Data Science Analysis

> **Complete end-to-end data science pipeline for the Kaggle Game Arena: Maze Crawler Episodes dataset.**  
> EDA · Feature Engineering · Statistical Testing · ML Win Prediction · Clustering · Time Series

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Kaggle](https://img.shields.io/badge/Dataset-Kaggle-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/kaggle/maze-crawler-episodes-2026-05-24/code)
[![License](https://img.shields.io/badge/License-CC0%201.0-lightgrey)](https://creativecommons.org/publicdomain/zero/1.0/)
[![Stars](https://img.shields.io/github/stars/yourusername/maze-crawler-analysis?style=social)](https://github.com/yourusername/maze-crawler-analysis)

---

## 📖 About the Game

**Maze Crawler** is a Kaggle Game Arena simulation — a two-player fog-of-war strategy game where agents navigate an infinite northward-scrolling maze. Each agent builds and commands robots (Scouts, Workers, Miners) to explore, collect energy from crystals and mining nodes, and outlast their opponent before the maze scrolls them out.

| Parameter | Value |
|-----------|-------|
| Grid Size | 20 × 20 |
| Max Steps | 501 |
| Scroll Speed | Ramps from interval 10 → 2 over 450 steps |
| Robot Types | Scout · Worker · Miner · Factory |

---

## 📦 Dataset

- **Source:** [Kaggle — Maze Crawler Episodes 2026-05-24](https://www.kaggle.com/datasets/kaggle/maze-crawler-episodes-2026-05-24/code)
- **Format:** JSON episode replays (one file per game)
- **Size:** ~6.63 GB · 2,336 files
- **License:** CC0 Public Domain
- **Episode ID range:** 77539982 – 77540890+

Each JSON file contains the full game replay including configuration, step-by-step observations, agent actions, rewards, and metadata.

---

## 🗂️ Project Structure

```
maze-crawler-analysis/
│
├── maze_crawler_analysis.ipynb   # Main analysis notebook (15 sections)
├── README.md                     # This file
├── requirements.txt              # Python dependencies
│
├── data/                         # Place downloaded JSON files here
│   └── *.json
│
└── outputs/                      # Auto-generated plots
    ├── distributions.png
    ├── outcomes.png
    ├── reward_scatter.png
    ├── episode_length.png
    ├── team_performance.png
    ├── correlation_heatmap.png
    ├── engineered_features.png
    ├── ml_evaluation.png
    ├── feature_importance.png
    ├── cluster_selection.png
    ├── clustering.png
    ├── time_series.png
    └── dashboard.png
```

---

## 🔬 Analysis Sections

| # | Section | Highlights |
|---|---------|------------|
| 1 | **Setup & Imports** | All dependencies loaded and configured |
| 2 | **Load & Parse Data** | JSON episode parser; auto-generates synthetic demo data if files are absent |
| 3 | **Exploratory Data Analysis** | Distributions, missing values, dtypes, summary stats |
| 4 | **Configuration Analysis** | Identifies which game parameters vary across episodes |
| 5 | **Game Outcomes & Rewards** | Win/loss/draw rates, reward histograms, agent scatter plots |
| 6 | **Episode Length Analysis** | Step distributions, completion ratios, correlation with outcomes |
| 7 | **Agent Performance** | Team leaderboard, win rates, average reward by team |
| 8 | **Correlation Heatmap** | Feature-to-feature correlation matrix |
| 9 | **Feature Engineering** | 10 derived features (reward per step, resource richness, game intensity…) |
| 10 | **Statistical Testing** | Mann-Whitney U · KS Test · T-Test · Chi-Square (first-mover advantage) |
| 11 | **ML — Win Prediction** | Logistic Regression · Random Forest · Gradient Boosting with ROC & AUC |
| 12 | **Clustering** | K-Means elbow + silhouette selection, PCA visualization, cluster profiles |
| 13 | **Time Series Analysis** | Rolling reward trends and win-rate drift over episode history |
| 14 | **Dashboard** | Full summary visualization combining all key charts in one figure |
| 15 | **Summary & Insights** | Printed report of all findings, model scores, and top predictive features |

---

## 📊 Key Findings

- **First-mover analysis:** Chi-Square test checks whether Agent 0 (first player) has a statistically significant win rate advantage.
- **Top predictive features:** Episode length, absolute reward difference, and resource density are the strongest win predictors.
- **Strategy clusters:** K-Means identifies distinct episode archetypes (dominant wins, close games, early exits) via PCA.
- **Best ML model:** Random Forest / Gradient Boosting consistently outperform Logistic Regression on AUC.

---

## 🚀 Quick Start

### 1. Clone the repo

```bash
git clone https://github.com/yourusername/maze-crawler-analysis.git
cd maze-crawler-analysis
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Download the dataset

Download from [Kaggle](https://www.kaggle.com/datasets/kaggle/maze-crawler-episodes-2026-05-24/code) and place the JSON files in the `data/` folder.

> **No data?** No problem — the notebook auto-generates synthetic episodes so you can explore all sections immediately.

### 4. Run on Kaggle (recommended for full dataset)

```python
# In Cell 2 of the notebook, set:
DATA_DIR = Path('/kaggle/input/maze-crawler-episodes-2026-05-24')
```

### 5. Launch notebook

```bash
jupyter notebook maze_crawler_analysis.ipynb
```

---

## 🛠️ Requirements

```
numpy>=1.24
pandas>=2.0
matplotlib>=3.7
seaborn>=0.12
scikit-learn>=1.3
scipy>=1.11
jupyter>=1.0
```

Install all at once:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn scipy jupyter
```

---

## 🏗️ Recommended Repo Names

Pick one that fits your style:

| Name | Vibe |
|------|------|
| `maze-crawler-analysis` | Clean, descriptive ✅ |
| `kaggle-maze-crawler-ds` | Kaggle-branded |
| `maze-crawler-episode-insights` | Research-y |
| `crawl-and-conquer-analysis` | Fun, game-themed 🎮 |
| `fog-of-war-data-science` | Poetic, memorable |

**My top pick → `maze-crawler-analysis`** — professional, searchable, and instantly clear.

---

## 📄 License

Dataset: [CC0 Public Domain](https://creativecommons.org/publicdomain/zero/1.0/) via Kaggle  
Code: [MIT License](LICENSE)

---

## 🙌 Acknowledgements

- [Kaggle Game Arena](https://www.kaggle.com/competitions) for hosting the simulation
- [Kaggle Dataset](https://www.kaggle.com/datasets/kaggle/maze-crawler-episodes-2026-05-24/code) contributors
- Open-source Python ecosystem: NumPy, Pandas, scikit-learn, Matplotlib, Seaborn

---

<p align="center">Made with ❤️ and lots of ☕ | Star ⭐ if you found this useful!</p>
