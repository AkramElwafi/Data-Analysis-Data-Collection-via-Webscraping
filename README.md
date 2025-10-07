# Data Collection via Web Scraping

## Overview
This module scrapes publicly available web pages to extract SpaceX launch information when APIs are unavailable or incomplete.

## What we did
- Fetched HTML pages containing launch tables/details.
- Parsed and extracted relevant fields (e.g., dates, sites, payloads) using an HTML parser.
- Cleaned and structured the scraped data into a dataframe.

## Notes
- Be respectful of target sites: set reasonable delays and follow robots.txt.
- Typical libraries: `requests`, `BeautifulSoup` (bs4), `pandas`.

## File
- `Data Collection with Web Scraping.ipynb`
