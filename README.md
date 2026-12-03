# Last.fm Listening History

Explore a Last.fm scrobble history with pandas and matplotlib: what gets played, when, and how listening breaks down by genre. The notebooks pull data from the Last.fm API, clean it, and chart it.

**Note: since December 1, 2026, the Last.fm API only returns scrobbles and artist data to accounts with Last.fm Pro. Plugging in your own username and a free API key won't work. The data here is a snapshot of my history through November 30, 2026, and the notebooks also run on the bundled sample in `sample_data/`.**

## Why I made this

My dad used to own a record store, so I grew up with all kinds of music playing all the time. Lately I've been getting into listening to records myself. I wanted to practice data analysis on something I actually care about, and my listening history was the obvious choice.

One of my favorite ways to find new music is to pick a random number between 1 and 500 and listen to the matching album on Rolling Stone's list of the 500 greatest albums of all time.

![Summary](figures/summary.png)

![Top artists](figures/top_artists_overall.png)

![Top tags](figures/top_tags_overall.png)

![Scrobbles per month](figures/scrobbles_per_month.png)

![Genre share over time](figures/genre_share_over_time.png)

![Top artists by genre](figures/top_artists_by_genre.png)

![New artist discovery](figures/new_artist_discovery.png)

![Plays by country](figures/plays_by_country.png)

![Top artists by country](figures/top_artists_by_country.png)

![Listening by weekday and hour](figures/listening_heatmap.png)

![Popularity tiers](figures/popularity_tiers.png)

![Popularity distributions](figures/popularity_distributions.png)

![Top 10 artists over time](figures/top_artists_over_time.png)

![Top 10 albums over time](figures/top_albums_over_time.png)

![Top 10 songs over time](figures/top_songs_over_time.png)

## What I found

From my own scrobbles, so yours will differ, and they mostly cover songs from my library (see the notes below). My listening is close to the global baseline: 55.8% of my plays are artists with 1M to 5M listeners, against 54.5% for the chart, and my typical artist is a little more popular than the chart's median (about 2.4M listeners against 1.86M). Next to the chart I play more of the very biggest artists (21.1% above 5M listeners, against 14.5%) and fewer in the middle (12.7% between 250k and 1M, against 25.5%).

## What's in here

| File | What it does |
|---|---|
| `00_ingest.ipynb` | Pulls scrobbles from the Last.fm API (`user.getRecentTracks`), then fetches tags and global stats for every artist (`artist.getTopTags`, `artist.getInfo`), looks up each artist's country of origin and each album's release year on MusicBrainz, and pulls the global top artists chart. Raw artist responses are cached so the pull can resume, and everything is saved as Parquet. Also writes the sample data. |
| `01_top_charts.ipynb` | Top artists, albums, songs, and tags for a chosen period (week, month, 3 months, 6 months, year, or all time). |
| `02_time_patterns.ipynb` | Scrobbles per month, and a weekday-by-hour heatmap. |
| `03_genres.ipynb` | How the genre mix changes month to month, one panel per top tag. |
| `04_discovery.ipynb` | New artists per month, and the share of each month's plays that went to artists heard for the first time. |
| `05_countries.ipynb` | A world map shaded by share of plays by artist country of origin, with a ranked bar chart of the top countries, and the top artists from each of the top countries. |
| `06_summary.ipynb` | One summary figure: headline numbers, top artists, scrobbles per month, weekday-by-hour heatmap, top tags, top countries, and new artists per month. |
| `07_mainstream.ipynb` | How mainstream my listening is: my plays by artist popularity next to the global Last.fm chart, with the two distributions compared (Wasserstein distance and KS statistic) and my typical artist popularity by month. |
| `08_top_over_time.ipynb` | Running total of plays for my top 10 artists, albums, and songs, one line each, from the first scrobble to the latest. One chart for each. |
| `09_top_artists_per_genre.ipynb` | The most played artists in each of my top genres, with each artist counted once under its main tag, a function that looks up the top artists for any tag, and each genre's share of all plays as bars and as a pie. |
| `10_listening_age.ipynb` | My listening age, after the Spotify Wrapped feature: each play is given the age of a listener who was 21 when the album came out, and the median and mode across plays are reported, overall and by year. |
| `11_wrapped.ipynb` | A one-page year in review after Spotify Wrapped 2026: the first song of the year, the top 10 songs and when each was first played, the top artist of each month with their picture and the top album of each month with its cover (both from Deezer's public search, with the Cover Art Archive as a fallback for covers, cached in `cache/artist_images/` and `cache/album_art/`), month-by-month plays for the top artists, the top genres, and each year side by side with its top artist, top song, and listening age. Set `YEAR` to wrap an earlier year. |
| `tags.py` | Tag cleaning: the stoplist, aliases, weight cutoff, and tags-per-artist limit. |
| `viz.py` | Shared dark theme colors and chart helpers. |
| `profile.json`, `profile.png` | Username and profile picture shown in the corner of each chart. Written by `00_ingest.ipynb`. |
| `sample_data/` | A recent slice of scrobbles with the matching artist and tag rows. |
| `figures/` | Charts exported by the notebooks. |

## Running it

Create the environment and start Jupyter:

```
conda env create -f environment.yml
conda activate lastfm-viz
jupyter lab
```

**With the sample data.** Open `01_top_charts.ipynb` or `02_time_patterns.ipynb` and run all cells. When `scrobbles.parquet` isn't in the project folder, the notebooks read from `sample_data/` automatically. The sample is a contiguous slice of recent listening and not a random sample, so time-of-day patterns stay intact.

**With your own Last.fm history.**

1. Create an API account at https://www.last.fm/api/account/create.
2. Make a file named `lastfm.env` in the project folder (it is gitignored):
   ```
   LASTFM_API_KEY=your_api_key
   LASTFM_USER=your_username
   TIMEZONE=America/New_York
   ```
   `TIMEZONE` is optional and defaults to UTC. Set it to your own [IANA time zone name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) so the hour-of-day and weekday charts use your local time.
3. Set `OFFLINE = False` in the setup cell of `00_ingest.ipynb` (the Last.fm pull needs a key from an account with Pro, see the notes below), then run it from top to bottom. The scrobble pull takes a few minutes. The artist step makes two API calls per unique artist, the country step makes one MusicBrainz request per artist, and the release year step one per album, at about a second each, so a large library takes a while. All three are cached and can be re-run after an interruption. Once `scrobbles.parquet` exists, re-running the notebook only requests scrobbles newer than the saved ones, and only looks up artists it hasn't seen; set `FULL_REFRESH = True` in the fetch cell to pull the whole history again. The global chart is pulled once and reused; set `REFRESH_CHART = True` to pull a fresh one.
4. Run the other notebooks. They use your data instead of the sample once `scrobbles.parquet` exists.

## Notes on the data

- **The data is a fixed snapshot through November 30, 2026.** Since a Last.fm API change on December 1, 2026, reading data from the API (scrobbles, artist tags, artist stats, profile) returns error 33 ("Pro Required") unless the account that owns the API key has an active Pro subscription. My history was pulled before the change and is saved, so `00_ingest.ipynb` has an `OFFLINE` switch, on by default, that skips every Last.fm call and reuses the saved files. The MusicBrainz lookups (countries and release years) still run. Set `OFFLINE = False` with a Pro-backed key to pull new scrobbles.
- **Scrobbles mostly cover my library.** The app I usually scrobble with only logs songs from my own library, so anything I listened to outside it was never scrobbled. Sometimes I use a scrobbler called Neptunes, which does pick up music that isn't in my library, so some of that listening is here, but not all of it. A lot of my listening isn't in this data, and every count here is a lower bound on what I actually played. Charts about discovery and popularity are affected most, since a lot of the music I only streamed never shows up.
- **Time zone.** Timestamps are converted to the `TIMEZONE` setting in `00_ingest.ipynb`. The charts that group by hour or weekday show local time.
- **Tags are user-generated and attached to artists.** Last.fm has no genre field, so genres come from artist tags. Each tag has a weight from 0 to 100.
- **Tag cleaning** (in `tags.py`): drop tags that aren't about the music (`seen live`, `favorites`), vocalist-type tags, nationalities, and decades; drop tags with weight below 20; merge spelling variants (`hip hop` into `hip-hop`); keep at most 10 tags per artist. The lists are easy to edit.
- **Tag totals overlap.** A play counts once for every tag its artist has, so tag totals add up to more than the number of scrobbles.
- **Top artists per genre use one tag per artist.** Most artists have several tags, so `09_top_artists_per_genre.ipynb` puts each artist under its highest-weight tag only, with ties going to the first tag alphabetically. I chose that so every artist shows up once and the genres don't repeat the same names. The catch is that a broad tag like `rock` can win over a more specific one, and artists with no tags are left out. The genre-over-time charts in `03_genres.ipynb` still count a play under every tag. The share-of-plays charts use the same rule, so they add up to 100%: genres under 3% of plays are grouped as `other`, and plays from artists with no tags are shown as `no tag`.
- **New artists are relative to the history.** An artist is new in the month of their first scrobble, so listening from before the history starts isn't counted. The first month is left out of the discovery chart, since every artist is new then. With the sample data, "new" is relative to the sample.
- **Merged artists.** Last.fm treats an artist's aliases as separate artists, which splits their plays. MF DOOM, Viktor Vaughn and King Geedorah are three entries, and that spread my MF DOOM listening across all of them. `ARTIST_ALIASES` in `00_ingest.ipynb` renames them to one name when the scrobbles are saved, so the charts count them together. Add your own pairs there; the notebook merges plays that were saved earlier too. Collaborations are left alone: Madvillain (MF DOOM and Madlib) and DANGERDOOM (MF DOOM and Danger Mouse) stay their own artists, as do credits such as `Madvillain, Madlib & MF DOOM`. The merged name is always written `MF DOOM`. The name Last.fm gave is kept in a `credited_artist` column, so album covers are looked up under the credited artist (Vaudeville Villain as Viktor Vaughn). Plays saved before that column existed had already been renamed, so `CREDITED_BY_ALBUM` in the same notebook restores the credited name by album.
- **Country of origin comes from MusicBrainz.** Last.fm has no country field, so each artist is looked up by MBID. Artists without an MBID or without a country on MusicBrainz are left out of the country shares, and the chart subtitle reports how much of the listening that covers. A few wrong matches are corrected by hand in `COUNTRY_OVERRIDES` in `00_ingest.ipynb`. Puerto Rico is counted as the US (`COUNTRY_MERGES`, same notebook). Country outlines are Natural Earth data, downloaded on first run.
- **Profile picture and username.** `00_ingest.ipynb` saves both from `user.getInfo`, and `viz.py` draws them in the corner of every chart. Delete `profile.json` to leave them off.
- **Mainstreamness compares against the global chart.** Artist popularity is the global listener count from `artist.getInfo`, today's number and not the count when the track was played. The baseline is the top 10,000 artists on Last.fm weighted by total plays, so it stands for a typical Last.fm scrobble and not a typical listener, and it can't see the smallest artists. The distribution comparison only uses artists above 250k listeners, and the share of plays below that is reported separately. There is no p-value, since plays aren't independent.
- **Listening age.** Musical taste tends to form in late adolescence and early adulthood, which psychologists call the reminiscence bump. A review in Renwick & Woolhouse (2023) puts the musical bump at roughly 15 to 25, and across 4,824 people in 102 countries the songs they recalled were most often first heard at 16 to 20, whatever their current age. Krumhansl (2017) found people like music from their late teens and early twenties best, and Stephens-Davidowitz (2018), working with Spotify data, put the strongest pull earlier, at songs released when men were 13 to 16 and women 11 to 14. Spotify's own Listening Age assumes 16 to 21. `10_listening_age.ipynb` uses 21 (`PEAK_AGE`), so a play's listening age is `play year - release year + 21`. Lowering it shifts every age down by the same amount.
- **Release years come from MusicBrainz.** Last.fm has no reliable release dates, so albums are searched on MusicBrainz by artist and title, and the release group's first release date is used. Edition tags like "(Deluxe Edition)" are stripped first so reissues match the original. The year is the album's, so a single or a track from a later reissue gets the album's date. Compilations carry their own date, so they are left out of the listening age by default. Plays with no album, no confident match, or a release year after the play are also left out, and the notebook reports how much that covers. Wrong matches can be fixed in `YEAR_OVERRIDES` in `00_ingest.ipynb`.
- **Partial months.** The first and current months are partial, and the monthly charts show them as they are. The discovery chart leaves out the first month, since every artist is new then.

## Planned

Listening sessions and a TensorFlow model for predicting what plays next.

## Sources

- Krumhansl, C. L. (2017). Listening niches across a century of popular music. *Frontiers in Psychology*, 8, 431. https://doi.org/10.3389/fpsyg.2017.00431
- Renwick, J., & Woolhouse, M. H. (2023). Reminiscence bump invariance with respect to genre, age, and country. *Psychology of Music*, 51(4), 1349–1365. https://doi.org/10.1177/03057356221141735
- Stephens-Davidowitz, S. (2018, February 10). Opinion, Sunday Review. *The New York Times*. https://www.nytimes.com/2018/02/10/opinion/sunday/favorite-songs.html
