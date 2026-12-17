# Movie Box Office Analytics (2000–2024)

## Overview

Do highly rated movies necessarily perform better at the box office?

Using a dataset of 5,000 movies released between 2000 and 2024, this project explores the relationship between TMDb audience ratings and box office revenue, taking into account popularity, genre, release year, and sequel status.

## Methodology

- Exploratory data analysis and data preprocessing
- Simple and multiple linear regression (OLS)
- Genre-specific regression analysis
- Rule-based feature engineering for sequel identification
- Welch's t-test to compare sequel and non-sequel revenues
- Domestic vs. international box office analysis

## Key Findings

- Audience ratings were initially positively associated with box office revenue. However, this relationship became negative after controlling for popularity, genre, and release year.
- Adding sequel status to the regression model yielded an R-squared of 0.572.
- Sequels earned an average of $264 million worldwide, compared to $106 million for non-sequels.
- Among the 100 highest-grossing movies, 46% were sequels, compared to just 4% among the bottom 100.

## Limitations

The analysis does not establish causality and does not account for factors such as production budgets, marketing expenditure, and cast popularity. The rule-based approach to identifying sequels may also misclassify certain movies. Moreover, multiple genre assignments and the potential endogeneity of vote counts should be considered when interpreting the regression results.

## Tools

Python, Pandas, NumPy, Statsmodels, SciPy, Matplotlib, Seaborn
