# Boyband Hitster

A retro music-party game prototype with QR-card playback.

## GitHub Pages
Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/(root)**, then Save.

When Pages finishes publishing, the expected site address is:
https://biancabmelad-commits.github.io/boyband-hitster/

## Current setup status
- The player page is in `index.html`.
- The player expects a `songs.json` file in the same folder.
- The 300-song draft and printable card template are still in the starter package and have not yet been added to this repository.
- The draft currently has blank YouTube Video ID fields. Add and test a valid embeddable video ID for each card before generating final QR codes.

## Player behavior
A card URL uses `?id=BB001`. The player selects a random excerpt after the first 15 seconds and requests an 18-second clip. Browser autoplay rules may require the player to tap Play, and some YouTube uploads block embedding.
