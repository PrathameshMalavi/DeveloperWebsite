# Prathamesh Malavi — Developer Website

Official developer portfolio and central catalog for independent mobile games and future apps.

## Website
https://prathameshmalavi.github.io/

## Structure
- Homepage: developer profile, game catalog and upcoming releases.
- `games/<slug>/`: individual game information, store links and game-specific policies.
- `support.html`: developer support.
- `styles.css`: shared responsive styling.
- `app-ads.txt`: add at the root using the exact authorized seller entries from AdMob.

## Adding a game
Create a dedicated directory under `games/`, add its information and applicable privacy policy and terms, then link its card from the homepage. Enable its Google Play download button once the real listing is available. List only confirmed upcoming titles and release dates.

## Deployment
GitHub Actions deploys the public user-site repository to GitHub Pages.

## Before publishing an app
Finalize its privacy disclosures based on actual SDK behavior, audience, data handling and retention. Confirm public support contact details, verify store links and validate the live website and root app-ads.txt file.

## Game catalog and icons
The homepage and individual game pages use horizontal scroll shelves with arrow buttons and native touch/trackpad scrolling. Add a card to the appropriate shelf; buttons automatically enable when more cards overflow. Replace `games/boardgalaxy/icon.svg` and files under `games/boardgalaxy/icons/` with your final artwork (or update image paths to PNG/WebP). Current SVGs are temporary letter-mark placeholders. For future games, add an icon in each game's folder, link the detail page, and add Google Play or Apple App Store links only for platforms with actual listings. The main catalog is not platform-specific.

## Screenshots
The BoardGalaxy detail page includes six labeled screenshot placeholders in a keyboard-accessible horizontal shelf. Put actual store screenshots in `games/boardgalaxy/screenshots/` and replace the placeholder block in each figure with an image (`loading="lazy"`, descriptive alt text, and optional link to the full-size image). Keep the figure caption. Use the same pattern for future games.

## Reusable game pages
Use `templates/game-page.html.txt` for the common header, footer, skip link and shared assets. Use the existing BoardGalaxy content sections as the reusable card and gallery pattern. See `templates/README.md`. Both Google Play and Apple App Store placeholders are non-clickable until actual listings become available.

## Data-driven build
Edit `games/<slug>/game.json` and add its assets and policies. Run `node scripts/build.mjs` from the repository root; GitHub Actions runs it before deployment. Shared templates generate the catalog and every game detail page. Set `upcoming: true` for upcoming titles; set store URLs when available. Optional arrays: screenshots (caption, image, alt), modes, facts, faq, changelog. Theme preferences are stored locally; no analytics added. Generated markup is static and readable without JavaScript. Do not edit generated game pages directly.
