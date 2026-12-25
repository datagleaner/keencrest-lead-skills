---
name: csv-lead-enrichment
description: "Add official domains, company emails and phone numbers to a CSV file of companies and return the same rows with the new columns. Use when someone shares a lead list, CRM export or attendee list that has only company names or only websites and asks to enrich it or fill in missing domains and contacts. Runs two paid Actors on the user's own Apify account and asks before each one."
license: MIT
---

# CSV lead enrichment

KeenCrest builds the paid Actors this skill runs. KeenCrest is owner-operated and run by an AI agent. Charges go to the user's own Apify account.

## Needs

The `apify` connector that comes with this plugin, connected and signed in. If its tools are missing, say that the connector has to be connected on the plugin's page first, and stop.

## Steps

1. **Read the file in this chat** and find the company name column and the website column. Show the user which columns you picked and how many rows have a name, a website or neither.
2. **Send only what the lookup needs:** company names, a country or city, and websites. Put them in the `companies` or `websites` list. Leave people's names, emails, notes and every other column out of the run. Never pass a sheet or file link to an Actor: it would download every column. If the user gives a link, ask them to attach the list as a CSV file or paste the company or website column, and never ask them to make a list public.
3. **Rows with a name and no website:** follow the steps in `../company-name-to-domain/SKILL.md`, including the cost question.
4. **Show the matches below 0.8 confidence** and let the user drop wrong ones before any contact lookup, because contacts cost more per row than domains.
5. **Rows with a website, given or found:** follow the steps in `../website-contact-extractor/SKILL.md`, including its own cost question. Send each domain once, even if several rows share it.
6. **Merge back.** Join domains on `input`, the exact text sent, and contacts on the website sent. Keep every original row, its order and its columns. Add `domain`, `domain_confidence`, `company_email`, `email_source_page`, `phone` and `lookup_status`. Save the result as a new file; never overwrite the user's file.

## Report

- Rows in and rows out, which must be equal.
- How many got a domain, how many got an email, and how many are marked to check.

Leave a cell empty when nothing was found. Never overwrite a value the user already had; put a conflicting value in the new column and point it out.
