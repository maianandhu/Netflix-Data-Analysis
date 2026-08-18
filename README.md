# 🎬 Netflix Data Analysis

Exploratory data analysis of a Netflix titles dataset (~15,500 movies & series) using **Python** and **pandas** — answering 17 real-world business questions about box-office hits, critically acclaimed titles, award-winners, runtimes, languages, directors, and more.

## 📊 About the Dataset

The dataset (`data/netflix_data.csv`) contains **15,483 titles** (6,883 movies and 2,344 series) with the following columns:

| Column | Description |
|---|---|
| `Title` | Name of the movie/series |
| `Genre` | Genre(s), comma-separated |
| `Languages` | Language(s) available |
| `Series or Movie` | Whether it's a `Movie` or `Series` |
| `Hidden Gem Score` | A proprietary "underrated gem" score |
| `Country Availability` | Countries where the title is available |
| `Runtime` | Runtime bucket (e.g. `< 30 minutes`, `1-2 hour`, `> 2 hrs`) |
| `Director` / `Writer` / `Actors` | Credited people |
| `View Rating` | Content rating (e.g. PG, R) |
| `IMDb Score` / `Rotten Tomatoes Score` / `Metacritic Score` | Critic/audience ratings |
| `Awards Nominated For` | Number of award nominations |
| `Boxoffice` | Box office gross (USD) |
| `Release Date` | Original release date |
| `Netflix Release Date` | Date added to Netflix |
| `Netflix Link` | Link to the title on Netflix |
| `IMDb Votes` | Number of IMDb votes |

## ❓ Questions Answered

The analysis notebook (`notebooks/Netflix_Data_Analysis.ipynb`) walks through 17 questions, including:

1. How many films are **Box-Office Hits** (grossed ≥ $2,000,000)?
2. How many movies are **critically acclaimed** (IMDb score ≥ 8)?
3. Which critically acclaimed movies were also box-office hits?
4. Which critically acclaimed movies received at least 5 award nominations?
5. Which critically acclaimed TV series are available in the United States?
6. Which films got 100+ IMDb votes but zero award nominations?
7. Which "popular" films (Netflix release within 2 years of original release) exist?
8. Which of those popular films are available in Canada?
9. Which movies have a runtime of at least 1 hour?
10. Which TV series were made in more than one language?
11. Which movies available in Japan span multiple genres?
12. Which films have a combined (Hidden Gem + IMDb) score of at least 15?
13. Which dramatic TV series came from Japan?
14. Which films were directed by someone whose name starts with "C"?
15. Which films were directed by Christopher Nolan?
16. Which films did Christopher Nolan both direct **and** write?
17. Which English-language movies have an IMDb score above 8.5?

## 🛠️ Tech Stack

- Python 3
- pandas
- Jupyter Notebook

## 📁 Project Structure

```
netflix-data-analysis/
├── data/
│   └── netflix_data.csv          # Raw dataset
├── notebooks/
│   └── Netflix_Data_Analysis.ipynb   # Main analysis notebook
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

## 🚀 Getting Started

1. Clone the repo:
   ```bash
   git clone https://github.com/<your-username>/netflix-data-analysis.git
   cd netflix-data-analysis
   ```

2. Create a virtual environment and install dependencies:
   ```bash
   python -m venv venv
   source venv/bin/activate   # on Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. Launch Jupyter and open the notebook:
   ```bash
   jupyter notebook notebooks/Netflix_Data_Analysis.ipynb
   ```

## 📈 Sample Insight

Out of 6,883 movies in the dataset, only a fraction are both critically acclaimed (IMDb ≥ 8) **and** box-office hits (≥ $2M gross) — the notebook quantifies exactly how rare that overlap is, along with 16 other cuts of the data.

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details. The dataset itself is used for educational/analytical purposes only.

## 🤝 Contributing

Issues and pull requests are welcome! If you spot a bug in the analysis or want to add a new question, feel free to open a PR.
