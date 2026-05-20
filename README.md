# Data Cleaning and Preparation using Python & Pandas

## Project Overview

This project focuses on cleaning and preparing a retail sales dataset using Python and the Pandas library in a Jupyter Notebook environment.

The objective of the project is to perform essential data preprocessing tasks such as:

* Handling missing values
* Removing duplicate rows
* Converting data types
* Preparing the dataset for further analysis

The cleaned dataset is exported as a new CSV file for future analytics and visualization tasks.

---

## Tools & Technologies Used

* Python
* Pandas
* Jupyter Notebook / Google Colab
* CSV File Handling

---

## Dataset Used

Global Superstore Dataset

The dataset contains:

* Order Information
* Customer Details
* Product Categories
* Shipping Information
* Regional Data
* Sales Transactions

---

## Project Workflow

### 1. Importing Libraries

* Imported the Pandas library for data manipulation and analysis.

### 2. Loading Dataset

* Loaded the dataset into a Pandas DataFrame using:

  * `pd.read_csv()`
  * `pd.read_excel()`

### 3. Data Exploration

* Viewed dataset structure using:

  * `head()`
  * `info()`
  * `describe()`

### 4. Handling Missing Values

* Identified missing values using:

  * `isnull().sum()`
* Filled or handled missing entries appropriately.

### 5. Removing Duplicate Rows

* Checked duplicate rows using:

  * `duplicated().sum()`
* Removed duplicates using:

  * `drop_duplicates()`

### 6. Data Type Conversion

* Converted date columns into proper datetime format using:

  * `pd.to_datetime()`

### 7. Exporting Cleaned Data

* Exported the cleaned dataset into a new CSV file using:

  * `to_csv()`

---

## Key Learning Outcomes

This project helped in understanding:

* Data preprocessing techniques
* Data cleaning workflow
* Handling real-world datasets
* Working with Pandas DataFrames
* Data quality improvement techniques

---

## Files Included

* `Global_Superstore.csv` → Original dataset
* `Cleaned_Global_Superstore.csv` → Cleaned dataset
* `Data_Cleaning_Project.ipynb` → Jupyter Notebook containing complete code
* `README.md` → Project documentation

---

## Skills Demonstrated

* Python Programming
* Pandas Library
* Data Cleaning
* Data Preparation
* Handling Missing Values
* Duplicate Removal
* Data Type Conversion
* CSV Exporting

---

## Future Improvements

Possible future enhancements:

* Outlier Detection
* Data Visualization
* Exploratory Data Analysis (EDA)
* Feature Engineering

---

## Author

Your Name

LinkedIn: Add your LinkedIn profile link
GitHub: Add your GitHub profile link
