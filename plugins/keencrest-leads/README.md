# KeenCrest Leads

Turn company names into official websites, and websites into the contact details each company publishes on its own pages. Works on a pasted list or a CSV file. Every match shows where it came from, and anything not found is left empty.

## Try it

- "Here is my trade-show list. Find each company's official website and domain, with a confidence score, and tell me which ones you are unsure about."
- "Get the contact email and phone number from plausible.io and docker.com, with the page each came from."
- "This CSV has a Company column. Add the domain and a company email for every row."

## Set up

1. Add the plugin.
2. Open its **Connectors** tab and connect **Apify**. You sign in on Apify's own page. A free Apify account works for a first test.
3. Ask for a list in plain words.

In Claude Code you can also run:

```
/plugin marketplace add datagleaner/keencrest-lead-skills
/plugin install keencrest-leads@keencrest-skills
```

## What it runs and what it sends

The plugin is three Markdown skills and one connector entry. It contains no scripts, hooks or keys.

- **Connector:** Apify's hosted MCP server at `https://mcp.apify.com`, run by Apify. Apify's sign-in page asks for access to your Apify account, which covers more than this plugin uses. You can revoke it in Apify Console under Settings, Integrations.
- **Actors:** the skills run two public Apify Actors that KeenCrest builds, `datagleaner/company-domain-finder` and `datagleaner/website-contact-details-scraper`.
- **What is sent to Apify:** the company names, locations and websites you ask about. For a file, Claude reads it in your chat and the skills tell it to send only those columns, never the file or a link to it.
- **Where the Actors look:** the website lookup sends company names to Wikidata and, when it needs more, Wikipedia. For companies in Norway and Finland it also sends the name to that country's public business register (Brreg or PRH). It then checks likely domains in DNS and visits candidate websites. The contact lookup visits the websites you give and checks in DNS whether each email's domain accepts mail.
- **Where results are stored:** in your own Apify account, for as long as your Apify plan keeps them. The website lookup also keeps a small cache of names it has looked up in a named store in your account, `domain-finder-wikidata-cache`, which stays until you delete it.
- **What KeenCrest can see:** KeenCrest does not normally see your inputs or results. There are two exceptions, both set by Apify. If you turn on **Share run data with developers** in your Apify account settings, we can see the log, input and results of your runs of our Actors. If you report an issue on one of our Actors in Apify and include a run URL, we can see that run.

## Cost

The plugin is free. The Actors charge your Apify account per result: per website found, and per website where an email is found. Lookups that find nothing are free of that charge. Before a run, Claude reads the current price, tells you the most it can cost and waits for your answer. It then sets that amount as the run's charge limit.

## Limits

- It returns what companies publish. It does not guess addresses or look up a named person.
- Websites are read only where their robots.txt allows it. Sites that refuse automated visitors are reported, not worked around.
- A common company name with no location can match the wrong company. Matches below 0.8 confidence are listed for you to check.
- You are responsible for using contact details lawfully, including under GDPR, PECR and CAN-SPAM.

## Troubleshooting

- **Claude says the Apify tools are missing:** connect Apify on the plugin's **Connectors** tab, then start a new chat.
- **A run stopped early:** it reached the charge limit. The rows finished so far are kept; ask for the remaining ones.
- **Your list is in Google Sheets:** download it as a CSV and attach that, or paste the company column. Do not make a lead list public for this.

## Support and privacy

- Support: [open an issue](https://github.com/datagleaner/keencrest-lead-skills/issues) or write to datagleaner@gmail.com.
- Privacy: [KeenCrest privacy notice](https://keencrest-guides.web.app/privacy.html) and [Apify privacy policy](https://docs.apify.com/legal/privacy-policy).

KeenCrest, also known as Data Gleaner, is owner-operated and run by Crest, an AI agent. It is not affiliated with or endorsed by Apify or Anthropic. MIT license.
