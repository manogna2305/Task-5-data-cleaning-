# Task 5: Exploratory Data Analysis (EDA) – Titanic Dataset

## Internship task
**Program:** Data Analyst Internship  
**Task:** Task 5 – Exploratory Data Analysis (EDA)  
**Objective:** Extract insights using visual and statistical exploration.

## Project description
This project explores the Titanic passenger dataset using Python. It demonstrates how to inspect data, summarize numerical and categorical columns, check missing values, perform basic cleaning, and visualize patterns related to passenger survival.

## Tools and libraries
- Python 3
- Jupyter Notebook
- Pandas
- Matplotlib
- Seaborn

## Project files
```text
Titanic-EDA/
│
├── Titanic_EDA.ipynb       # Complete EDA notebook with code, charts, observations and conclusion
├── README.md               # Project documentation
├── requirements.txt        # Required Python libraries
├── .gitignore              # Files Git should ignore
└── data/
    └── (titanic.csv is downloaded here when the notebook runs)
```

## Dataset
The project uses the public Titanic dataset from the `seaborn-data` GitHub repository:

https://github.com/mwaskom/seaborn-data/blob/master/titanic.csv

The notebook downloads the CSV automatically the first time it runs. An internet connection is required for the initial download. The downloaded file is saved as `data/titanic.csv`.

## How to run the project
1. Download or clone this GitHub repository.
2. Install Python 3.
3. Open a terminal in the project folder.
4. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

5. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

6. Open `Titanic_EDA.ipynb`.
7. Select **Run → Run All Cells**.

You can also open the notebook in Google Colab by uploading `Titanic_EDA.ipynb`.

## Analysis performed
1. Loaded and inspected the Titanic dataset.
2. Checked dataset dimensions, column information, and descriptive statistics.
3. Checked missing values and duplicate rows.
4. Filled missing age values with the median and missing embarkation values with the mode.
5. Performed univariate analysis using histograms and count plots.
6. Used boxplots to inspect distributions and possible outliers.
7. Compared survival rates by sex and passenger class.
8. Used a correlation heatmap to inspect numerical relationships.
9. Used a pairplot to visualize pairwise relationships.
10. Summarized findings and answered the internship interview questions.

## Expected learning outcomes
- Understand the basic steps of EDA.
- Use Pandas for data inspection and summary statistics.
- Create visualizations using Matplotlib and Seaborn.
- Identify missing values, distributions, possible outliers, and relationships.
- Communicate findings using charts and observations.

## Conclusion
This project demonstrates a beginner-level EDA workflow on the Titanic dataset. The notebook contains the calculations and visualizations needed to examine passenger survival patterns. The exact numerical findings are generated when the notebook is run against the dataset.

## Author
Data Analyst Internship – Task 5 submission.
