# Changelog

## 2026-11-26 - Phone & address search

Phone and address search added (build 1.0.11+). One actor now covers all of FastPeopleSearch's search modes. Kept under version 1.0 so the build stays on the `latest` tag.

- New `mode` input: name (skip trace, as before), phone (reverse phone lookup / caller ID), or address (who lives here). The query list is read according to the chosen mode.
- Reverse phone resolves `/{AAA-BBB-CCCC}`; reverse address resolves `/address/{street}_{city-state}`. Both reuse the same Cloudflare bypass and the same detail parser, so every mode returns the full record (addresses, phones, emails, aliases, relatives, associates).
- A phone or address query that lands straight on one person's page is parsed directly, not only from a result list.
- Same pricing, unchanged: a base charge per search plus the main charge per full record returned.

## 1.0 (2026-11-25)

First release. Skip-trace / people-search by name on FastPeopleSearch.

- Input: one or more people as "Name, City, ST"; returns current and previous addresses, phones, emails, aliases, relatives and associates per match.
- Cloudflare bypass proven 2026-11-25: US residential IP + patchright (patched Playwright, defeats the CDP leak that stalls CF's managed challenge) + a headed browser under Xvfb + fresh-session retry. No API key, no login.
- Pay per event: a base charge per name searched, plus the main charge per full record returned.
