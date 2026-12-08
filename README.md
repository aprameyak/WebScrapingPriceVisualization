# WebScrapingPriceVisualization

A scraper that tracks two product prices and plots their trends.

## Overview

WebScrapingPriceVisualization scrapes prices for two products from e-commerce pages, appends them to a CSV file and plots how the prices change over time.

## Features

- Scrapes prices with BeautifulSoup
- Saves the results to a CSV file
- Loads the history with Pandas
- Plots the price history of both products side by side

## Tech Stack

- **Language:** Python
- **Tools:** requests, BeautifulSoup, Pandas, Matplotlib

## Architecture

One script, `scrape.py`. Three variables at the top (`PRODUCT1URL`, `PRODUCT2URL` and `CSVPATH`) configure it. It scrapes, saves to the CSV, then loads and plots the data.

## Getting Started

### Prerequisites

- Python 3
- requests, beautifulsoup4, pandas, matplotlib

### Installation

```sh
git clone https://github.com/aprameyak/WebScrapingPriceVisualization.git
cd WebScrapingPriceVisualization
pip install requests beautifulsoup4 pandas matplotlib
```

### Usage

Set `PRODUCT1URL`, `PRODUCT2URL` and `CSVPATH` in `scrape.py`, then run:

```sh
python scrape.py
```

## License

MIT. See [LICENSE](LICENSE).
