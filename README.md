# keep-green

Automated daily activity for my GitHub contribution graph.

- `.github/workflows/keep-green.yml` runs every day at 04:30 UTC (10:00 IST) and makes 1 to 4 commits to `activity.log`.
- You can also trigger it by hand from the **Actions** tab (Run workflow).
- Commits use the GitHub noreply address, so they count toward the graph.
