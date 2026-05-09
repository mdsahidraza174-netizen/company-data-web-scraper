# AmbitionBox Company Data Scraper

A structured web scraping pipeline built in Python that extracts company-related data from [AmbitionBox](https://www.ambitionbox.com). The project automates multi-page data collection, parses raw HTML into structured records, and exports a clean, analysis-ready CSV dataset.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Dataset Information](#dataset-information)
- [Workflow](#workflow)
- [Learning Outcomes](#learning-outcomes)
- [Future Improvements](#future-improvements)
- [Disclaimer](#disclaimer)
- [Author](#author)

---

## Project Overview

This project demonstrates a complete end-to-end web scraping workflow targeting AmbitionBox, a platform that aggregates company reviews, salary data, interview experiences, and job listings. The scraper systematically navigates through multiple pages, extracts structured information from HTML responses, processes and normalizes the data using pandas, and outputs a consolidated CSV file suitable for exploratory data analysis or downstream machine learning tasks.

The project is designed with clarity and reproducibility in mind, making it suitable as a portfolio piece that showcases practical skills in data acquisition, HTML parsing, and data preprocessing.

---

## Features

- Automated multi-page scraping using loop-driven pagination
- Extracts seven categories of company data per listing
- Cleans and normalizes raw HTML text into structured fields
- Stores extracted records in a pandas DataFrame
- Exports the final dataset as a UTF-8 encoded CSV file
- Modular and readable code structure with inline documentation
- Graceful handling of missing or inconsistent data fields

---

## Technologies Used

| Technology      | Purpose                                      |
|-----------------|----------------------------------------------|
| Python 3.x      | Core programming language                    |
| Requests        | Sending HTTP GET requests to target URLs     |
| BeautifulSoup4  | Parsing and navigating HTML document trees   |
| lxml            | High-performance HTML/XML parser backend     |
| pandas          | Data structuring, cleaning, and CSV export   |

---

## Project Structure

```
ambitionbox-scraper/
│
├── scraper.py             # Main scraping script
├── requirements.txt       # Python dependencies
├── dataset/
│   └── ambitionbox_companies.csv   # Output dataset
└── README.md              # Project documentation
```

---

## Installation

### Prerequisites

Ensure you have Python 3.7 or higher installed on your system.

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/ambitionbox-scraper.git
cd ambitionbox-scraper
```

### Step 2: Create a Virtual Environment (Recommended)

```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

**requirements.txt**

```
requests
beautifulsoup4
lxml
pandas
```

---

## Usage

Run the scraper from the project root directory:

```bash
python scraper.py
```

The script will begin paginating through AmbitionBox company listings, extracting data from each page, and printing progress updates to the console. Once complete, the output CSV file will be saved to the `dataset/` directory.

### Configuration

To adjust the number of pages scraped, modify the `range` parameter in the pagination loop inside `scraper.py`:

```python
# Scrape pages 1 through 50
for page in range(1, 51):
    url = f"https://www.ambitionbox.com/list-of-companies?page={page}"
    ...
```

---

## Dataset Information

The output CSV file contains one row per company listing with the following fields:

| Column Name      | Description                                                   |
|------------------|---------------------------------------------------------------|
| `company_name`   | Official name of the company as listed on AmbitionBox         |
| `rating`         | Aggregate employee rating (out of 5)                          |
| `reviews`        | Total number of employee reviews submitted                    |
| `salaries`       | Number of salary data points reported by employees            |
| `interviews`     | Number of interview experiences shared                        |
| `jobs`           | Number of active job listings on the platform                 |
| `benefits`       | Benefits and perks reported by employees                      |

### Sample Output

```
company_name,rating,reviews,salaries,interviews,jobs,benefits
Tata Consultancy Services,3.8,89423,56210,23891,4500,Health Insurance
Infosys,3.7,72310,48930,19022,3800,Flexible Work Hours
Wipro,3.6,54120,37800,14500,2900,Work From Home
```

---

## Workflow

The scraping pipeline follows a sequential, structured process:

**1. Request Construction**

Each page URL is dynamically constructed using a base URL and a page number variable. HTTP GET requests are sent using the `requests` library with appropriate headers to simulate a standard browser client.

**2. HTML Parsing**

The raw HTML response is parsed using BeautifulSoup with the `lxml` backend. Company listing containers are identified using CSS class selectors and HTML tag hierarchies observed through browser developer tools.

**3. Data Extraction**

Within each company card, individual data fields are located using targeted `.find()` and `.find_all()` calls. Text content is extracted and stripped of extraneous whitespace, special characters, and formatting artifacts.

**4. Data Aggregation**

Extracted records are appended to a Python list as dictionaries. After all pages are processed, this list is passed to a pandas DataFrame constructor for structured representation.

**5. Data Cleaning**

Null values and inconsistently formatted fields are handled at the DataFrame level. Numeric columns are cast to appropriate data types where applicable.

**6. CSV Export**

The final DataFrame is exported using `pandas.DataFrame.to_csv()` with UTF-8 encoding to ensure compatibility across platforms and tools.

---

## Learning Outcomes

This project reinforces and demonstrates the following practical competencies:

- Understanding HTTP request/response cycles in the context of web scraping
- Navigating and querying parsed HTML trees using BeautifulSoup selectors
- Designing scalable pagination logic for multi-page data collection
- Applying data cleaning and type normalization techniques with pandas
- Structuring a scraping project for readability, maintainability, and reproducibility
- Exporting structured data for use in downstream analysis pipelines

---

## Future Improvements

- **Asynchronous Requests**: Integrate `aiohttp` or `httpx` to parallelize page requests and significantly reduce total scrape time.
- **Database Integration**: Replace CSV output with a SQLite or PostgreSQL backend for persistent and queryable storage.
- **Scheduling**: Use `APScheduler` or a cron job to run the scraper at regular intervals and track data changes over time.
- **Proxy Rotation and Rate Limiting**: Implement rotating proxies and randomized request delays to reduce the risk of IP-based blocking.
- **Error Handling and Logging**: Add structured logging with the `logging` module and retry logic for failed requests.
- **Data Validation**: Introduce a schema validation layer using `pydantic` or `pandera` to enforce field constraints before export.
- **Streamlit Dashboard**: Build an interactive data exploration interface on top of the generated dataset.

---

## Disclaimer

This project is developed strictly for educational purposes. The scraping targets publicly accessible data and is intended to demonstrate technical concepts related to data collection and processing. Users are responsible for reviewing and complying with AmbitionBox's [Terms of Service](https://www.ambitionbox.com/terms-conditions) and applicable laws before deploying or extending this scraper. Excessive or unauthorized scraping may violate platform policies.

---

## Author

**Your Name**
Data Analyst | Python Developer

- GitHub: [Sahid Raza](https://github.com/your-mdsahidraza174-neitzen)
- LinkedIn: [linkedin.com/in/your-profile](https://www.linkedin.com/in/sahid-raza-255352320/)
- Email: your.mdsahidraza174@example.com

---

*If you found this project useful or informative, consider starring the repository.*
