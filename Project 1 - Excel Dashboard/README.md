# **Global Data Science Job Market & Salary Explorer**

## 1. **Project Overview**

The **Global Data Science Job Market & Salary Explorer** is an interactive Excel dashboard developed to analyse global data science job market trends using job posting data from January to November 2026.

The project explores salary distributions, job demand, geographical trends, employment types and recruitment platforms. Users can interact with the dashboard by selecting different **job titles** and **countries** to explore salary benchmarks and job market insights.

**Explore the interactive dashboard:**
[Download Excel Dashboard](https://github.com/NauyomaElizabeth/Excel-Insights-Lab/raw/refs/heads/main/Project%201%20-%20Excel%20Dashboard/Global%20Data%20Science%20Job%20Market%20&%20Salary%20Explorer.xlsx)

##### Dashboard Overview
![Dashboard Overview](Screenshots/1.%20Global%20Data%20Science%20Jobs%20Dashboard.gif)


## 2. **Project Objectives**

The project aims to:

- Analyse median annual salaries across different data science job titles.

- Explore geographical differences in salary distributions across countries.

- Examine job posting volumes across job titles and recruitment platforms.

- Compare salary benchmarks across different employment types.


## 3. **Dashboard Features**

The dashboard provides two interactive filters:

- **Job Title**: Filter results by specific data science roles.

- **Country**: Explore job market and salary information by country.

Key Performance Indicators (KPIs):

- **Median Salary**

- **Top Job Platform**

- **Job Count**

Visualisations:

- **Median salary comparisons across job titles.**

- **Geographical distribution of job opportunities.**

- **Salary comparisons across employment types.**


## 4. Data Analysis

The project involved the following analyses using Excel formulas and functions:

### 4.1 **Job Title Analysis**
Identifies the unique job titles in the dataset, and calculates the number of job postings and median salaries for each title.
- Formula and Functions used: `UNIQUE()` and `COUNTIF()`

```excel
=UNIQUE(Table1[job_title_short])
```

```excel
=COUNTIFS(Table1[job_title_short], B3)
```

##### Job Title and median Salary Analysis

![Job Title Analysis](Screenshots/2.%20Job%20Title%20and%20Median%20Salary%20Analysis.png)

##### Job Count Analysis

![Job Count Analysis](Screenshots/3.%20Job%20Title%20Count%20and%20Validation%20Analysis.png)


### 4.2 **Salary Analysis**
Calculates median annual salaries by job title, excluding zero values and applying the selected country and employment type filters.
- Formula and Functions used: `MEDIAN()`, `FILTER()`, `SEARCH()` and `ISNUMBER()`

```excel
=MEDIAN(FILTER(
Table1[salary_year_avg],
(Table1[job_title_short]=A3)*
(Table1[salary_year_avg]<>0)*
(Table1[job_country]=country)*
(ISNUMBER(SEARCH(type,Table1[job_schedule_type])))
)
)
```

##### Median Salary Analysis

![Median Salary Analysis](Screenshots/2.%20Job%20Title%20and%20Median%20Salary%20Analysis.png)


### 4.3 **Country Analysis**
Calculates median annual salaries across different countries for the selected job title and employment type.
- Formula and Functions used: `SORT()`, `UNIQUE()`, `MEDIAN()`, `FILTER()`, `SEARCH()` and `ISNUMBER()`

```excel
=SORT(UNIQUE(Data!K2:K31477))
```

```excel
=MEDIAN(
IF(
(Table1[job_country]=D3)*
(Table1[salary_year_avg] <>0)*
(Table1[job_title_short]=title)*
(ISNUMBER(SEARCH(type, Table1[job_schedule_type]))),
Table1[salary_year_avg]))
```

###### Country and Median Salary Analysis
![Country Median Salary Analysis](Screenshots/4.%20Country%20and%20Median%20Salary%20Analysis.gif)


### 4.4 **Platform Analysis**
Analyses job posting counts across recruitment platforms based on the selected job title, country and employment type.
- Formula and Functions used: `UNIQUE()` and `COUNTIFS()`

```excel
=UNIQUE(Table1[job_via])
```

```excel
=COUNTIFS(Table1[job_via],B2,
Table1[job_title_short],title,
Table1[job_country],country,
Table1[job_schedule_type],type)
```

##### Job Platform Analysis
![Job Platform Analysis](Screenshots/5.%20Job%20Platform%20Analysis.gif)


### 4.5 **Employment Type Analysis**
Calculates median annual salaries across different employment types for the selected job title and country.
- Formula and Functions used: `UNIQUE()`, `FILTER()`, `NOT()`, `ISNUMBER()`, `SEARCH()` and `MEDIAN()`

```excel
=UNIQUE(Table1[job_schedule_type])
```

```excel
=FILTER(B3#,NOT(ISNUMBER(SEARCH("and", B3#)))*(B3# <>0))
```

```excel
=MEDIAN(FILTER(
Table1[salary_year_avg],
(Table1[job_title_short]=title)*
(Table1[salary_year_avg]<>0)*
(Table1[job_country]=country)*
(ISNUMBER(SEARCH(D3,Table1[job_schedule_type])))
)
)
```

##### Employment Type and Median Salary Analysis
![Employment Type and Median Salary Analysis](Screenshots/6.%20Job%20Schedule%20Type%20and%20Median%20Salary%20Analysis.png)


## 5. **Skills Demonstrated**

- **Data Preparation:** Data cleaning, structuring and validation.
- **Data Analysis:** Statistical analysis, median calculations and conditional filtering.
- **Excel Functions:** UNIQUE, FILTER, SORT, NOT, SEARCH, ISNUMBER, IF statements, MEDIAN, COUNTIF and COUNTIFS.
- **Data Visualization:** Developing interactive dashboards using charts and Key Performance Indicators (KPIs).
- **Dashboard Development:** Creating dynamic reports using Data Validation and interactive filters.
- **Analytical Thinking:** Identifying patterns, interpreting results, and comparing salary and employment trends across countries and job categories.



