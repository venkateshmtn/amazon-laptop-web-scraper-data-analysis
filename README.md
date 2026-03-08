# Amazon Laptop Web Scraper & Data Analysis

## Project Overview

This project demonstrates an end-to-end **Data Analyst workflow** using Python.
The project focuses on collecting laptop data from Amazon through web scraping, cleaning the dataset, and performing exploratory data analysis to gain insights into laptop ratings and listings.

## Objectives

* Scrape laptop data from Amazon
* Clean and preprocess the dataset
* Perform exploratory data analysis (EDA)
* Visualize insights using charts

## Tools & Technologies

* Python
* Pandas
* BeautifulSoup
* Requests
* Matplotlib
* Seaborn
* Jupyter Notebook

## Project Workflow

### 1. Web Scraping

Laptop product information was collected using Python libraries:

* BeautifulSoup
* Requests

The scraper extracts key information such as:

* Product Name
* Price
* Rating
* Number of Reviews

### 2. Data Cleaning

Data cleaning was performed using **Pandas**:

* Removed unwanted characters
* Handled missing values
* Converted columns to proper data types
* Extracted numeric values from rating column

### 3. Exploratory Data Analysis

EDA was conducted to understand patterns in the dataset:

* Ratings distribution
* Correlation between variables
* Product review patterns

### 4. Data Visualization

Charts were created using:

* Matplotlib
* Seaborn

Example visualization:

* Laptop ratings distribution

## Project Structure

amazon-laptop-web-scraper-data-analysis
│
├── amazon_web_scraper.ipynb
├── amazon_laptop_cleaned_data.csv
└── README.md

## Key Insights

* Most laptops on Amazon have ratings between **4.0 and 4.5**
* Highly rated laptops tend to receive more customer reviews
* The dataset reveals trends in laptop ratings across listings

## Dataset

The cleaned dataset used for analysis is included in this repository.

## Author

**Venkatesh Metan**

## Future Improvements

* Automate scraping for multiple pages
* Add price analysis
* Build an interactive dashboard using Power BI or Tableau
