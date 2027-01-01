# Web Scraping Headlines with Python

A small Python example that sends an HTTP request to the Hindustan newspaper Wikipedia page, parses the returned HTML with Beautiful Soup, extracts the first five `h2` headings, and writes them to `headlines.txt`.

## What It Demonstrates

- Making an HTTP GET request with the Requests library.
- Supplying a browser-style User-Agent header.
- Checking for unsuccessful HTTP responses.
- Parsing HTML with Beautiful Soup.
- Extracting heading text and saving the results in a UTF-8 text file.
- Handling request and file-writing errors.

## Requirements

- Python 3.8+
- `requests`
- `beautifulsoup4`

Install dependencies:

```bash
pip install requests beautifulsoup4
```

## Run

```bash
git clone https://github.com/Chandrasekha-prog/Webscraping.git
cd Webscraping
python webscraping.py
```

The script writes `headlines.txt` in the current working directory. It extracts the first five `h2` elements from the configured page; these are page section headings, not necessarily current newspaper headlines.

## Configuration

The target URL is currently defined directly in `webscraping.py`. Change that value if you want to scrape a different page, and make sure your use complies with the website's terms and robots policy.

## Project File

- `webscraping.py` — request, parse, extract, and save workflow.
