# LocalNewsBot

An automated local news aggregator and poster for Bluesky. LocalNewsBot monitors RSS feeds and HTML news sources, filters articles for local relevance and quality using either Google Gemini/Gemma AI scoring (Recommended) or custom keyword rules, summarizes matching stories, and publishes them to Bluesky with automatic hashtags and link cards.

This branch is structured for continuous, self-hosted execution inside Docker.

---

## Features

* **Multi-Source Aggregation:** Collects articles from both standard RSS/Atom feeds (`config/feeds.yml`) and custom HTML scrapers.
* **AI or Keyword Filtering:**
  * **AI Mode (Recommended):** Uses Google AI Studio models (Gemini / Gemma) to score articles on a `0.0–1.0` scale for local relevance and quality, and generates concise summaries under 220 characters.
  * **Keyword Mode:** Filters articles using configurable keyword rules (`filter.yml`) or custom Python filter hooks.
* **Deduplication & Age Limits:** Tracks previously posted links in a local SQLite database (`data/database.sqlite`) and skips stale articles older than a configurable threshold.
* **Bluesky DM Admin Commands:** Checks direct messages from an authorized admin account (`admin_bsky_handle`) to run administrative commands remotely. (only modifies keyword lists for now)
* **Continuous Docker Execution:** Runs on a configurable minute-by-minute interval (`run_interval_minutes`), reloading configuration files on every cycle and handling `SIGTERM` for graceful container shutdowns.

---

## Repository Structure

```text
├── code/                  # Application source code, requirements.txt, and Dockerfile
│   ├── bot.py             # Main continuous-loop entrypoint
│   ├── chat.py            # Standalone chat/command utilities
│   └── src/               # Scrapers, filters, AI handlers, and Bluesky modules
├── config/                # Example YAML configuration files
│   ├── config.yml         # Core credentials, AI prompts, and run interval
│   ├── feeds.yml          # RSS and HTML news sources
│   ├── filter.yml         # Keyword filtering rules
│   └── tags.yml           # Automatic hashtag mapping rules
├── data/                  # Persistent runtime storage (database.sqlite)
├── log/                   # Persistent runtime log files
├── docker-compose.yml     # Example Docker Compose deployment configuration
├── LICENSE
└── README.md