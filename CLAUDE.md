# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A Scrapy-based web scraper targeting Ticketmaster Singapore (`https://ticketmaster.sg/activity`) that collects event details (name, date, price, venue, promoter) and outputs them to CSV. It combines Selenium for JavaScript-driven page loading with Scrapy for HTML parsing, and uses Tesseract OCR to extract promoter text from images.

## Running the Spider

```bash
scrapy crawl ticketmaster -t csv -o ticketmaster2.csv --loglevel=INFO
```

This is the only run command. There are no tests, no lint config, and no build step.

## Dependencies

There is no `requirements.txt`. The spider requires:
- `scrapy`
- `selenium` (Chrome WebDriver)
- `pytesseract` + a local Tesseract OCR installation
- `Pillow`
- `requests`

The spider also imports `EventItem` from `scraping_project.items`, which means it must run inside a Scrapy project with that item defined — the spider file alone is not self-contained.

## Architecture

**`ticketmaster.py`** contains one spider class and one helper:

- `ocr_core(img)` — wraps `pytesseract.image_to_string()` for promoter image extraction.
- `TicketMasterSpider(scrapy.Spider)`:
  - `start_requests()` — launches a headless Chrome browser via Selenium, loads the activity listing page, scrolls 5 times (with 2 s delays each) to trigger lazy loading, then extracts all event URLs via XPath (`//div[@class="thumbnails"]/a`) and yields Scrapy requests for each.
  - `parse(response)` — populates an `EventItem` using CSS selectors for name/date/venue, XPath for price, and OCR on the promoter image fetched via `requests`.

**Known hardcoded paths that need updating for any environment:**
- `path_to_tesseract` → `C:\Program Files (x86)\Tesseract-OCR\tesseract.exe` (Windows path)
- `driver_path` → `/Users/mcsj_/Downloads/chromedriver_win32/chromedriver` (macOS path)

Both must be updated to match the local environment before running.

## Project Structure Dependency

This file expects to be part of a Scrapy project (`scraping_project`) that defines `EventItem` in `scraping_project/items.py` with at minimum these fields: `source`, `event_link`, `name`, `event_date`, `price`, `venue`, `promoter`.
