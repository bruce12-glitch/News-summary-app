# News Summary App

Python pipeline that fetches Hacker News stories, extracts main article content, generates summaries, and renders a static HTML digest.

Based on the structure of [polyrabbit/hacker-news-digest](https://github.com/polyrabbit/hacker-news-digest).

## Contents

- `hacker_news/` — Hacker News scraper/parser
- `page_content_extractor/` — main article content extraction
- `publish.py` — summary generation and static site rendering
- `probe.py` — probe utility
- `config.py` / `config/` — configuration
- `templates/` & `static/` — HTML templates and assets
- `db/` — local state/database files
- `output/` — generated output
- `test/` — test suite
- `Makefile` — build/run tasks
- `requirements.txt` — Python dependencies
- `[tutorial] How-to-extract-main-content-from-web-pages-using-Machine-Learning.ipynb` — tutorial notebook

## License

All rights reserved — see [LICENSE](LICENSE) for details.
