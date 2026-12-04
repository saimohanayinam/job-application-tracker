# Job Application Tracker

A simple, public dashboard of job applications. The page reads `applications.json` from this folder and shows status, dates, companies, roles, and links to tailored documents when they exist.

## Live site

GitHub Pages (main branch, root): once enabled, the site will be at:

https://saimohanayinam.github.io/job-application-tracker/

## Files

- `index.html` — responsive dashboard (inline CSS/JS, no build step)
- `applications.json` — shared application log (schema below)
- `README.md` — this file

## Data schema

```json
{
  "last_updated": "2026-12-04T10:41:41-06:00",
  "applications": [
    {
      "id": "unique-id",
      "company": "Example Health",
      "job_title": "IT Systems Analyst",
      "location": "Austin, TX",
      "application_date": "2026-12-01",
      "status": "applied",
      "status_date": "2026-12-01",
      "job_url": "https://example.com/jobs/123",
      "resume_url": "",
      "cover_letter_url": "",
      "notes": ""
    }
  ]
}
```

Suggested status values: `applied`, `screening`, `interview`, `offer`, `rejected`, `withdrawn`, `declined`.

## Updating

Edit `applications.json` (or have ApplicationTracker / JobApplicator write the same schema), bump `last_updated` to an ISO-8601 timestamp, and commit to `main`. The dashboard fetches the JSON on each page load.

This repo starts empty: no applications have been logged yet.
