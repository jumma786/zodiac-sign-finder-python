# Wikipedia Largest US Companies Web Scraper
## Project Overview

This project uses Python to scrape data from a Wikipedia page that lists the largest companies in the United States by revenue. The program extracts key business information such as company rank, name, industry, revenue, revenue growth, and headquarters location.

The extracted data is processed and stored in a structured format using pandas, making it easy to analyze or export for further data analysis tasks.

## Problem Statement

Many useful datasets are available on websites but are often presented in HTML tables rather than structured data files. Extracting this information manually is inefficient.

This project demonstrates how to automate data extraction using web scraping techniques in Python to collect structured business data directly from a webpage.

## Technologies Used

Python

requests library

beautifulsoup4 library

pandas

These tools are commonly used for web scraping and data processing in data analysis projects.

## How the Project Works

Send an HTTP request to the Wikipedia webpage.

Retrieve the page HTML content.

Parse the HTML using BeautifulSoup.

Locate the table containing company revenue data.

Extract required fields:

Rank

Company Name

Industry

Revenue

Revenue Growth

Headquarters

Store the extracted data into a Pandas DataFrame.

Export the cleaned data into a CSV file for further analysis.

## Example Output
Rank	Company	Industry	Revenue	Revenue Growth	Headquarters
1	Walmart	Retail	$680B	5.1%	Bentonville, Arkansas
2	Amazon	Retail & Cloud Computing	$637B	11%	Seattle, Washington
3	UnitedHealth Group	Healthcare	$400B	7.7%	Minnesota
How to Run the Project
Step 1 — Install Dependencies
pip install requests
pip install beautifulsoup4
pip install pandas
Step 2 — Run the Python Script
python web_scrap.py

The script will extract the company data and display it in the console.

## Project Structure
wikipedia-company-web-scraper
│
├── web_scrap.py
├── companies_data.csv
├── requirements.txt
└── README.md

## Skills Demonstrated

This project demonstrates several important data analysis skills:

Python programming

Web scraping

HTML parsing

Data extraction

Data cleaning

Data storage using Pandas

Automation of repetitive tasks

### Why This Project Is Useful

Web scraping is a powerful skill used by data analysts and data scientists to collect data from websites when APIs or downloadable datasets are not available.

This project demonstrates how Python can be used to automate data collection and transform unstructured web data into structured datasets suitable for analysis.

## Future Improvements

Possible improvements for this project include:

exporting data to Excel

adding data visualization

scraping multiple pages

automating periodic data updates

building a dashboard using Power BI or Python

### Author

Jumma Mohammad

GitHub Portfolio:
https://github.com/jumma786

LinkedIn:
https://www.linkedin.com/in/jumma-mohammad/
