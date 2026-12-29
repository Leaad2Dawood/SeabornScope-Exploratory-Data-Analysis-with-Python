# Python Data Visualization & EDA with Seaborn

A practical Jupyter Notebook for learning exploratory data analysis (EDA) and statistical data visualization in Python using **Seaborn**, with **Pandas**, **NumPy** and **Matplotlib**.

> This is a learning and practice project. It focuses on exploring and visualizing data. It does not include a machine learning model.

## Overview

The notebook shows how different Seaborn plots help answer common EDA questions: how variables relate, how categories compare, how values are distributed, where unusual values may sit, and which numeric variables are correlated.

## Datasets

Built-in Seaborn datasets, loaded with `sns.load_dataset()`:

- **Tips**: restaurant bills, tips, day, sex and smoker status (used most)
- **Iris**: flower measurements by species (pair plot, cluster map)
- **Penguins**: loaded in the notebook

## Topics Covered

| Section | Techniques |
|---|---|
| Relational plots | Scatter plot, line plot, `hue` for sex and smoker status, correlation of total bill vs tip |
| Categorical plots | Bar, count, box, violin, strip and swarm plots |
| Distribution plots | Histogram, KDE, rug plot, histogram + KDE, comparison by category |
| Regression and mixed plots | `regplot()`, `lmplot()` |
| Joint and multivariable plots | `jointplot()` (scatter, hex, KDE, hist), `pairplot()` |
| Matrix and grid plots | Correlation matrix, heatmap, cluster map |
| Styling | Seaborn styles, color palettes, plot titles |

## Sample Visualizations

Add your images to an `images/` folder, then use:

```markdown
![Box vs swarm plot](images/box_vs_swarm.png)
![Pair plot](images/pair_plot.png)
![Correlation heatmap](images/correlation_heatmap.png)
![Joint plot](images/joint_plot.png)
```

## Tools Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Getting Started

1. Clone the Repository
 ```bash
git clone https://github.com/Leaad2Dawood/SeabornScope-Exploratory-Data-Analysis-with-Python.git
cd SeabornScope-Exploratory-Data-Analysis-with-Python
 ```
2. Install the dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Launch Jupyter and open the notebook:
   ```bash
   jupyter notebook Seaborn.ipynb
   ```

`sns.load_dataset()` downloads the datasets, so an internet connection is needed the first time you run the notebook.

## Key Takeaways

- A box plot summarizes a distribution, while a swarm plot shows every observation.
- A correlation value is easier to interpret next to its scatter plot.
- Pair plots and heatmaps help identify which variables to examine first.

## Notes

This notebook is for learning and practice. Visual patterns are starting points for questions, not conclusions.

## Author

**Muhammad Dawood**
Learning toward Data Analytics, Data Science and Machine Learning.
[LinkedIn](https://www.linkedin.com/in/<your-profile>)
