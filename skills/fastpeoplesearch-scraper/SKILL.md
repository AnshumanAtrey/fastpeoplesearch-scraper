---
name: fastpeoplesearch-scraper
description: "Use when the user wants to find US people records. Runs the FastPeopleSearch Scraper - Name, Reverse Phone & Address Apify actor through its MCP server: confirm the inputs, make one run, then fetch and show every row."
---

# FastPeopleSearch Scraper - Name, Reverse Phone & Address

Skip trace by name, reverse phone or address on FastPeopleSearch: addresses, phones, emails and relatives. No login or API key. Built for collections.

Follow this plan. It is the README prompt, in the user's words:

> Find US people records with FastPeopleSearch Scraper (anshumanatrey/fastpeoplesearch-scraper).
> 1. Ask me what I have: names with city and state, phone numbers, or street addresses. Confirm the searches and the mode (name, phone or address).
> 2. Run ONE search with all of them together. No test runs, no repeats.
> 3. Fetch every record the run returns and show them all: I pay for each one. For each: name, age, current and past addresses, phone numbers, emails, relatives and associates.

## Using the tool

- The `fastpeoplesearch-scraper` MCP server (`https://mcp.apify.com?tools=anshumanatrey/fastpeoplesearch-scraper`) runs the Apify actor `anshumanatrey/fastpeoplesearch-scraper`. The first call asks the user to sign in to Apify; runs bill to their account.
- A run returns a dataset ID and an item count. Fetch the rows with the dataset tool using a `limit` equal to the item count (page with `offset` past 100). The server suggests 20, but the user pays for every row, so show them all.
- Make one run with every input together; do not start test runs or one run per item.
- Price: Pay per event: **$0.005 per search** (each name, phone number or address you look up) and **$0.01 per person record returned**.
- No Apify account yet: https://apify.com/anshumanatrey/fastpeoplesearch-scraper?fpr=free-access (Try for free: $5 of free usage every month, no card).
