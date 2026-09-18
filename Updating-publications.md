# Updating publications

Publications are fetched automatically from ORCID once a month. Each new paper opens as a GitHub issue for the team to review before it appears on the website.

## Reviewing a new publication

1. Go to the **Issues** tab on GitHub
2. Filter by label **publication: pending** — these are papers waiting for review
3. Open an issue and check the citation details
4. Replace the **publication: pending** label with one of:
   - **publication: approved** — the paper will be added to the website
   - **publication: rejected** — the paper will be permanently excluded
5. Close the issue. GitHub asks how to close it: pick **Close as completed**
   for an approved paper, or **Close as not planned** for a rejected one.
   Either choice is fine, because only the label decides what happens.
   Always set the label before closing, since the label is what starts the
   update.

The website updates automatically within a few minutes of approving.

## If a paper is missing

Papers are fetched from ORCID profiles. If something is missing:

- Check that the paper is listed on your ORCID profile at [orcid.org](https://orcid.org)
- If it is not there, add it via your ORCID account — it will be picked up in the next monthly fetch
- For papers that cannot be added to ORCID, contact the site maintainer to add them manually

## When are new papers fetched?

Automatically on the 1st of every month. You can also trigger a manual fetch from the **Actions** tab on GitHub: select **Fetch publications** and click **Run workflow**.

## Removing a paper from the list

Open `publications.bib` in the repository, find the entry for the paper (each entry starts with `@article{` or similar and ends with a closing `}`), delete the whole block, and save. Then re-render the site locally and push.

If you want to make sure the paper is never re-added by the automation, also label its GitHub issue as **publication: rejected** (or open a new issue for it and reject it).

## Who is included?

All lab members listed in `members.csv` in the repository with an ORCID ID. Only papers published on or after each member's join date are included.
