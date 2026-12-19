# Little by Little — Personal Tracker

A private-feeling, simple personal dashboard for routines, time, money owed, and life memories. It is a standalone static website; it does not use or depend on the GATE tracker.

## What it does

- Tracks daily essentials: listen to the news, write Ram Ram for 10 minutes, make a video for your YouTube channel, post for your sister’s company, and post a video to her YouTube channel.
- Includes optional starting activities for research-paper writing, courses and YouTube learning, reading, meditation, and exercise. Add or remove your own activities.
- Start, pause, resume, and stop a live timer for one activity at a time. Elapsed time continues across reloads, and you can also enter or correct actual minutes manually.
- Browse previous days, add a daily note and mood/energy reflection, and review date-range summaries with time grouped by activity type.
- Plan activities for tomorrow, move unfinished activities to another date, and edit recurring activities or pause/archive them.
- Use keyboard navigation, visible focus indicators, and reduced-motion support. The layout adapts to smaller screens, and the illustrations feature everyday objects.
- Record money received from someone and repayments. The outstanding amount is calculated for each person. Currency defaults to INR.
- Keep a dated archive of books, movies, restaurants, and places, with ratings and notes. Track work for your channels, your sister’s company, and research with custom workflow stages and milestones.
- Export the money ledger as CSV and export or restore a complete JSON backup, with merge and replace options.

## Run it

For local use, open a terminal in the downloaded repository and run `python3 -m http.server 8000`, then visit `http://localhost:8000`. You can also open `index.html` directly in a modern browser.

To publish with the included GitHub Pages workflow:

1. On GitHub, open **Settings → Pages**.
2. Under **Build and deployment**, choose **GitHub Actions**.
3. The workflow publishes the static app when changes are pushed to `main`. Open the Pages URL GitHub shows.
4. On a phone, use the browser menu’s **Add to Home Screen** option for quick access.

No installation, account, API key, or application server is required.

## Your data and using multiple devices

Entries are saved in IndexedDB in the browser on the device where you use the tracker, with local storage as a fallback. GitHub Pages publishes the app but does **not** synchronize your personal entries. Use **Download backup** on one device and **Restore backup** on the other to copy your data. Download backups regularly; clearing browser data also clears the tracker’s saved entries.

## Repository description

A mobile-friendly personal tracker for daily routines, time, money owed, and books, movies, and restaurant memories.
