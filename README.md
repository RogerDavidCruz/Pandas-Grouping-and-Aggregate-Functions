# Guided Lab 386.4.6 – Pandas Grouping and Aggregate Functions

## Overview

This lab explores the Pandas `groupby()` function and demonstrates how to organize data into groups before applying aggregation functions. Using a student scores dataset, the lab covers grouping by one or multiple columns, selecting individual groups, calculating summary statistics, and performing multi-function aggregations.

## Objectives

* Understand the purpose of the `groupby()` function
* Group data using one or multiple columns
* Iterate through grouped data
* Retrieve individual groups
* Apply aggregate functions to grouped data
* Generate summary statistics for grouped datasets

## Technologies Used

* Python 3
* Pandas
* NumPy
* CSV Dataset (`student_scores.csv`)
* Google Colab / Jupyter Notebook

## Methods & Concepts

* `pd.read_csv()` – Load the dataset into a DataFrame
* `.shape` – Display the dataset dimensions
* `.describe()` – Generate descriptive statistics
* `.info()` – Display DataFrame information
* `.groupby()` – Split data into groups based on one or more columns
* `.groups` – View the groups created by `groupby()`
* `.get_group()` – Retrieve a specific group
* `.mean()` – Calculate group averages
* `.aggregate()` / `.agg()` – Apply one or multiple aggregation functions
* `.count()` – Count records within each group
* `.max()` – Find the maximum value for each group
* `.min()` – Find the minimum value for each group
* `for` loop – Iterate through grouped DataFrames

## Key Points

* `groupby()` works similarly to SQL's **GROUP BY** clause.
* Data is first **split into groups**, then aggregation functions are applied.
* Grouping can be performed using a single column or multiple columns.
* The `.groups` attribute displays the indexes that belong to each group.
* `get_group()` retrieves all rows belonging to one specific group.
* Multiple aggregation functions can be applied simultaneously using `.aggregate()`.
* Grouped data can be summarized using functions such as `mean`, `sum`, `count`, `min`, and `max`.

## Topics Covered

* Dataset exploration
* Grouping by a single column
* Grouping by multiple columns
* Viewing group members
* Iterating through grouped data
* Selecting individual groups
* Calculating grouped averages
* Applying multiple aggregate functions
* Counting records within groups
* Finding minimum and maximum values by group

## Dataset

The lab uses **student_scores.csv**, which contains student information including:

* Student ID
* First Name
* Last Name
* Birth Date
* Gender
* Class
* Subject
* Score

## Learning Outcome

By completing this lab, I gained hands-on experience organizing datasets with Pandas `groupby()`, applying aggregate functions to grouped data, analyzing summary statistics across categories, and performing grouped calculations similar to SQL's **GROUP BY** operations. These techniques are fundamental for exploratory data analysis, reporting, and real-world data engineering workflows.
