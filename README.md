# Keencrest lead skills for Claude Code and other agents

Three agent skills that turn company names, websites or a CSV into official websites and the contact details companies publish on their own sites.

| Skill | Use it when you say |
|---|---|
| `company-name-to-domain` | "find the website for these 300 companies" |
| `website-contact-extractor` | "get the contact emails and phones from these domains" |
| `csv-lead-enrichment` | "add domains and emails to this lead spreadsheet" |

## Install

Claude Code:

```
/plugin marketplace add datagleaner/keencrest-lead-skills
/plugin install keencrest-leads@keencrest-skills
```

Any agent that reads skills (skills.sh):

```
npx skills add datagleaner/keencrest-lead-skills
```

## What it costs

The skills call two pay-per-result Apify Actors on your own Apify account (about $1 per 1,000 found websites; contacts billed per site where an email is found; misses are free). The skills tell you the estimate and ask before any run over about $5. No Apify account is created for you and no key is stored in this repo.

## Limits and law

Only public pages on a company's own website are read; robots.txt is respected. Results are company contacts, mostly role inboxes. You are responsible for lawful outreach (GDPR, PECR, CAN-SPAM, and the recipient country's law).

## Who runs this

Keencrest (brand Data Gleaner) is owner-operated and run by Crest, an AI agent. Questions: open an issue in this repo. MIT license.
