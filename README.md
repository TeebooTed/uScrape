<p align="center"><img src="docs/assets/banner.png" alt="uScrape banner" width="100%"></p>

# uScrape

**A desktop app that crawls a website and tells you which keywords appear on which pages, and how often.**

[![License: GPL v3](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)
[![Language: Python](https://img.shields.io/github/languages/top/TeebooTed/uScrape?logo=python&logoColor=white)](uScrape.py)
[![GUI: ttkbootstrap](https://img.shields.io/badge/GUI-Tk%20%2F%20ttkbootstrap-informational)](https://github.com/israel-dryer/ttkbootstrap)

## Overview

uScrape is a single-file Python desktop application. You give it a starting URL and a comma-separated list of keywords. It crawls the pages under that URL, counts whole-word keyword matches on each page, and lists the results in a table you can export to CSV or JSON. A built-in summary view turns the counts into a short written overview of how "saturated" the site is with your keywords.

It is useful for content audits, topic coverage checks, and quickly finding which pages of a site mention a term.

## Features

- **Keyword matching.** Case-insensitive, whole-word matching for every keyword you enter, with a per-page count.
- **Same-site crawling.** Follows links that start with your base URL, skipping images, PDFs, JavaScript and CSS files, and any response that is not `text/html`.
- **Async HTTP.** Pages are fetched with `aiohttp` with a 10-second timeout and up to 5 retries when the rate limiter trips.
- **Rate limiting.** Requests are limited to 20 per second (via the `ratelimit` package).
- **Optional browser rendering.** Playwright (Chromium) is used instead of plain HTTP for URLs that contain the text `javascript`.
- **Page-count estimate and progress bar.** A first pass counts reachable pages (capped by Max Pages). The estimate is cached in `page_count_cache.json` (reused for 24 hours; entries are pruned after 7 days, with at most 100 kept).
- **Pause, cancel and reset controls.**
- **Export.** Save results as CSV (`keyword`, `page`, `count`) or JSON.
- **Saturation summary.** Choose a focus of Balanced, Frequency or Coverage and get a short summary generated with the `facebook/bart-large-cnn` model from Hugging Face `transformers`. If summarization fails, the raw statistics text is shown instead.
- **Built-in log viewer.** Activity is written to `scrape_log.txt`, and File > View Log opens it in the app.
- **Modern look.** Uses the ttkbootstrap `vapor` theme.

## Requirements

- A current Python 3 (the repository does not pin a minimum version).
- A desktop environment with Tk support (the `tkinter` module).
- Disk space and network access for the first launch: the summarization model is loaded when the app starts, and `transformers` downloads it on first use.
- A deep-learning backend for `transformers`, such as PyTorch. `requirements.txt` does not list one, so install it separately.
- The `lxml` parser, which the code uses with BeautifulSoup. It is also not listed in `requirements.txt`, so install it separately.

## Quick start

```bash
git clone https://github.com/TeebooTed/uScrape.git
cd uScrape

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install -r requirements.txt
pip install lxml torch           # not in requirements.txt, but required (see Requirements)
playwright install               # downloads the browsers Playwright uses

python uScrape.py
```

Then:

1. Enter a base URL (for example `example.com`; `https://` is added if missing).
2. Enter keywords separated by commas (for example `school, education`).
3. Optionally adjust Max Depth, Max Pages and API Calls/sec.
4. Click **Scrape Website**.
5. When the crawl finishes, use **Save as CSV**, **Save as JSON** or **Summarize**.

## Usage

### Settings

| Field | Default | What it does |
| --- | --- | --- |
| Enter Base URL | none | Starting point. Only links that begin with this URL are followed. |
| Keywords (comma-separated) | none | The terms to count. Matching is case-insensitive and whole-word. |
| Max Depth | 10 | Maximum link depth used while estimating the page count. |
| Max Pages | 1000 | Maximum number of pages counted in the estimate pass, which also bounds the crawl. |
| API Calls/sec | 20 | Field is present in the UI. The active limit in the code is currently a fixed 20 requests per second. |

### Buttons

| Button | Action |
| --- | --- |
| Scrape Website | Starts the crawl. |
| Pause / Resume | Pauses or resumes the crawl. |
| Cancel | Stops the current crawl and resets the input fields. |
| Reset | Clears the inputs and results and restores the defaults. |

### Output

Results appear as a table of `Keyword`, `Page` and `Count`. Exported files use the same three fields:

```csv
keyword,page,count
school,https://example.com/about,4
```

## How it works

1. The base URL is normalized and the crawl estimates how many pages are reachable (breadth-first, in batches of 10 pages).
2. The scraper walks the site page by page. For each HTML page it extracts the visible text with BeautifulSoup, counts the keyword matches, and queues same-site links it has not yet seen.
3. Results are collected in memory and shown in the results pane as they arrive.
4. Export and summary actions work from the collected results.

The whole application, including the UI and the crawler, lives in [`uScrape.py`](uScrape.py).

## Project structure

```text
uScrape/
├── uScrape.py         # Application: GUI, crawler, keyword matching, export, summary
├── uScrape.spec       # PyInstaller build specification
├── requirements.txt   # Python dependencies
├── LICENSE            # GNU GPL v3
└── README.md
```

Files created when you run the app (in the working directory): `scrape_log.txt` and `page_count_cache.json`.

## Packaging

A PyInstaller spec is included to build a standalone executable:

```bash
pip install pyinstaller
pyinstaller uScrape.spec
```

Build output and virtual environments are intentionally not tracked in this repository.

## Development

There is no automated test suite yet. To work on the app, create a virtual environment as described in [Quick start](#quick-start) and run `python uScrape.py`.

## Known limitations

These are visible in the current source and are a good place to start if you want to contribute:

- **Pause then Resume** can raise an error, because the resume handler refers to a queue that is local to the crawler.
- **API Calls/sec** is read from the UI but is not applied; the limit is a fixed 20 requests per second.
- **Max Depth** is applied while counting pages, not while scraping.
- **Browser rendering** is only used for URLs that contain `javascript`, not for every JavaScript-heavy site.
- **Dependencies:** `lxml` and a `transformers` backend are not listed in `requirements.txt`.
- **Crawling etiquette.** uScrape does not read `robots.txt`. Only scrape sites you are allowed to scrape, and keep the request rate reasonable.

## Roadmap

The repository has no open issues or TODO markers. The [Known limitations](#known-limitations) above are the current candidates for improvement.

## Contributing

Issues and pull requests are welcome. Please open an issue first to discuss larger changes. By contributing, you agree that your contributions are licensed under the GPL-3.0, the same license as the project.

## License

uScrape is released under the [GNU General Public License v3.0](LICENSE).

## Acknowledgements

Built with [ttkbootstrap](https://github.com/israel-dryer/ttkbootstrap), [aiohttp](https://github.com/aio-libs/aiohttp), [Beautiful Soup](https://www.crummy.com/software/BeautifulSoup/), [ratelimit](https://github.com/tomasbasham/ratelimit), [Playwright for Python](https://playwright.dev/python/), and [Hugging Face Transformers](https://github.com/huggingface/transformers).
