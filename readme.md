# crawler_and_Scraping_in_py

A small Python web crawler with site-specific scrapers. `crawler.py` walks a website starting from a base URL, follows links that stay on the same site, and hands each page to a scraper that extracts structured data.

## How it works

1. Start from `base_url` (currently a Turkish parenting forum) and keep a queue of URLs to visit.
2. For each page, skip anything already visited, and ignore links with fragments (`#`) or query strings (`?`).
3. Pass the page to a scraper (`BebekForum` in `Scrapers/`) and print the extracted result.
4. Collect every link on the page with `requests` and `BeautifulSoup` and add them to the queue.

The idea is one scraper per site, with the crawler routing each URL to the right one and returning JSON.

## Install

```bash
pip install requests bs4
```

## Run

```bash
python crawler.py
```

## Notes

- Work in progress: the crawler does not yet throttle requests or read `robots.txt`. Add both, and respect each site's terms, before pointing it at any real site.
