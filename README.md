# FastPeopleSearch Scraper - Name, Reverse Phone & Address

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-246DFF?style=for-the-badge)](https://apify.com/anshumanatrey/fastpeoplesearch-scraper?fpr=free-access) [![Add to Claude](https://img.shields.io/badge/Add%20to-Claude-D97757?style=for-the-badge)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=FastPeopleSearch%20Scraper&connectorUrl=https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Ffastpeoplesearch-scraper) [![API examples](https://img.shields.io/badge/API-examples-24292F?style=for-the-badge)](examples)

This repo is the public home of the [FastPeopleSearch Scraper - Name, Reverse Phone & Address](https://apify.com/anshumanatrey/fastpeoplesearch-scraper?fpr=free-access) actor on Apify: its docs, API examples in [`examples/`](examples), MCP setup and issues. The actor runs on Apify; its source code is private.
In Gemini CLI: `gemini extensions install https://github.com/AnshumanAtrey/fastpeoplesearch-scraper` (asks for your Apify API token). Links to apify.com on this page carry a referral code that credits the author.

Search FastPeopleSearch three ways and get the same full public people-search record back: skip trace a person **by name**, run a **reverse phone lookup** (caller ID) on a number, or a **reverse address** search to see who lives (and lived) somewhere. Each match returns current and previous addresses, phone numbers, email addresses, aliases, relatives and associates, pulled straight from FastPeopleSearch. No login, no API key, no browser extension.

It is built for the people who skip trace for a living: debt collectors, repossession agents, process servers, private investigators, real-estate wholesalers, and OSINT researchers.

**⚡ Start in 60 seconds**

**[1] → Get a free Apify account:** [Create account](https://apify.com/anshumanatrey/fastpeoplesearch-scraper?fpr=free-access) (referral link: it credits this actor's author and costs you nothing). $5 of free usage every month, no card.

**[2] → Connect it to your AI**, signed in with that same Apify account.

One click:

[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=FastPeopleSearch%20Scraper&connectorUrl=https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Ffastpeoplesearch-scraper) [![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-000000?style=for-the-badge&logo=cursor&logoColor=white)](https://cursor.com/en/install-mcp?name=fastpeoplesearch-scraper&config=eyJ1cmwiOiJodHRwczovL21jcC5hcGlmeS5jb20%2FdG9vbHM9YW5zaHVtYW5hdHJleS9mYXN0cGVvcGxlc2VhcmNoLXNjcmFwZXIifQ%3D%3D) [![Add to LM Studio](https://img.shields.io/badge/Add_to-LM_Studio-4338CA?style=for-the-badge&logo=lmstudio&logoColor=white)](https://lmstudio.ai/install-mcp?name=fastpeoplesearch-scraper&config=eyJ1cmwiOiJodHRwczovL21jcC5hcGlmeS5jb20%2FdG9vbHM9YW5zaHVtYW5hdHJleS9mYXN0cGVvcGxlc2VhcmNoLXNjcmFwZXIifQ%3D%3D) [![Add to Kiro](https://img.shields.io/badge/Add_to-Kiro-7C3AED?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTEyIDIuNWE3LjUgNy41IDAgMCAwLTcuNSA3LjV2MTAuNmwyLjUtMS42IDIuNSAxLjYgMi41LTEuNiAyLjUgMS42IDIuNS0xLjYgMi41IDEuNlYxMEE3LjUgNy41IDAgMCAwIDEyIDIuNXpNOS4zIDExLjVhMS4zIDEuMyAwIDEgMSAwLTIuNiAxLjMgMS4zIDAgMCAxIDAgMi42em01LjQgMGExLjMgMS4zIDAgMSAxIDAtMi42IDEuMyAxLjMgMCAwIDEgMCAyLjZ6IiBmaWxsPSJ3aGl0ZSIvPjwvc3ZnPg%3D%3D&logoColor=white)](https://kiro.dev/launch/mcp/add?name=fastpeoplesearch-scraper&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Ffastpeoplesearch-scraper%22%7D)

One command:

- ![Claude Code](https://img.shields.io/badge/Claude_Code-1_command-1F1A17?style=for-the-badge&logo=claude&logoColor=D97757) `/plugin install fastpeoplesearch-scraper --marketplace AnshumanAtrey/fastpeoplesearch-scraper` (the tool plus a skill with the plan below), or `claude mcp add --transport http fastpeoplesearch-scraper "https://mcp.apify.com?tools=anshumanatrey/fastpeoplesearch-scraper"`; then run `/mcp` to sign in
- ![Codex](https://img.shields.io/badge/Codex-1_command-111111?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTQgNmw2IDYtNiA2IiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjIuNiIgZmlsbD0ibm9uZSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2BPHBhdGggZD0iTTEyLjUgMThoNy41IiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjIuNiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8%2BPC9zdmc%2B&logoColor=white) `codex mcp add fastpeoplesearch-scraper --url "https://mcp.apify.com?tools=anshumanatrey/fastpeoplesearch-scraper"`, then `codex mcp login fastpeoplesearch-scraper`
- ![VS Code](https://img.shields.io/badge/VS_Code-1_command-0078D4?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTE3LjUgMi41IDkgMTAuMyA0LjcgNyAzIDcuOXY4LjJsMS43LjlMOSAxMy43bDguNSA3LjggMy41LTEuN1Y0LjJ6TTUgMTQuOVY5LjFsMyAyLjl6bTEyLjMgMS44TDEyIDEybDUuMy00Ljd6IiBmaWxsPSJ3aGl0ZSIvPjwvc3ZnPg%3D%3D&logoColor=white) `code --add-mcp '{"name":"fastpeoplesearch-scraper","type":"http","url":"https://mcp.apify.com?tools=anshumanatrey/fastpeoplesearch-scraper"}'`, then start it from MCP: List Servers and sign in
- ![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-1_command-1A56DB?style=for-the-badge&logo=googlegemini&logoColor=white) `gemini extensions install https://github.com/AnshumanAtrey/fastpeoplesearch-scraper`

By hand:

- **Claude**, if the button opens Connectors without a form: Add → Add custom connector → paste the URL below → Add → sign in to Apify
- ![ChatGPT](https://img.shields.io/badge/Add_to-ChatGPT-0F0F0F?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTQgNS41QTIuNSAyLjUgMCAwIDEgNi41IDNoMTFBMi41IDIuNSAwIDAgMSAyMCA1LjV2OGEyLjUgMi41IDAgMCAxLTIuNSAyLjVIMTBsLTUgNHYtNC4yQTIuNSAyLjUgMCAwIDEgNCAxMy41eiIgZmlsbD0id2hpdGUiLz48L3N2Zz4%3D&logoColor=white) Plugins → Add → Add custom MCP server → paste the URL below, OAuth → tick "I understand" → Create as a plugin → sign in to Apify (a work account may need its admin to allow custom servers)
- ![Perplexity](https://img.shields.io/badge/Add_to-Perplexity-1A7F8E?style=for-the-badge&logo=perplexity&logoColor=white) Computer → Plugins → Add custom → Import plugin from GitHub → paste `https://github.com/AnshumanAtrey/fastpeoplesearch-scraper` → sign in to Apify
- **Any other AI app:** add a remote MCP server with `https://mcp.apify.com?tools=anshumanatrey/fastpeoplesearch-scraper`
- **Apify AI or Apify's MCP server:** ask for `anshumanatrey/fastpeoplesearch-scraper` by its ID

**[3] → Paste this prompt**:

```text
Find US people records with FastPeopleSearch Scraper (anshumanatrey/fastpeoplesearch-scraper).
1. Ask me what I have: names with city and state, phone numbers, or street addresses. Confirm the searches and the mode (name, phone or address).
2. Run ONE search with all of them together. No test runs, no repeats.
3. Fetch every record the run returns and show them all: I pay for each one. For each: name, age, current and past addresses, phone numbers, emails, relatives and associates.
```

Pay per event: **$0.005 per search** (each name, phone number or address you look up) and **$0.01 per person record returned**.

🛠 Something off? [Open an issue](https://apify.com/anshumanatrey/fastpeoplesearch-scraper/issues/open?fpr=free-access) → we reply within hours.

## What you get per person

- Full name and age
- Current address (and how long they have been there)
- Previous addresses
- Phone numbers (often 5 to 10, landline and mobile)
- Email addresses
- Aliases / also-known-as names
- Relatives (with a link to each one's own record)
- Associates

One row per matching person, as structured JSON, CSV, Excel or via the API.

## How to use it

1. Pick a **Search by** mode: Name, Phone, or Address.
2. Enter one query per line, read according to the mode:
   - **Name:** `John Smith, Houston, TX` (city/state optional; name only searches nationwide)
   - **Phone:** `206-555-0142` (any format: `(206) 555-0142`, `2065550142`)
   - **Address:** `123 Main St, Houston, TX`
3. Set how many matching records to pull per query (a name or address can match many people; a phone usually one).
4. Run. Each person comes back as its own record.

## Why there is no "just use their API" version

FastPeopleSearch has no public API, geo-blocks non-US traffic, and sits behind Cloudflare. There is no endpoint to call. This Actor opens the site's own pages over US residential connections with the exact fingerprint of a current browser, asks over several connections at once, replaces each one that is turned away, and reads the public record off the page. That is the difference between this and the dead "scrapers" that just return a Cloudflare block page: this one is proven to return real records.

- Runs on built-in US residential proxies (no proxy setup from you).
- No account, no API key, no CAPTCHA solving on your side.
- Billed per search plus per full record returned, so you pay for data, not for blocked attempts.

## Use cases

- **Debt collection:** locate a current address and working phone from an old file.
- **Real-estate wholesaling:** skip trace absentee owners from a name and property address.
- **Process serving:** find where someone actually lives now, plus relatives who may know them.
- **Private investigation / OSINT:** build a contact graph (relatives, associates, aliases, address history) from a single name.

## How much does it cost to search FastPeopleSearch?

Pay per event: **$0.005 per search** (each name, phone number or address you look up) and **$0.01 per person record returned**. No start fee, no monthly fee, platform usage and the US residential proxy included. On paid Apify plans the Store discount lowers both:

| Event | Free and Starter plans | Scale plan | Business plan and above | When it fires |
|---|---|---|---|---|
| Name Searched | $0.005 | $0.0045 | $0.004 | Once per search the site answered, whether or not it matched anyone |
| Person Record Returned | $0.01 | $0.009 | $0.008 | Once per person record saved. Free when the person's own page could not be opened |

| Run | Charged | Price |
|---|---|---|
| One name, 5 records (the default) | 1 search + 5 records | $0.055 |
| One reverse phone lookup that finds its owner | 1 search + 1 record | $0.015 |
| A search that matches nobody | 1 search | $0.005 |
| A search the site refused on every connection | nothing | $0.00 |
| A person whose own page could not be opened | nothing for that row | $0.00 |
| No query given: the free example, John Smith in Houston, TX | nothing | $0.00 |

Apify's free plan includes $5 of monthly credit, which covers about 330 single-record lookups. Set **Records per search** lower to pay for fewer records on a common name. A maximum cost set on the run is kept: the run stops before a search or a person it does not cover, and says so.

## FAQ

**What is skip tracing?**
Skip tracing is the practice of locating a person's current whereabouts and contact information from partial identifiers (a name, an old address, a dead phone number). The term comes from "skipping" debtors; today it is used across collections, repossession, legal service, real estate and investigations.

**Is this FCRA-compliant?**
No. FastPeopleSearch is not a Consumer Reporting Agency and this data must not be used for employment, tenant, credit, insurance or any other FCRA-regulated decision. Use it for locating people and research only, within applicable law.

**What coverage does it have?**
United States. The data is US public-records aggregation (voter, property, phone and address records), the same source FastPeopleSearch shows on its site.

**How accurate is it?**
It returns exactly what FastPeopleSearch publishes, parsed in full. People-search data is best-effort public records: current address and recent phones are usually strong, older entries less so. Pulling several matches per name helps you pick the right person by age, city and relatives.

**Can it do reverse phone or reverse address lookups?**
Yes. Set **Search by** to Phone for a reverse phone lookup (caller ID), or Address to see who lives at a location. All three modes return the same full record: addresses, phones, emails, aliases, relatives and associates.

---

Part of a people-intelligence line of Apify Actors. Private source; the data belongs to its respective owners.
