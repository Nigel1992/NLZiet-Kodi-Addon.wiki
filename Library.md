# 📚 Library

## What it does
Exports NLZiet series and movies into Kodi's video library as `.strm`/`.nfo` files, so they appear alongside your local media and benefit from Kodi's scrapers, widgets and search.

## How it works
1. The add-on creates library folders in its profile.
2. It registers them in Kodi's database (sources.xml + content type + scraper).
3. It scans them so entries appear.
4. Periodically it refreshes: new episodes are added, expired ones removed.
5. Metadata (TMDb/TVmaze) and artwork are enriched in the background.

## Watched status
Watched/unwatched changes in Kodi are pushed back to NLZiet (cross-device). Resume positions sync both ways.

## Troubleshooting
- If folders don't appear, run **Diagnostics** or restart Kodi.
- If entries don't show, check that the source has a content type + scraper in Kodi's file manager.