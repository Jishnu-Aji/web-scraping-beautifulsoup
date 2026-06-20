# Web Scraping Using BeautifulSoup

## Project Title
Scrape Data from a Website Using BeautifulSoup

## Objective
The objective of this project is to learn the basics of web scraping using Python and BeautifulSoup. The program extracts quotes and author names from a website and displays the collected information.

## Website Scraped
https://quotes.toscrape.com/

## Tools and Technologies Used
- Python 3
- Requests
- BeautifulSoup4
- VS Code

## Libraries Required

```bash
pip install requests beautifulsoup4
```

## Project Description

This project sends an HTTP request to the website and retrieves its HTML content. BeautifulSoup is used to parse the HTML and extract:

- Quote Text
- Author Name

The extracted data is displayed in the terminal.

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

## How to Run

1. Install the required libraries.
2. Save the code as `web_scraping.py`.
3. Run:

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

- Learned web scraping basics
- Used Requests to fetch web pages
- Parsed HTML with BeautifulSoup
- Extracted structured data from websites
- Displayed scraped data using Python

## Project Structure

```text
web-scrapping/
│
├── web_scraping.py
├── README.md
└── output_screenshot.png
```
