# Laptop Market Analysis Using Python Web Scraping
# Project Overview
This project focuses on analyzing laptop market trends by collecting product information from Flipkart using Python web scraping techniques.

The collected data is cleaned, transformed, and analyzed to understand laptop pricing, brand performance, hardware specifications, discounts, and customer ratings.

The main objective is to generate meaningful business insights that help understand customer preferences and laptop market trends.

# Project Objectives
Extract laptop product details from Flipkart.

Collect brand, processor, RAM, SSD, display, price, discount, and rating information.

Clean and preprocess the scraped dataset.

Perform feature engineering and Exploratory Data Analysis (EDA).

Compare laptop brands and hardware specifications.

Identify premium laptop trends and pricing patterns.

Generate business insights and recommendations.

# Technologies Used
Python

Jupyter Notebook

Requests

BeautifulSoup

Pandas

NumPy

Matplotlib

Seaborn

Regular Expressions (RE)

# Project Structure
Laptop-Market-Analysis/
│
├── Cleaned_Dataset.xls
├── Scraped_Dataset.xls
├── webscrap_Project_Laptop_Market_Analysis.ipynb
└── WebScraping_project_Laptop_Market_Analysis.pptx
# Project Workflow
1. Data Extraction
Used Python Requests and BeautifulSoup to collect product information from Flipkart.

The extracted attributes include:

Brand

Processor

RAM

SSD

Display

Price

Discount

Rating

2. Data Cleaning and Preprocessing
Removed missing values.

Extracted discount percentages using Regular Expressions.

Removed rupee symbols and commas from price values.

Converted price, discount, and rating columns into appropriate data types.

Prepared structured data for analysis.

3. Feature Engineering
Created additional features:

Discounted Values

Clean Price

Discount Amount

RAM Size

Premium Laptop Classification

Laptops priced at ₹75,000 or above were classified as premium laptops.

4. Exploratory Data Analysis (EDA)
Univariate Analysis

Laptop price distribution.

Discount distribution.

Customer rating distribution.

Bivariate Analysis

Processor-wise average price comparison.

RAM-wise average price comparison.

SSD-wise average price comparison.

Brand-wise average price comparison.

Brand-wise customer rating comparison.

Multivariate Analysis

Premium laptop price vs customer rating.

Brand-based comparison of premium laptops.

# Key Business Insights
The ₹50,000–₹90,000 price segment dominates the market.

HP has the highest number of laptop listings.

Intel Core Ultra 7 is the most common processor.

Higher RAM configurations generally have higher average prices.

Premium laptops represent a smaller market segment.

Samsung has the highest average customer rating.

Higher laptop prices do not necessarily guarantee higher customer ratings.

# Business Recommendations
Focus on mid-range laptops because of their strong market presence.

Offer more product variety in popular hardware configurations.

Focus on value and customer satisfaction rather than premium pricing alone.

Improve premium product offerings.

Use customer ratings to understand product performance.

# How to Run the Project
Clone or download this repository.

Install the required Python libraries:

pip install requests beautifulsoup4 pandas numpy matplotlib seaborn openpyxl
Open the Jupyter Notebook:

jupyter notebook
Run webscrap_Project_Laptop_Market_Analysis.ipynb.

Note: Flipkart may change its website structure or restrict automated requests. The scraping code may require updates, and the existing datasets can be used to explore the analysis.

# Learning Outcomes
Gained practical experience in web scraping.

Learned data cleaning and preprocessing using Pandas.

Improved feature engineering skills.

Practiced exploratory data analysis and visualization.

Developed the ability to convert data findings into business insights.

