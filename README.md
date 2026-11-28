# FastPeopleSearch Scraper - Name, Reverse Phone & Address

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-246DFF?style=for-the-badge)](https://apify.com/anshumanatrey/fastpeoplesearch-scraper) [![Add to Claude](https://img.shields.io/badge/Add%20to-Claude-D97757?style=for-the-badge)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=FastPeopleSearch%20Scraper%20-%20Name%2C%20Reverse%20Phone%20%26%20Address&connectorUrl=https%3A%2F%2Fmcp.apify.com%3Ftools%3Danshumanatrey%2Ffastpeoplesearch-scraper) [![API examples](https://img.shields.io/badge/API-examples-24292F?style=for-the-badge)](examples)

This repo is the public home of the [FastPeopleSearch Scraper - Name, Reverse Phone & Address](https://apify.com/anshumanatrey/fastpeoplesearch-scraper) actor on Apify: its docs, API examples in [`examples/`](examples), MCP setup and issues. The actor runs on Apify; its source code is private.
In Gemini CLI: `gemini extensions install https://github.com/AnshumanAtrey/fastpeoplesearch-scraper` (asks for your Apify API token).

Search FastPeopleSearch three ways and get the same full public people-search record back: skip trace a person **by name**, run a **reverse phone lookup** (caller ID) on a number, or a **reverse address** search to see who lives (and lived) somewhere. Each match returns current and previous addresses, phone numbers, email addresses, aliases, relatives and associates, pulled straight from FastPeopleSearch. No login, no API key, no browser extension.

It is built for the people who skip trace for a living: debt collectors, repossession agents, process servers, private investigators, real-estate wholesalers, and OSINT researchers.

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

FastPeopleSearch has no public API, geo-blocks non-US traffic, and sits behind Cloudflare. There is no endpoint to call. This Actor reaches the data the only way that actually works: a real browser on a US residential connection that clears Cloudflare the way a human visitor does, then reads the public record off the page. That is the difference between this and the dead "scrapers" that just return a Cloudflare block page: this one is proven to return real records.

- Runs on built-in US residential proxies (no proxy setup from you).
- No account, no API key, no CAPTCHA solving on your side.
- Billed per search plus per full record returned, so you pay for data, not for blocked attempts.

## Use cases

- **Debt collection:** locate a current address and working phone from an old file.
- **Real-estate wholesaling:** skip trace absentee owners from a name and property address.
- **Process serving:** find where someone actually lives now, plus relatives who may know them.
- **Private investigation / OSINT:** build a contact graph (relatives, associates, aliases, address history) from a single name.

## How much does it cost to search FastPeopleSearch?

Pay per event: **$0.03 per search** (each name, phone number or address you look up) and **$0.10 per person record returned**. No start fee, no monthly fee, platform usage and the US residential proxy included. On paid Apify plans the Store discount lowers both:

| Event | Free and Starter plans | Scale plan | Business plan and above | When it fires |
|---|---|---|---|---|
| Name Searched | $0.03 | $0.027 | $0.024 | Once per search the site answered, whether or not it matched anyone |
| Person Record Returned | $0.10 | $0.09 | $0.08 | Once per person record saved |

| Run | Charged | Price |
|---|---|---|
| One name, 5 records (the default) | 1 search + 5 records | $0.53 |
| One reverse phone lookup that finds its owner | 1 search + 1 record | $0.13 |
| A search that matches nobody | 1 search | $0.03 |
| A search Cloudflare blocked on every retry | nothing | $0.00 |
| No query given: the free example, John Smith in Houston, TX | nothing | $0.00 |

Apify's free plan includes $5 of monthly credit, which covers about 38 single-record lookups. Set **Records per search** lower to pay for fewer records on a common name.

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
