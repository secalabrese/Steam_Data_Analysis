# Analyzing Video Game Trends and Player Reception on Steam

## Project Overview

This collaborative data analytics project was completed for ISDA 111 at San José State University in Fall 2026.

Using Python and exploratory data analysis (EDA), we examined patterns in video game availability, release trends, pricing, and player reception across the Steam digital distribution platform.

The project involved data quality assessment, data preparation, statistical analysis, visualization, and interpretation of findings using a large real-world dataset.

## Dataset Overview

| Attribute | Details |
|---|---|
| Dataset | Steam Games Dataset 2025 |
| Version | March 2025 cleaned dataset |
| Total records | 89,618 |
| Original columns | 47 |
| Games with recorded reviews | 72,563 |
| Source | [Kaggle – Steam Games Dataset](https://www.kaggle.com/dsv/11017460) |

## Research Questions and Key Findings

| Research Question | Key Finding |
|---|---|
| Which genres are most common on Steam? | Indie was the most represented genre, with 63,189 games. |
| How have game releases changed over time? | Annual releases increased considerably, reaching more than 18,000 in 2024. |
| Is game price related to positive review percentages? | A correlation coefficient of 0.004 indicated almost no linear relationship. |
| Do free and paid games receive different positive review percentages? | Free games averaged 74.95%, while paid games averaged 75.44%. |
| Which genres receive the highest average positive review percentages? | Casual and Indie led the categories examined, averaging 76.27% and 76.11%, respectively. |

## Methodology

The analysis included:

- Dataset exploration and data quality assessment
- Identification of missing values and duplicate records
- Evaluation of inconsistencies in reported review counts
- Data cleaning and transformation
- Descriptive statistics
- Data grouping and aggregation
- Correlation analysis
- Comparative analysis
- Data visualization and interpretation

## Technologies and Tools

- Python
- pandas
- Matplotlib
- Jupyter Notebook
- Google Colab
- GitHub
- Microsoft Word
- Microsoft PowerPoint

## Repository Structure

| Directory | Contents |
|---|---|
| [data/](data/) | Dataset documentation and download instructions |
| [notebooks/](notebooks/) | Python notebooks containing data exploration, analysis, and visualizations |
| [reports/](reports/) | Final written research report |
| [presentation/](presentation/) | Final project presentation |

## Project Deliverables

- [Data Exploration Notebook](notebooks/01_data_exploration.ipynb)
- [Genres and Release Trends Notebook](notebooks/02_genres_and_release_trends.ipynb)
- [Price and Reviews Notebook](notebooks/03_price_reviews.ipynb)
- [Final Research Report](reports/)
- [Final Presentation](presentation/)

## Reproducing the Analysis

Dataset download and setup instructions are available in the [data folder](data/README.md).

The notebooks were developed collaboratively using Jupyter Notebook and Google Colab. Dataset file paths may require adjustment depending on the development environment.

The original dataset is not included in this repository due to its file size.

## Research Limitations

The dataset represents a snapshot of Steam through March 2025. The analysis accounts for the incomplete 2025 release year and excludes games without recorded reviews from review-based comparisons.

The findings are descriptive and do not establish causal relationships or statistical significance.

## Skills Demonstrated

- Python programming
- Data literacy and quality assessment
- Data cleaning and transformation
- Exploratory data analysis
- Statistical reasoning
- Data visualization
- Research methodology
- Technical documentation
- Collaborative project development
- Version control

## Contributors

- Sarah Calabrese
- Alondra Rodriguez

## Project Context

Completed as a collaborative academic project for ISDA 111 at San José State University, Fall 2026.

The original project deliverables are preserved as submitted. Repository documentation was subsequently expanded for portfolio presentation and accessibility.
