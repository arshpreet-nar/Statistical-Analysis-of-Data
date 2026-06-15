# Students Performance Statistical Analysis

Author: Arshpreet Singh

This project performs exploratory data analysis and statistical testing on the
`StudentsPerformance.csv` dataset. The analysis studies student exam scores in
math, reading, and writing, and compares performance across demographic and
preparation-related groups.

## Project Files

| File | Description |
| --- | --- |
| `StudentsPerformance.csv` | Source dataset with 1,000 student records and 8 variables. |
| `students_performance_analysis.ipynb` | Jupyter Notebook containing the analysis workflow, visualizations, and outputs. |
| `correlation_heatmap.png` | Correlation heatmap for math, reading, and writing scores. |
| `score_distributions.png` | Distribution plots for the three exam score variables. |
| `group_comparisons.png` | Group comparison plots for selected categorical variables. |
| `Arshpreet_Singh_Statistical_Analysis_Report.docx` | Final Word report containing the full written analysis. |

## Dataset Description

The dataset contains 1,000 rows and 8 columns.

| Column | Type | Description |
| --- | --- | --- |
| `gender` | Categorical | Student gender: male or female. |
| `race/ethnicity` | Categorical | Student group category from group A to group E. |
| `parental level of education` | Categorical | Highest education level of the student's parents. |
| `lunch` | Categorical | Lunch status: standard or free/reduced. |
| `test preparation course` | Categorical | Whether the student completed a test preparation course. |
| `math score` | Numeric | Math exam score from 0 to 100. |
| `reading score` | Numeric | Reading exam score from 0 to 100. |
| `writing score` | Numeric | Writing exam score from 0 to 100. |

## Objectives

- Summarize the dataset structure and key variables.
- Analyze distributions of math, reading, and writing scores.
- Measure correlations among the three academic score variables.
- Compare performance across gender, lunch type, and test preparation groups.
- Apply statistical testing to identify significant group differences.
- Present educational insights, limitations, and future scope.

## Tools and Technologies

- Python
- pandas
- scipy
- matplotlib
- seaborn
- Jupyter Notebook
- Microsoft Word / DOCX report output

## Key Results

### Descriptive Statistics

| Statistic | Math | Reading | Writing |
| --- | ---: | ---: | ---: |
| Mean | 66.09 | 69.17 | 68.05 |
| Median | 66.00 | 70.00 | 69.00 |
| Standard Deviation | 15.16 | 14.60 | 15.20 |

### Correlation Analysis

- Math and reading scores are positively correlated.
- Math and writing scores are positively correlated.
- Reading and writing scores show the strongest relationship, with a correlation of approximately 0.955.

### Group Comparison Findings

- Students who completed the test preparation course scored higher on average in all three subjects.
- Students with standard lunch status scored higher on average than students with free/reduced lunch status.
- Male students scored higher on average in math.
- Female students scored higher on average in reading and writing.

### Statistical Testing

Independent-sample t-tests were used to compare gender groups and test
preparation groups. The results show statistically significant differences at
the 0.05 significance level for math, reading, and writing scores.

## Report Sections

The final report includes:

- Abstract
- Keywords
- Introduction
- Problem Statement
- Objectives
- Dataset Description
- Tools and Technologies
- Methodology
- Correlation Heatmap Analysis
- Distribution Analysis
- Group Comparison Analysis
- Statistical Testing
- Results
- Educational Impact
- Limitations
- Future Scope
- Conclusion
- References

## How to Run

Install the required Python packages:

```bash
pip install pandas scipy matplotlib seaborn jupyter
```

Launch the notebook:

```bash
jupyter notebook students_performance_analysis.ipynb
```

## Conclusion

The analysis shows that student performance is strongly connected across
subjects, especially reading and writing. Test preparation completion is linked
with higher scores in all subjects, while gender and lunch category comparisons
also reveal meaningful performance differences. These findings can support
data-informed educational planning and targeted academic support.
