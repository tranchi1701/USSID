# USSID Project Proposal

---
## TABLE OF CONTENT
- **[Team Info](#i.-team-info)**
- **[Project Repo](#ii.-project-repo)**
- **[Project Description](#iii.-project-description)**
- **[Dataset](#iv.-dataset)**
- **[Project Details](#v.-project-details)**
- **[References](#vi.-references)**
---

## I. Team Info: 
1. Chi Vuong (temporary leader, as when I start the project I couldn't contact the other member).
- Phone number: 325-895-6997
- Email: cvuong@angelo.edu / tranchi1701@gmail.com (primary mail)
2. Alejandro Zuniga
- Phone number: 325-205-9145
- Email: azuniga24@angelo.edu

## II. Project Repo: 
GitHub repo address: https://github.com/tranchi1701/USSID/ 

## III. Project Description: 

This project aims to develop a relational database to organize, manage, and analyze socioeconomic inequality across the United States. Using publicly available datasets from the U.S. Census Bureau and Data.gov, the database will integrate information on household income, income distribution, poverty, education, employment, and geographic characteristics.

The primary objective is to examine how income inequality varies across geographic areas, demographic groups, and time periods. The project will use the Gini coefficient, income percentile ratios, and mean–median income differences to measure inequality. Statistical techniques such as group-by aggregation, interquartile range (IQR) analysis, correlation, and time-series analysis will be applied to identify patterns and relationships among socioeconomic indicators.

From a database management perspective, the project will focus on designing a normalized relational schema that connects geographic locations, demographic categories, reporting periods, socioeconomic indicators, and statistical observations. The database will also preserve relevant metadata, including data sources and margins of error where available, to support data reliability and consistency.

Ultimately, the project seeks to establish a structured and reusable database that supports efficient SQL queries, comparative socioeconomic analysis, and data visualization. It will demonstrate how relational database design and statistical analysis can be combined to investigate socioeconomic disparities in the United States.

## IV. Dataset: 
### 1. **Source 1 - Scholarly Article**

Spielman, S. E., Folch, D., & Nagle, N. (2014). Patterns and causes of uncertainty in the American Community Survey. *Applied Geography, 46*, 147–157. https://doi.org/10.1016/j.apgeog.2013.11.002

This scholarly article investigates the causes and geographic patterns of statistical uncertainty in American Community Survey estimates. Its findings suggest that socioeconomic observations should not be stored or interpreted without considering their statistical reliability. For the proposed database, this research supports maintaining margins of error and measurement information associated with statistical observations.

### 2. **Source 2 - Authoritative Government Source**

U.S. Census Bureau. (n.d.). *Research and methodology.* https://www.census.gov/programs-surveys/acs/methodology.html

This governmental resource provides information about American Community Survey methodology, statistical quality, and data collection. It helps establish the importance of maintaining consistent indicator definitions, reporting periods, and source documentation. These considerations directly influence the proposed database's information-management requirements.

- Name: [State of California - Income Inequality](https://catalog.data.gov/dataset/income-inequality?from_hint=eyJxIjoiaW5lcXVhbGl0eSIsInNvcnQiOiJyZWxldmFuY2UifQ%3D%3D)
- URL: https://catalog.data.gov/dataset/income-inequality?from_hint=eyJxIjoiaW5lcXVhbGl0eSIsInNvcnQiOiJyZWxldmFuY2UifQ%3D%3D
- Schema: An Excel file with 4788 instances, 23 attributes. Among that, 3 attributes are all the same for 4788 instances, and 1 is all blank. These attributes cover California income inequality.
- Potential challenges:
  * At the start, I have no idea what this dataset is about (my current understanding about this is that they use an attribute called "Gini index," where 0.0 implies perfect equality, where everybody shares the same income, and 1.0 implies perfect inequality, where some households get income and some get absolutely none - but I still don't know how this index works) 
  * Too many blank cells - this dataset needs to be worked out on whether they are inapplicable or unknown 
  * Almost all are from the same race-eth-co and race-et-name: two attributes that do nothing apart from just being there to give contexts. 
  * The data table is quite old - there's an attribute in there stating this set came from 26.3.2014. 
- Method:
  * Group by and aggregation: to compare counties or regions 
  *  IQR and boxplots: Identify unusually unequal locations 
  * Regression analysis: to quantify the income–inequality relationship (this might be somewhat optional)


### 3. **Source 3 - Dataset 2**

Name: (table 2) Households by Total Money Income, Race, and Hispanic Origin of Householder: 1967 to 2025

URL: https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fwww2.census.gov%2Fprograms-surveys%2Fdemo%2Ftables%2Fp60%2F289%2Ftable2.xlsx&wdOrigin=BROWSELINK

Schema: Well-documented Excel table, from the Census Bureau, and can be downloaded as CSV, with 497 instances with some mixed rows for titles and 16 attributes regarding origin/ethnicity of records, as well as being aggregated.

Potential challenge:

Not come from data.gov but from the Census Bureau --> may need to validate source of data?
Need to be reformatted, as there are legends and annotations everywhere in the original data file.
This is a sub-table in a series of 12 tables --> need to take a look at other tables for a good view of context.
Methods:

Mean–median gap analysis:  Examine income distribution skewness and whether the mean increasingly exceeds the median.
Correlation analysis: As stated, this is a part of a series of 12 tables. A correlation analysis can help us have an insightful view of the data given.


### 4. **Source 4 - Dataset 3**

Name: (table 6) Selected Measures of Household Income Dispersion: 1967 to 2025

URL: https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fwww2.census.gov%2Fprograms-surveys%2Fdemo%2Ftables%2Fp60%2F289%2Ftable6.xlsx&wdOrigin=BROWSELINK

Schema: this well-documented Excel table is from the Census Bureau, can be downloaded as CSV, and consists of 60 instances being recorded as years from 1967 to 2025. The attributes are mainly record name (year), Gini index, and aggregated data.

Potential challenge: Come from the same source as dataset 2 --> several challenges as aforementioned

Methods:

Time-series analysis: Determine how income inequality has changed over time using the Gini coefficient.
Percentile ratio analysis: Compare high-income and low-income households using P90/P10, P90/P50, and P50/P10 ratios.
Correlation analysis: Investigate relationships between the Gini coefficient, percentile ratios, and mean–median income gap (between table 2 and this table 6).

### 5. **Source 5 - Dataset 4**

U.S. Census Bureau. (2024). *ACS 5-year data profiles* [Data set]. https://api.census.gov/data/2024/acs/acs5/profile.html

This dataset provides socioeconomic information across U.S. geographic areas, including income, employment, education, and poverty indicators. It will serve as the principal data source for populating the proposed database. Its geographic identifiers, indicator variables, and statistical estimates will inform the design of the database's major data areas and relationships.

## V. Project Details:

The project will use four socioeconomic datasets to investigate income inequality across geographic areas, demographic groups, and time periods in the United States. The datasets will be cleaned, standardized, and integrated where their geographic identifiers, reporting periods, and statistical definitions are compatible. The analysis will focus on the relationship between income levels and inequality, the identification of socioeconomic patterns, and changes in income distribution over time.

The following learning tasks are proposed:

1. **Exploratory Data Analysis (EDA) and Statistical Analysis:** Use descriptive statistics, including mean, median, standard deviation, interquartile range (IQR), and boxplots, to examine income distributions and identify unusually high or low inequality across geographic areas and demographic groups.

2. **Regression Analysis (Prediction):** Apply linear regression to investigate whether socioeconomic indicators, such as median household income, poverty rates, educational attainment, and employment levels, can predict the Gini coefficient of a geographic area. Evaluate the model using R² and prediction errors.

3. **Classification:** Categorize geographic areas into low, moderate, and high income-inequality groups based on defined Gini coefficient thresholds. Train a classification model, such as a decision tree, to predict these categories using available socioeconomic indicators.

4. **Clustering (Unsupervised Learning):** Apply K-means clustering to group geographic areas with similar socioeconomic characteristics, including household income, poverty rates, educational attainment, and inequality levels. Examine whether higher-income areas consistently belong to lower-inequality clusters.

5. **Time-Series Analysis:** Analyze changes in the national Gini coefficient and income percentile ratios from 1967 to 2025 using Census Bureau Table 6. Identify long-term trends, periods of increasing or decreasing inequality, and potential changes in the rate of inequality growth.

6. **Correlation Analysis:** Calculate correlation coefficients between income inequality and socioeconomic indicators. Where compatible data are available, examine relationships among the Gini coefficient, median household income, mean–median income gap, poverty rates, and income percentile ratios.

7. **Comparative Analysis:** Compare income inequality across California counties, other U.S. geographic areas, and demographic groups. Use group-by operations and aggregation to investigate whether areas with higher household incomes necessarily experience lower income inequality.

The California Income Inequality dataset will primarily support geographic comparisons and exploratory analysis. Census Bureau Tables 2 and 6 will support historical income distribution analysis, while the ACS 5-year Data Profiles will provide additional socioeconomic variables for regression, classification, clustering, and geographic comparisons.

The results will be presented through statistical summaries, visualizations, and predictive models. These tasks will help evaluate the project's central hypothesis that higher-income geographic areas do not necessarily experience lower income inequality and that income inequality may have increased over time despite economic development.

The proposed tasks may be revised according to data availability, compatibility, and the machine learning techniques introduced in subsequent course assignments.

## VI. References:

Spielman, S. E., Folch, D., & Nagle, N. (2014). Patterns and causes of uncertainty in the American Community Survey. Applied Geography, 46, 147–157. [https://doi.org/10.1016/j.apgeog.2013.11.002](https://doi.org/10.1016/j.apgeog.2013.11.002?utm_source=chatgpt.com)

State of California. (n.d.). Income inequality [Data set]. Data.gov. [https://catalog.data.gov/dataset/income-inequality](https://catalog.data.gov/dataset/income-inequality?utm_source=chatgpt.com)

U.S. Census Bureau. (n.d.). Research and methodology. [https://www.census.gov/programs-surveys/acs/methodology.html](https://www.census.gov/programs-surveys/acs/methodology.html?utm_source=chatgpt.com)

U.S. Census Bureau. (2024). ACS 5-year data profiles [Data set]. [https://api.census.gov/data/2024/acs/acs5/profile.html](https://api.census.gov/data/2024/acs/acs5/profile.html?utm_source=chatgpt.com)

U.S. Census Bureau. (2026a). Households by total money income, race, and Hispanic origin of householder: 1967 to 2025 [Data set]. [https://www2.census.gov/programs-surveys/demo/tables/p60/289/table2.xlsx](https://www2.census.gov/programs-surveys/demo/tables/p60/289/table2.xlsx?utm_source=chatgpt.com)

U.S. Census Bureau. (2026b). Selected measures of household income dispersion: 1967 to 2025 [Data set]. [https://www2.census.gov/programs-surveys/demo/tables/p60/289/table6.xlsx](https://www2.census.gov/programs-surveys/demo/tables/p60/289/table6.xlsx?utm_source=chatgpt.com)
