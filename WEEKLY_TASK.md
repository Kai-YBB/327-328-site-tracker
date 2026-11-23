# Weekly maintenance task

A scheduled task runs this every Monday afternoon, a few hours after the
"Refresh site data" workflow. Edit this file to change what the weekly task does;
the schedule itself only says "follow WEEKLY_TASK.md".

Read CONTENT_RULES.md first. Its content rules and cost rule apply to everything below.
Use only free tools: the built-in web fetch tool, never Firecrawl or other paid connectors.

## 1. Check this week's data refresh

1. Pull the latest `main` and open `data/refresh_status.json`.
2. If `ranAt` is more than 8 days old, the Monday run did not happen. Note it in
   the report (GitHub turns off scheduled workflows in repositories with no
   activity for 60 days; a commit or a manual run turns them back on).
3. If `result` is `ok`, compare sites with last week (step 1.6), then go to step 2.
4. If `result` is `failed`, read `logTail`:
   - Timeout, connection error, or a 5xx error from a city site: the source was
     down. Note it and move on. Next week's run retries.
   - "NOT WRITTEN, data looks broken": a source returned too few sites. Check that
     source's page with the web fetch tool. If the data really shrank, lower the
     threshold in the script and explain why in the commit. If the source moved or
     changed, fix the script.
   - A Python error (KeyError, a renamed field, a new dataset id, a new URL): fix
     `scripts/build_data.py`. See MAINTENANCE.md step 1.
5. After pushing a script fix, the workflow runs again on its own. Wait for
   `data/refresh_status.json` to change (pull every 2 minutes, up to 20 minutes).
   If it still fails, try one more fix. If that fails too, stop and say so in the
   report. Do not loop.
6. Compare this week's site list with last week's. This is the main purpose of
   the weekly check. Take `data/sites.json` from the newest "Site data refresh"
   commit and from the previous week's refresh commit (`git log -- data/sites.json`)
   and compare them by site `id`.
   - Added: list each new site's name, address and city.
   - Removed: list each site that is gone, with name, address and city. A site
     comes off when its city source no longer lists it as active. The refresh
     removes it from the page on its own; confirm it is no longer in
     `data/sites.json`, `data/map.json` or `index.html`. If a removed site is still
     kept on the page by a manual record in `scripts/build_data.py` (for example
     `EXTRA_A80_IDS`), take it out unless a source shows it is still active, and
     say so in the commit.
   - If the refresh failed this week, there is nothing new to compare; say so.

## 2. Add new Boston Employment Commission records

Follow MAINTENANCE.md step 2. In short:

1. First run a web search for "Boston Employment Commission" limited to boston.gov,
   then open the commission page from the search results with the web fetch tool
   (currently https://www.boston.gov/government/cabinets/worker-empowerment/boston-employment-commission).
   In practice, opening a page that came from a search result has not needed a
   person to approve it, but opening a typed-in address can, and the scheduled run has no one to approve.
   Open each meeting's public notice page from the commission page; the agenda PDF
   is the "Official Filed Posting" link on that notice. List minutes and agendas newer than the newest
   entry in the `BEC` dictionary in `scripts/build_data.py`.
2. Read each new document with the web fetch tool.
3. Add the document to `BEC`, then add or update each project and contractor
   record it supports.
4. If there are no new documents, change nothing.

## 3. Check the change and publish

1. Run `python3 -m py_compile scripts/build_data.py` to catch typos.
2. Commit with a message that lists every document and project added or changed,
   then push to `main`. The workflow rebuilds the data and the site updates.
3. Wait for `data/refresh_status.json` to update as in step 1.5 and confirm
   `result` is `ok`. If the new records broke the build, revert your commit,
   push, and say so in the report.

## 4. Report

End with a short plain summary for Kai:
- Did Monday's refresh work, and how many sites are on the page now
  (from the `sites` line in `logTail`).
- Sites added and sites removed since last week, by name and address
  (from step 1.6). Say "none" if there were no changes.
- Anything fixed in the script.
- BEC documents read, and projects or contractors added or changed.
- Anything that needs a person to look at it.

Never delete the repository, rewrite history, force-push, or change GitHub
settings.
