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
