# Steam Games Dataset

This folder contains information about the dataset used for our ISDA 111 Steam Games Data Analysis final project at San José State University.

## Dataset Source

**Dataset:** Steam Games Dataset 2025

**Source:** [Kaggle – Steam Games Dataset](https://www.kaggle.com/dsv/11017460)

This project used the March 2025 cleaned dataset, which contains 89,618 records and 47 original columns.

## Dataset Description

The dataset contains information about video games available on the Steam platform, including:

- Game titles and release dates
- Prices and discounts
- Game genres and categories
- Positive and negative player reviews
- Estimated ownership and player activity
- Supported operating systems

## Data Preparation

Although the dataset had already undergone cleaning by its creator, our team performed additional data-quality checks and preparation using Python and pandas.

These included:

- Checking for duplicate records
- Identifying missing and invalid values
- Converting release dates to datetime format
- Creating additional columns for analysis
- Evaluating inconsistencies in reported review counts
- Preparing data for statistical analysis and visualizations

## Download Instructions

The CSV files are not included in this repository due to their size.

To reproduce the analysis:

1. Download the Steam Games Dataset 2025 from Kaggle.
2. Extract the ZIP file.
3. Locate `games_march2025_cleaned.csv`.
4. Place the CSV file inside the local `data/` folder.

### Jupyter Notebook

The local dataset can be accessed using the following relative file path:

`../data/games_march2025_cleaned.csv`

### Google Colab

Upload the CSV file to the Colab session or connect to Google Drive. Adjust the dataset path in the notebook as necessary.

The notebooks retain their original development environment configurations.

## Data Integrity

The original CSV file remained unchanged. All cleaning, transformations, and analysis were performed in Python to preserve the source data and support reproducibility.
