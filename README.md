# Mobile Phones Scraper & Analyzer

A Python web scraping project that extracts smartphone data from a store page and runs comprehensive analyses.

## Data Extracted
- Brand, model name, hardware, color
- Rating and price
- Inventory status (available / unavailable)
- Min/max price last month and current price

## Analyses Performed
- Most / least expensive phone per brand
- Average rating and price per brand
- Price change percentage (min & max)
- Best value purchase
- Highest rated available phone
- Most stable and most unstable phones
- Best rated phone below average price
- Available vs unavailable comparison
- Brand ranking by rating & price
- High-value deals
- And more...

## Technologies
- Python
- `requests`
- `BeautifulSoup4`
- `statistics`

## How to Run
```bash
pip install requests beautifulsoup4
jupyter notebook mobile.ipynb