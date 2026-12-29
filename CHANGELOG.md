# Changelog

## 2026-12-29 - Lower prices, faster searches

- New prices: $0.01 per person record (was $0.10) and $0.005 per search (was $0.03). A name with 5 records costs $0.055 instead of $0.53.
- Every page is now asked for in several different ways at the same time, and a run uses more of what works at that moment. What Cloudflare lets through changes by the hour, so no search depends on one kind of connection any more.
- Tested on December 29 with 25 random names and cities: every search came back complete, all 150 pages read, about a third faster than the version before.
- When the site refuses every connection, the run now gives up after about a minute, with a row for every search it could not read. Still not charged.
- One real search now runs on this Actor every day, so a change on the site's side is noticed the same day.
- Same inputs, same output fields.

## 2026-12-29 - Working again after Cloudflare's late December change

Between December 24 and 29 many searches failed with "turned away all 40 US connections" (never charged). Cloudflare had started to check almost every connection on its first request. Fixed.

- A connection under check now asks again instead of being dropped, and every search asks from mainland US and Puerto Rico home addresses at the same time.
- Tested on December 29 with random names and cities: 18 of 18 searches came back complete, all 198 pages read.
- "Houston, Texas" and "Houston, TX 77002" now work like "Houston, TX". A state written in full used to lose the city: a name search then covered the whole state, and an address search found nobody.
- Same inputs, same output fields, same prices.

## 2026-12-23 - Working again, and faster

FastPeopleSearch started refusing every connection in early December, so searches came back as "Blocked by Cloudflare" rows (never charged). Fixed.

- Pages are now read directly with a current browser's fingerprint over US residential connections, without starting a browser: a name with 5 records takes seconds instead of minutes.
- A connection the site accepts is kept for the whole run; when one is turned away, fresh ones are tried at once.
- When the site refuses every connection, the run now ends as failed with a clear message, instead of succeeding with nothing but "blocked" rows. Nothing is charged.
- The current address is now read for everyone. About a third of records came without it, although the page showed it.
- A person whose own page could not be opened is no longer charged as a full record.
- A run with a maximum cost now stops cleanly when it is reached and says so.
- Same inputs, same output fields, same prices.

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
