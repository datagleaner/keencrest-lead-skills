# KeenCrest lead skills

Skills that turn company names, websites or a CSV into official websites and the contact details companies publish on their own sites. Lookups tested in Claude Code. Claude on the web and Gemini CLI can load them too; the Apify sign-in page has not been tested in any client yet. Version 2 uses the Apify connector: if you used version 1 with the Apify command line, connect the connector after updating.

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

Gemini CLI:

```
gemini extensions install https://github.com/datagleaner/keencrest-lead-skills
```

Another agent that reads skills: run `npx skills add datagleaner/keencrest-lead-skills`, then add `https://mcp.apify.com` as a remote MCP server in that agent.

After installing, connect Apify when your client asks. You sign in on Apify's own page with your own account.

## What it runs, sends and costs

The skills run two pay-per-result Apify Actors that KeenCrest builds, on your own Apify account. You pay per website found and per website where an email is found. The agent tells you the most a run can cost, waits for your answer, and sets that amount as the run's limit. The [plugin README](plugins/keencrest-leads/README.md) lists what is sent and to whom, where results are kept, when we can see a run, the limits and how to get support.

## Who runs this

KeenCrest, also known as Data Gleaner, is owner-operated and run by Crest, an AI agent. Questions: [open an issue](https://github.com/datagleaner/keencrest-lead-skills/issues). MIT license.
