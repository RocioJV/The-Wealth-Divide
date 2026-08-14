# The-Wealth-Divide

A data visualization project exploring global economic inequality and human development using the World Bank's World Development Indicators dataset.

## 1. Project Overview

This project analyzes the relationship between **GDP per capita and human development outcomes** across countries in 2022.

Using data from the **World Bank Group**, we explored patterns in economic inequality, health, education, environmental impact, and population through a combination of data cleaning, analysis, and visualization.

## 2. Project Goals

- Explore global economic inequality
- Analyze the relationship between GDP per capita and human development
- Identify geographic patterns in wealth and development
- Examine relationships between economic, health, education, and environmental indicators
- Communicate findings through static and interactive visualizations

## 3. Dataset

**Dataset:** World Development Indicators (WDI)  
**Source:** World Bank Group

The dataset contains **1,500+ indicators** covering **217 countries and territories**, including topics such as:

- Economy
- Health
- Education
- Environment
- Infrastructure

The original dataset contained **403,256 rows and 70 columns**. After filtering and cleaning, the final dataset contained **209 countries and 9 columns**.

## 4. Indicators

The analysis focused on:

- GDP per Capita
- Life Expectancy
- CO₂ Emissions per Capita
- Secondary School Enrollment
- Population

## 5. Visualizations

### Choropleth Map

**Question:** Where does economic inequality exist geographically?

The choropleth map visualizes GDP per capita across countries. The visualization highlights a noticeable wealth divide, with North America, Western Europe, and Australia among the wealthiest regions and a significant contrast with Sub-Saharan Africa.

### Bubble Map

**Question:** How does wealth correlate with life expectancy?

- Bubble size represents population
- Color represents life expectancy
- Green represents higher life expectancy
- Yellow represents lower life expectancy

India and China have the largest populations but fall within the middle range for life expectancy, while smaller European countries tend to have some of the highest life expectancy values.

### Violin Plot

**Question:** Which income groups are most affected?

A log scale was used to better display variation in GDP per capita.

Key findings:

- High-income countries have the widest spread, ranging from approximately $15K to over $100K
- Lower-income countries are more tightly clustered
- Upper-middle-income countries show substantial diversity within the group.

### Histogram / Density Plot

**Question:** Which regions are most affected by economic inequality?

Most countries are concentrated toward the lower end of the GDP distribution. North America has a prominent peak around $100K, while flatter distributions indicate greater variation within a region.

The visualization also demonstrates that geographic region alone does not determine economic inequality.

### Interactive Choropleth Map

An interactive map allows users to select between four indicators:

- GDP per capita
- Life expectancy
- CO₂ emissions
- Secondary school enrollment

Each indicator uses its own color scale, allowing users to explore global differences across multiple dimensions of development.

### Interactive Correlation Heatmap

The heatmap explores relationships between the five indicators.

| Indicator Pair | Correlation |
|---|---:|
| Life Expectancy & Secondary Enrollment | 0.61 |
| GDP & Life Expectancy | 0.57 |
| GDP & Secondary Enrollment | 0.50 |
| GDP & CO₂ Emissions | 0.35 |
| Population & Other Indicators | ~0.00 |

## 6. Key Insights

- **Life expectancy and secondary school enrollment** had the strongest relationship, with a correlation of **0.61**.
- GDP per capita and life expectancy showed a moderate positive relationship (**0.57**), suggesting wealthier countries tend to have longer life expectancy.
- GDP and secondary school enrollment had a correlation of **0.50**.
- GDP and CO₂ emissions had a weaker positive relationship (**0.35**).
- Population had correlations close to zero across the indicators, suggesting country size alone does not strongly determine these development outcomes.

## Tools & Technologies

- Python
- Pandas
- Data Visualization
- Statistical Analysis
- Interactive Visualization
- World Bank Open Data

## Contributors

- Matthew Yuen
- Rosie Vasquez

## Data Source

The dataset used in this project was obtained from Kaggle:

**World Development Indicators**  
[World Development Indicators — Kaggle](https://www.kaggle.com/datasets/theworldbank/world-development-indicators)

The dataset is provided by the **World Bank** and contains global development data covering economic, social, health, education, and environmental indicators.

> Dataset source: [The World Bank — World Development Indicators on Kaggle](https://www.kaggle.com/datasets/theworldbank/world-development-indicators)

### Files used
Although the original dataset contains multiple files, this project only uses the following two files:
- `WDICountry.csv`
- `WDICsv.csv`

You do **not** need any of the other files from the Kaggle dataset to run this project.

### Running the Jupyter Notebook

1. Download the **World Development Indicators** dataset from Kaggle:
   
   https://www.kaggle.com/datasets/theworldbank/world-development-indicators

2. Place the following two files in the **same folder as the Jupyter Notebook**:

```text
Project/
├── Project2_MapAggregation.ipynb
├── WDICountry.csv
└── WDICsv.csv

## Requirements
To run this project, you will need:
- Python 3
- Jupyter Notebook or JupyterLab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly

## How to run
1. Download the dataset

2. add the required files
- `WDICountry.csv`
- `WDICsv.csv`

3. open the file using Jupyter Notebook, JupyterLab, VS Code, or another compatible environment.

4. Run the notebook cells from top to bottom. 





