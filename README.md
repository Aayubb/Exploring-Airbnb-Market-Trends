![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![VSCode](https://img.shields.io/badge/VSCode-Editor-007ACC?logo=visualstudiocode&logoColor=white)
![DataCamp](https://img.shields.io/badge/DataCamp-Project-03EF62?logo=datacamp&logoColor=white)

#  New York Airbnb Short-Term Rental Market Analysis

A data analysis project exploring the short-term rental landscape in New York City using Airbnb listing data. This project was completed as part of a DataCamp course on data analysis with Python.

---

##  Project Overview

As a consultant for a real estate start-up, this analysis investigates the short-term rental market in New York City to provide actionable insights — with a specific focus on **private room listings**.

The analysis answers key business questions:
- What is the **date range** of available reviews?
- How many listings are classified as **private rooms**?
- What is the **average listing price** across the dataset?

---

##  Dataset

The dataset is composed of three files:

| File | Description |
|------|-------------|
| `airbnb_price.csv` | Listing prices and location data |
| `file2` | Additional listing details |
| `file3` | Review and metadata information |

---

##  Key Findings

| Variable | Description |
|----------|-------------|
| `first_reviewed` | Date of the earliest review in the dataset |
| `last_reviewed` | Date of the most recent review in the dataset |
| `nb_private_rooms` | Number of listings classified as private rooms |
| `avg_price` | Average listing price (rounded to 2 decimal places) |

All four variables are combined into a summary DataFrame called `new_df`.

---

##  Tech Stack

- **Python 3**
- **pandas** — data loading, merging, and manipulation
- **numpy** — numerical computations
- **Jupyter Notebook** — interactive analysis environment

---

##  Getting Started

### Prerequisites

```bash
pip install pandas numpy jupyter
```

### Run the Analysis

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/nyc-airbnb-analysis.git
   cd nyc-airbnb-analysis
   ```

2. Place the dataset files in the `/data` directory.

3. Launch the notebook:
   ```bash
   jupyter notebook Airbnb trends analysis.ipynb
   ```

---

##  Project Structure

```
nyc-airbnb-analysis/
│
├── airbnb_price.csv
├── airbnb_last_review.tsv
└── airbnb_room_type.xlsx
├── Airbnb trends analysis.ipynb       # Main analysis notebook
├── README.md            # Project documentation

```

---

##  Output

The final output is a single-row summary DataFrame (`new_df`) with the following columns:

```
| first_reviewed | last_reviewed | nb_private_rooms | avg_price |
```

---

##  Course Context

This project was completed as part of the **DataCamp** data analysis curriculum. It demonstrates skills in:
- Data importing and merging from multiple sources
- Data cleaning and type conversion
- Exploratory data analysis (EDA)
- Summarising insights into structured outputs

---

##  License

This project is for educational purposes only. Airbnb data used is sourced for academic analysis.
