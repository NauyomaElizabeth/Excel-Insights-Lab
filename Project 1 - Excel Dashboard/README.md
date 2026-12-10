#**Global Data Science Job Market & Salary Explorer**

1. ##**Project Overview**

The **Global Data Science Job Market & Salary Explorer** is an interactive Excel dashboard developed to analyse global data science job market trends using job posting data from January to November 2026.

The project explores salary distributions, job demand, geographical trends, employment types and recruitment platforms. Users can interact with the dashboard by selecting different **job titles** and **countries** to explore salary benchmarks and job market insights.

![Dashboard Screenshot](


2. ##**Project Objectives**

The project aims to:

- Analyse median annual salaries across different data science job titles.

- Explore geographical differences in salary distributions across countries.

- Examine job posting volumes across job titles and recruitment platforms.

- Compare salary benchmarks across different employment types.

3. ##**Dashboard Features**

The dashboard provides three interactive filters:

- **Job Title**: Filter results by specific data science roles.

- **Country**: Explore job market and salary information by country.

- **Job Type**: Compare results across different employment types.

Key Performance Indicators (KPIs):

- **Median Salary**

- **Top Job Platform**

- **Job Count**

Visualisations:

- **Median salary comparisons across job titles.**

- **Geographical distribution of job opportunities.**

- **Salary comparisons across employment types.**

4. ##**Data Analysis**
## 4. Data Analysis

## 4. Data Analysis

The project involved the following analyses using Excel formulas and functions:

###**1. Job Title Analysis**
- Identified unique job titles and calculated job counts.
- Used `UNIQUE()` and `COUNTIF()`.

```excel
=UNIQUE(Table1[job_title_short])
```

###**2. Salary Analysis**
- Calculated median annual salaries by job title, excluding zero values and applying the selected country and employment type filters.
- Used `MEDIAN()` and `FILTER()`.

```excel
=MEDIAN(FILTER(Table1[salary_year_avg],
(Table1[job_title_short]=A3)*
(Table1[salary_year_avg]<>0)*
(Table1[job_country]=country)*
(ISNUMBER(SEARCH(type,Table1[job_schedule_type])))))
```

###**3. Country Analysis**
- Calculated median annual salaries across different countries.
- Used `MEDIAN()` and `FILTER()`.

```excel
=MEDIAN(FILTER(Table1[salary_year_avg],
(Table1[job_country]=A3)*
(Table1[salary_year_avg]<>0)*
(Table1[job_title_short]=title)*
(ISNUMBER(SEARCH(type,Table1[job_schedule_type])))))
```

###**4. Platform Analysis**
- Analysed job posting counts across recruitment platforms using multiple criteria.
- Used `COUNTIFS()`.

```excel
=COUNTIFS(Table1[job_via],B2,
Table1[job_title_short],title,
Table1[job_country],country,
Table1[job_schedule_type],type)
```

###**5. Employment Type Analysis**
- Calculated median annual salaries across different employment types.
- Used `MEDIAN()` and `FILTER()`.

```excel
=MEDIAN(FILTER(Table1[salary_year_avg],
(Table1[job_title_short]=title)*
(Table1[salary_year_avg]<>0)*
(Table1[job_country]=country)*
(ISNUMBER(SEARCH(D3,Table1[job_schedule_type])))))
```

5. ##**Skills Demonstrated**


- **Data Preparation:** Data cleaning, structuring and validation.
- **Data Analysis:** Statistical analysis, median calculations and conditional filtering.
- **Excel Functions:** UNIQUE, FILTER, MEDIAN, COUNTIF and COUNTIFS.
- **Data Visualization:** Developing interactive dashboards using charts and KPIs.
- **Dashboard Development:** Creating dynamic reports using Data Validation and interactive filters.
- **Analytical Thinking:** Identifying patterns and comparing salary and employment trends across countries and job categories.



