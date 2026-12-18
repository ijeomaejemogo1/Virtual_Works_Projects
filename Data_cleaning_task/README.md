# Virtual Work Data Cleaning Task

## Project Overview

This project involved cleaning and preparing a raw e-commerce sales dataset using Microsoft Excel. The dataset contained inconsistent formatting, duplicate records, missing values, and variations in how certain information was recorded.

The aim was to improve the quality, consistency, and reliability of the data so it could be used for further analysis and reporting.

## Dataset Description

The dataset contained **1,251 records and 13 columns**, covering information such as:

* Order ID and order date
* Customer names
* City and state
* Product category and product name
* Quantity and unit price
* Discount
* Payment method
* Delivery status
* Customer rating

## Tools Used

* Microsoft Excel
* Excel functions: TRIM, PROPER, and IF
* Find and Replace
* Remove Duplicates
* Cell formatting and data validation checks

## Data Cleaning Process

The following cleaning activities were carried out:

1. **Formatting column headers:** Improved the appearance of column headings to make the dataset easier to read.

2. **Correcting data formats:** Applied appropriate formats to columns containing dates, numbers, percentages, and currency values.

3. **Removing duplicates:** Identified and removed 37 duplicate records, reducing the dataset from 1,251 to 1,214 records.

4. **Standardising dates:** Applied a consistent date format using the Indian date convention (DD/MM/YYYY).

5. **Cleaning customer names:** Used TRIM and PROPER to remove unnecessary spaces and standardise name capitalisation.

6. **Cleaning city and state columns:** Standardised text formatting and replaced missing entries with "Unknown".

7. **Standardising product categories:** Corrected inconsistent capitalisation and replaced the category name "Sport" with "Sports".

8. **Cleaning unit prices:** Standardised currency symbols and formatting.

9. **Handling discount values:** Used an IF function and a helper column to standardise discount values, replacing blank discount entries with 0%.

10. **Cleaning payment methods:** Standardised payment method entries and replaced missing values with "Not Specified".

11. **Handling missing ratings:** Left blank rating entries unchanged because a missing rating does not mean a customer gave a rating of zero.

## Project Structure

The workbook is organised into four worksheets:

* **Raw_data:** Original dataset before cleaning.
* **Cleaned_data:** Dataset after the cleaning activities.
* **Cleaning_log:** Documentation of the issues identified, actions taken, and reasons for each cleaning decision.
* **Validation:** Reference sheet containing the expected data types and validation rules for the dataset.

## Outcome

The cleaning process removed 37 exact duplicate records and improved the consistency of several columns, including customer names, locations, dates, categories, currency values, and payment methods.

The final cleaned dataset contains 1,214 records and is better structured for subsequent data analysis.

## Key Learning

This project improved my understanding of data cleaning in Excel, particularly identifying data quality issues, handling missing values, removing duplicates, standardising inconsistent entries, and documenting cleaning decisions.

It also reinforced the importance of checking data quality before proceeding with analysis, as inconsistencies in raw data can affect the accuracy of business insights.
