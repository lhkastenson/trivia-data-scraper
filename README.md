# Trivia Data Scraper

A Rails application that scrapes trivia data from multiple sources and generates "before-after" style word puzzles. The puzzles work by finding two phrases that share an overlapping word or sequence — for example, **"Game of Thrones"** + **"Thrones of Siam"** = **"Game of Thrones of Siam"**.

## Data Sources

| Source | What it imports |
|---|---|
| Spotify API | Popular artists and their top songs |
| TMDB | Movies and TV shows by decade |
| Pantheon CSV | Historical people ranked by Historical Popularity Index |
| Text file | Idioms with definitions |

## Requirements

- Ruby 3.2.3
- PostgreSQL
- Spotify API credentials
- TMDB API key

## Setup

```bash
bin/setup          # install gems, prepare database, start dev server
bin/setup --reset  # same, but reset the database first
```

Or manually:

```bash
bundle install
bin/rails db:prepare
bin/dev
```

## Environment Variables

Create a `.env` file in the project root:

```
SPOTIFY_CLIENT_ID=...
SPOTIFY_CLIENT_SECRET=...
TMDB_API_KEY=...

# Database (development/test)
TRIVIA_DATA_SCRAPER_DATABASE_USERNAME=...
TRIVIA_DATA_SCRAPER_DATABASE_PASSWORD=...
TRIVIA_DATA_SCRAPER_DATABASE_HOST=...
TRIVIA_DATA_SCRAPER_DATABASE_PORT=...

# Database (production)
PRODUCTION_DATABASE_URL=...
```

## Running the App

```bash
bin/dev   # starts the Rails server at http://localhost:3000
```

The web interface lets you browse, filter, and curate the generated before-after puzzles. Approve or reject puzzles at `/before_afters/review`.

## Importing Data

Run these from the Rails console (`bin/rails console`):

```ruby
# Scrape music
SpotifyScraper.new.scrape_all
SpotifyScraper.new.scrape_from_playlist("playlist_id")

# Scrape movies and TV shows
TmdbScraper.new.scrape_movies
TmdbTvScraper.new.scrape_tv_shows

# Import historical people from a Pantheon CSV export
PantheonCsvParser.new.parse_and_save("path/to/pantheon.csv")

# Import idioms from a colon-separated text file ("phrase: definition")
IdiomImporter.import("path/to/idioms.txt")
```

## Generating Puzzles

```ruby
BeforeAfterGenerator.new.generate_all   # generate puzzles from all content
BeforeAfterGenerator.new.rescore_all    # recalculate quality scores
```

## Deployment

The app is configured for deployment with [Kamal](https://kamal-deploy.org). Production processes are defined in `Procfile.production`. A `Dockerfile` is included for containerization.

```bash
kamal deploy
```
