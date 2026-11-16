# Steam Games Dataset

This folder contains information about the dataset used for our ISDA 111 Steam Games Data Analysis final project.

## Dataset Source

**Dataset:** Steam Games Dataset 2025  
**Source:** [Kaggle – Steam Games Dataset](https://www.kaggle.com/dsv/11017460)

We are using the March 2025 cleaned dataset, which contains 89,618 records and 47 original columns.

## Dataset Description

The dataset contains information about video games available on the Steam platform, including:

- Game titles and release dates
- Prices and discounts
- Game genres and categories
- Positive and negative player reviews
- Estimated ownership and player activity
- Supported operating systems

## Data Preparation

Although the dataset has already undergone cleaning by its creator, our team will perform additional data-quality checks and preparation using Python and pandas.

These include:

- Checking for duplicate records
- Identifying missing and invalid values
- Converting release dates to datetime format
- Creating additional columns for analysis
- Preparing data for statistical analysis and visualizations

## Download Instructions

The CSV files are not uploaded to GitHub because of their size.

Each group member must:

1. Download the Steam Games Dataset 2025 from Kaggle.
2. Extract the ZIP file.
3. Locate `games_march2025_cleaned.csv`.
4. Place the CSV file inside the local `data` folder.

The Jupyter notebooks will access the dataset using the relative file path:

`../data/games_march2025_cleaned.csv`

Both group members should maintain the same folder structure to ensure the notebooks run correctly.

## Data Integrity

The original CSV file will remain unchanged. All cleaning, transformations, and analysis will be performed in Python to ensure the process is reproducible.
