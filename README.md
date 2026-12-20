# Little by Little

A simple daily tracker that works offline and installs on your phone. No account, no server.

**Today** – routines and one-off tasks in one list, a timer on any item, a day note and mood, unfinished tasks roll forward automatically. Use ‹ › to plan other days.
**Money** – who you owe, repayments, "Repaid all", CSV export.
**Memories** – books, movies, restaurants, places with ratings.
**Insights** – completion, time and consistency for 7/30/90 days; manage routines, currency and backups.

## Use
Push to `main`, then in **Settings → Pages** choose **GitHub Actions**. Open the Pages URL on your phone and use **Add to Home Screen**.
Locally: `python3 -m http.server 8000`.

## Your data
Stored in your browser (localStorage). It is not synced between devices. Use **Insights → Download backup** and **Restore backup** to move it; the app reminds you every 14 days. Backups from the earlier version import automatically.
