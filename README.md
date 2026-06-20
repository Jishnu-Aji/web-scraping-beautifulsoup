# Web Scraping Using BeautifulSoup

## Project Overview

This project demonstrates the fundamentals of web scraping using Python and BeautifulSoup. The scraper extracts quotes and author names from a website and displays the collected data in a structured format.

## Objective

- Learn the basics of web scraping
- Send HTTP requests using Python
- Parse HTML content using BeautifulSoup
- Extract structured information from a website
- Display scraped data in a readable format

## Website Scraped

https://quotes.toscrape.com/

## Technologies Used

- Python 3
- Requests Library
- BeautifulSoup4
- Antigravity IDE
- Git & GitHub

## Required Libraries

```bash
pip install requests beautifulsoup4
```

## Project Files

```text
web-scraping-beautifulsoup/
│
├── web_scraping.py
├── README.md
└── output_screenshot.png
```

## Python Code

```python
import requests
from bs4 import BeautifulSoup

url = "https://quotes.toscrape.com/"

response = requests.get(url)

soup = BeautifulSoup(response.text, "html.parser")

quotes = soup.find_all("div", class_="quote")

print("Quotes Scraped:\n")

for quote in quotes:
    text = quote.find("span", class_="text").get_text()
    author = quote.find("small", class_="author").get_text()

    print("Quote :", text)
    print("Author:", author)
    print("-" * 50)
```

## How the Program Works

1. Sends a request to the target website.
2. Retrieves the HTML source code.
3. Parses the HTML using BeautifulSoup.
4. Finds all quote containers on the page.
5. Extracts quote text and author names.
6. Displays the extracted information in the terminal.

## How to Run

### Step 1: Install Dependencies

```bash
pip install requests beautifulsoup4
```

### Step 2: Run the Program

```bash
python web_scraping.py
```

## Sample Output

```text
Quotes Scraped:

Quote : "The world as we have created it is a process of our thinking."
Author: Albert Einstein

Quote : "It is our choices, Harry, that show what we truly are."
Author: J.K. Rowling
```

## Learning Outcomes

- Basics of web scraping using Python
- Working with the Requests library
- Parsing HTML documents using BeautifulSoup
- Extracting specific data from web pages
- Displaying structured output in Python
- Using Git and GitHub for project management

## Output Screenshot

The repository includes an output screenshot showing the successful execution of the scraper and the extracted quotes.

