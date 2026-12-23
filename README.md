# Square One – Task 1: Chess Player Elo Prediction

**Candidate:** Chaitanya Mittal  
**Institute:** Indian Institute of Technology Guwahati  
**Branch:** B.Tech – Data Science and Artificial Intelligence  
**Roll Number:** 260150019

## Project Overview

This project was developed as part of the IITG.ai Square One recruitment challenge (Task 1).

The objective is to predict the Elo ratings of both White and Black players using chess game metadata and move sequences.

The solution combines exploratory data analysis, data cleaning, chess-specific feature engineering and supervised machine learning.

## Approach

### 1. Exploratory Data Analysis
- Analysed dataset structure, data types and missing values.
- Identified disguised missing values and inconsistent categorical formats.
- Investigated duplicate game records and rating distributions.
- Studied relationships between player ratings, game length, results and time controls.

### 2. Data Cleaning
- Standardised game results and time-control formats.
- Reconstructed game lengths from UCI move sequences.
- Sanitised invalid and provisional Elo ratings.
- Deduplicated records using `game_id`, retaining useful information from repeated records.

### 3. Feature Engineering

Used the `python-chess` library to extract features from UCI move sequences, including:

- Total moves and game length.
- Captures and checks by each player.
- Castling and pawn promotions.
- Individual piece movement statistics.
- Opening, middlegame and endgame activity.
- Captured pieces and remaining material.
- Material balance between White and Black.
- First six individual moves as opening-sequence features.

Also incorporated game result and time-control information using One-Hot Encoding.

### 4. Machine Learning

Trained two separate Random Forest regression models:

- White Elo prediction model.
- Black Elo prediction model.

The final model configuration was:

| Parameter | Value |
|---|---:|
| Number of trees | 150 |
| Maximum depth | 22 |
| Minimum samples per leaf | 30 |
| Maximum features | 0.8 |
| Random state | 42 |

An 80:20 training-validation split was used, with a fixed random seed. Mean Absolute Error (MAE) was used to evaluate model performance.

## Model Performance

Validation results for the selected configuration:

| Metric | White | Black |
|---|---:|---:|
| Validation MAE | 203.63 | 205.05 |

The public Kaggle leaderboard score obtained by the final submission was **227.07141 MAE**.

## Repository Structure

```text
your-github-username-square-one/
│
├── task1/
│   ├── submission.csv
│   ├── solution.ipynb
│   └── requirements.txt
│
└── README.md
```

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- python-chess
- Jupyter Notebook

## Reproducibility

The complete workflow, including EDA, data cleaning, feature engineering, model validation, model training and submission generation, is documented in `task1/solution.ipynb`.

The solution uses the datasets provided for the recruitment challenge and does not rely on external chess-game or player-rating lookups.

## Submission

The final predictions are available in `task1/submission.csv`, following the required submission format of two Elo predictions per test game.

**Task:** Square One – Task 1  
**Organised by:** IITG.ai