# Zomato Exploratory Data Analysis (EDA)

## Project Overview
This project performs Exploratory Data Analysis (EDA) on a Zomato restaurant dataset using Python. It explores restaurant categories, customer votes, ratings, online ordering, table booking, and approximate dining costs to identify patterns and insights.

## Objectives
- Understand the dataset structure and summary statistics.
- Clean and prepare data for analysis.
- Identify missing values and duplicate records.
- Analyze restaurant categories based on votes, ratings, and costs.
- Explore relationships between ratings, votes, and online ordering.

## Tools & Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Dataset Overview
- **Records:** 148
- **Columns:** 7
- **Data Type:** CSV

### Dataset Features
- Restaurant Name
- Online_Order
- Book_Table
- Rate
- Votes
- Approx_Cost (For Two People)
- Listed_In(Type)

## Data Cleaning
The following data preprocessing steps were performed:
- Converted restaurant ratings from text format (e.g., 4.1/5) into numeric values.
- Standardized column names to lowercase.
- Renamed the approximate cost column to `approx_cost`.
- Checked for missing values and duplicate records.
- Confirmed that the dataset contains no missing values or fully duplicated rows.

## Exploratory Data Analysis
The project explores the following 10 questions:

1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer votes?
5. What is the average rating for each restaurant type?
6. Which restaurant type is most common in the dataset?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Do restaurants offering online ordering have higher ratings?
10. Which restaurant types have more records without online ordering?

## Key Findings
- **Most Common Category:** Dining accounts for 110 records (74.3%).
- **Highest Customer Votes:** Dining received 20,363 votes.
- **Table Booking:** Only 8 restaurants (5.4%) offer table booking.
- **Most Voted Restaurant:** Empire Restaurant with 4,884 votes.
- **Rating & Votes:** Moderate positive correlation of approximately 0.49.
- **Highest Average Rating:** Other category with 3.91/5.
- **Overall Average Rating:** Approximately 3.63/5.
- **Highest Average Cost:** Buffet category at 671.43 for two people.
- **Online Ordering:** Restaurants offering online ordering have a higher average rating (3.86) compared to those without it (3.49).
- **Online Ordering by Category:** Dining has 77 records without online ordering.

## Conclusion
The analysis identifies Dining as the largest restaurant category with the highest total customer votes. Buffet restaurants have the highest average cost for two people, while the Other category has the highest average rating.

The analysis also shows that table booking is uncommon and that online ordering is associated with higher restaurant ratings in this dataset.

These findings represent only the 148 records analyzed and should not be generalized to all Zomato restaurants.

---
**Project:** Zomato Exploratory Data Analysis  
**Domain:** Data Analytics  
**Language:** Python
