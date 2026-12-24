# Fluxy Labs website

A lightweight static, bilingual developer portfolio for GitHub Pages. No backend or build dependencies required.

## Publish

In this repository, open Settings → Pages → Build and deployment, select Deploy from a branch, choose main and /(root), then Save. Future pushes to main deploy automatically.

## Maintain

- English: index.html; Arabic: ar/index.html; both are static for search indexing.
- Update both language pages when adding games; preserve package IDs and official Google Play links.
- Shared styles and filter script: style.css and script.js.
- App icons are externally referenced from official Google Play listings; replace with owned local assets if URLs change.
- The privacy policy covers the website and all games; review it whenever a game adds an SDK, ad network or data type, and keep it in line with each Play Data safety form.
- app-ads.txt intentionally not published until publisher authorization records are supplied and confirmed.
- No dependencies or tracking scripts. Contact uses email links.

Preview locally with `python3 -m http.server 8000`.

## Portfolio v2

13 published games have bilingual details pages. Four confirmed titles are listed separately in closed testing; their public cards use typographic title treatments rather than unconfirmed app icons. No public installation links are displayed for these games.

## Catalog update (21 December 2026)

Collect It (com.fluxylabs.collect_it) moved to production. Closed testing: Ala Rasak, Shelf Sorting, Fahman, Traffic Jam, and Rassha. The website does not show private Play Console analytics. Its store name is now Just Three (Arabic: مطابقة ثلاثية); the page address stays /games/collect-it/.

## Names and guides (23 December 2026)

Game names follow the live Google Play titles. Site search ignores Arabic diacritics and hamza; add old or alternative names to data-search. share-en.png and share-ar.png are the link preview images.

## Catalog update (24 December 2026)

Fahman (com.fluxylabs.fahman) is publicly listed on Google Play and has bilingual detail pages at /games/fahman/ and /ar/games/fahman/. Four games remain in closed testing.
