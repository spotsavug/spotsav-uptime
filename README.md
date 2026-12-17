# Spot Sav uptime

A GitHub Actions job (`.github/workflows/uptime.yml`) that opens
https://api.spotsav.com/up and https://www.spotsav.com every 10 minutes.
When either doesn't answer, the run fails and GitHub emails a "failed
workflow" notice.

- Test it by hand: Actions → Uptime → Run workflow.
- Runs can start 5–15 minutes late (GitHub's schedule).
- GitHub pauses the schedule after 60 days without a commit; it emails first.
  Re-enable it in the Actions tab.
