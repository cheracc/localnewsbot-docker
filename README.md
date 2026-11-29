# LocalNewsBot

An automated local news aggregator and poster for Bluesky. LocalNewsBot monitors RSS feeds and HTML news sources, filters articles for local relevance and quality using either Google Gemini/Gemma AI scoring (Recommended) or custom keyword rules, summarizes matching stories, and publishes them to Bluesky with automatic hashtags and link cards.

This branch is structured for continuous, self-hosted execution inside Docker.

While it is called 'localnewsbot', it can be used very generally to scrape sites and post their content to bluesky. You could, for example, easily create a bot that scours a supplied list of my little pony fan/news sites and posts links to new content matching your preferences. All you have to do is write the AI prompt and tell it what kinds of articles to post and what kind to throw away!

See it in action:

[Harrisburg & Central PA Local News Bot](https://bsky.app/profile/hbgpalocalnews.bsky.social)

[Non-Political News Bot](https://bsky.app/profile/nonpolinews.bsky.social)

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
```

## Quick Start (Docker Compose)

### 1. Clone the Repository

    git clone https://github.com/cheracc/localnewsbot-docker
    cd localnewsbot-docker

### 2. Configure Your Settings
First remove the .example from each of the .yml files in the config/ folder (`config.example.yml` -> `config.yml`)

Then edit the YAML files inside `config/` with your credentials and preferences:

1. **`config/config.yml`**:
   * Set `bsky_handle` and `bsky_password` (create an App Password in Bluesky under **Settings > Privacy & Security > App Passwords** with **Direct Messages** access enabled if using admin DM commands).
   * Set `admin_bsky_handle` to the account authorized to send bot commands.
   * Set `gemini_api_key` from [Google AI Studio](https://aistudio.google.com/) (or set `filter_type: "keyword"` to run without AI).
   * Adjust `run_interval_minutes` to control how long the container sleeps between cycles.
2. **`config/feeds.yml`**: Add your local RSS feeds and news sources.
3. **`config/filter.yml` & `config/tags.yml`**: Customize keyword rules and hashtag mappings. (Only used if not using AI functions)

### 3. Check Volume Permissions
The container runs as a non-root user (`UID 10001`). Ensure your mounted host directories (`config/`, `data/`, and `log/`) are writable by the container user: (these directories were created when you cloned the repo)

    sudo chown -R 10001:10001 config data log

### 4. Build and Start the Container

Rename `docker-compose.example.yml` to `docker-compose.yml`, then:

    docker compose up -d --build

---

## How to Use

### Running in Production (Docker)
Once configured and started with `docker compose up -d --build`, the bot runs automatically on a continuous loop:

1. **Checks Admin DMs:** Connects to Bluesky and processes any pending direct-message commands from `admin_bsky_handle`.
2. **Fetches & Filters Articles:** Pulls recent items from every source listed in `config/feeds.yml`, ignores duplicates already recorded in `data/database.sqlite` or older than `max_article_age_days`, and evaluates remaining stories using either AI scoring or keyword rules.
3. **Summarizes & Publishes:** Generates a concise summary (when AI mode is active), attaches matching hashtags from `config/tags.yml`, and posts approved articles to Bluesky with a `delay_between_posts_in_seconds` pause between posts.
4. **Sleeps Until Next Cycle:** Saves the active Bluesky session to `config/session.yml` and waits `run_interval_minutes` before repeating.

### Updating Feeds, Filters, or Prompts
You do not need to rebuild or restart the container when changing settings:

* Edit `config/config.yml`, `config/feeds.yml`, `config/filter.yml`, or `config/tags.yml` directly on the host.
* Changes take effect automatically at the beginning of the next scheduled cycle.

### Testing Changes Safely (`--no-posts`)
To verify new RSS feeds, AI prompts, or keyword filters without publishing live posts to Bluesky, run a one-off container with the `--no-posts` flag:

    docker compose run --rm localnewsbot python code/bot.py --no-posts

Check the output logs to confirm which articles passed filtering and how summaries were generated before letting the main container post them.

### Managing & Troubleshooting the Container
* **Watch live activity:** `docker compose logs -f`
* **Inspect recent errors:** `docker compose logs --tail=100`
* **Rebuild after code changes:** `docker compose up -d --build`
* **Stop the bot cleanly:** `docker compose down`
* **Reset session state:** If Bluesky authentication fails after changing passwords or handles, stop the container (`docker compose down`), delete `config/session.yml`, and start it again (`docker compose up -d`).

---

## How to Update

### Updating Code and Rebuilding the Container
Your installation is a snapshot and doesn't update. You can follow these steps to update your bot to the latest version of the codebase:

1. **Navigate to the repository directory:**
   ```bash
   cd /path/to/localnewsbot
   ```
2. **Pull the latest changes from the branch:**
   ```bash
   git pull
   ```
   *(If you have local edits to tracked files in `code/` or `docker-compose.yml`, stash them first so `git pull` does not fail with a merge conflict.)*
3. **Rebuild the image and recreate the container:**
   ```bash
   docker compose up -d --build
   ```
   Your mounted `config/`, `data/`, and `log/` directories stay on the host, so `database.sqlite`, `session.yml`, and your custom YAML files are preserved across updates.
4. **Confirm the new container started cleanly:**
   ```bash
   docker compose ps
   docker compose logs --tail=50
   ```

### Updating Configuration Only (No Rebuild Needed)
If you are only changing `config/config.yml`, `config/feeds.yml`, `config/filter.yml`, or `config/tags.yml`:

* Edit the files directly in `config/`—there is no need to pull code or rebuild the image, as `Config()` reloads them at the start of the next run cycle.

### Rolling Back or Cleaning Up Old Images
* **Clean up dangling/unused images after rebuilds:**
  ```bash
  docker image prune -f
  ```
* **Revert a bad code update:** Check out the previous working commit (`git log -n 5 --oneline` and `git checkout <commit-hash>` inside your repo, or `git revert HEAD`), then run `docker compose up -d --build`.

---

## Configuration Reference (`config/config.yml`)

| Option | Description | Default |
| :--- | :--- | :--- |
| `bsky_handle` | Bluesky handle the bot posts from | — |
| `bsky_password` | Bluesky App Password (with DM permission for commands) | — |
| `admin_bsky_handle` | Bluesky handle allowed to send admin commands via DM | — |
| `run_interval_minutes` | Minutes to wait between feed-check cycles | `15` |
| `delay_between_posts_in_seconds` | Pause between consecutive posts to respect rate limits | `2` |
| `max_articles_per_feed` | Maximum items evaluated per feed on each cycle | `10` |
| `max_article_age_days` | Ignore articles older than this many days | `2` |
| `filter_type` | `"ai"` for Gemini/Gemma scoring or `"keyword"` for rule-based filtering | `"ai"` |
| `gemini_api_key` | Google AI Studio API key (leave empty to disable AI features) | — |
| `ai_filter_quality_threshold` | Minimum score (`0.0`–`1.0`) required to post an article in AI mode | `0.6` |
| `log_level` | Logging verbosity (`DEBUG`, `INFO`, `WARNING`) | `"INFO"` |

---

## Running Without Docker (Local Development)

If you want to run or test the bot directly in a local Python virtual environment:

    python3 -m venv .venv
    source .venv/bin/activate
    pip install -r code/requirements.txt

    # Run from the repository root so config/ and data/ paths resolve properly
    python code/bot.py --no-posts

Passing `--no-posts` processes DM commands and tests feed parsing/filtering without publishing to Bluesky.

---

## License

See [LICENSE](LICENSE) for details.