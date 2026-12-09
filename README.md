# Cyclone Kaani Monitor

A bilingual (English / Dhivehi) static landing page for cyclone information, official source links, a schematic monitoring graphic, and general precautionary guidance.

## Important data and safety note

This project does **not** connect to a live weather feed and is **not** an official warning or emergency service. The monitoring graphic is illustrative; it does not show a real cyclone position, forecast, or track. Use current advisories from the Maldives Meteorological Service, NDMA, and local authorities for decisions and emergency instructions.

## Preview locally

Open `index.html` in a browser. The page uses plain HTML, CSS, and JavaScript; there are no build steps or third-party dependencies. The language switch remembers the selected language in the browser when local storage is available.

## Publish with GitHub Pages

1. Open this repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and `/ (root)`, then save.
4. After the Pages deployment completes, open the URL shown in the Pages settings.

For a real-time tracker, connect a maintained official data source, display its source and update timestamp, validate data before plotting, and keep a clear fallback to official advisories. Do not present illustrative or stale data as live information.
