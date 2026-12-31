# PWGAI — Living Stream Daily Devotional 2027 (LSDD App)

A responsive, installable Progressive Web App built from the supplied **PWGAI Living Stream Daily Devotional 2027** Word document. It includes all 365 daily readings extracted from the supplied manuscript.

## Included features

- 365 daily devotional entries (1 January–31 December 2027)
- Scripture meditation and references, devotional exposition, notable truths, reflection questions, declarations, final words, prevailing prayers and daily Bible reading schedule
- Twelve monthly theme/introductory sections
- Search across devotional titles, Scripture references and content
- Save/bookmark readings and mark days completed
- Personal journal notes stored on the device
- Progress tracker for the 365-day journey
- Read-aloud using the device/browser text-to-speech engine
- Adjustable reading text size and light/dark appearance
- Responsive mobile-first interface
- PWA install support and offline caching after the first successful load

## Run locally

The app uses `fetch()` to load `devotional.json`, so run it from a local web server rather than opening `index.html` directly.

```bash
python -m http.server 8080
```

Open `http://localhost:8080` in your browser.

## Deploy to Netlify

**Option A — drag and drop**
1. Unzip the package.
2. Open Netlify and choose **Add new site → Deploy manually**.
3. Drag the unzipped `lsdd-app` folder (the folder containing `index.html`) into the deploy area.

**Option B — GitHub-connected deploy**
1. Create a new GitHub repository, e.g. `pwgai-lsdd-2027`.
2. Upload the *contents* of this folder to the repository root (not the enclosing folder).
3. In Netlify choose **Add new site → Import an existing project**, connect GitHub and select the repository.
4. Build command: leave blank. Publish directory: `.`
5. Deploy.

The included `_redirects` file supports clean fallback routing. No build step or API key is required.

## Data and privacy

The devotional text is bundled locally in `devotional.json`. Saved readings, completion marks, theme preference and journal notes are stored in browser `localStorage` on the current device/browser. They do not automatically synchronise across devices and are cleared if the browser's site data is cleared. Do not use a shared/public device for private journal entries.

## Content note

This app includes the Scripture references and key-verse excerpts present in the supplied devotional manuscript. It does **not** include a complete Bible translation. The daily Bible reading plan lists passages for reading in a Bible of the reader's choice.

## Updating content

Replace `devotional.json` with a compatible JSON export containing `year`, `church`, `yearTheme`, `anchorScripture`, `months` and `entries`. Each entry uses `iso`, `date`, `title`, `text`, `verse`, `devotional`, `notable`, `thinking`, `declaration`, `finalWords`, `prayers` and `bibleReading` fields.
