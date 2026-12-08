---
name: project-dump-truck
description: "Van Alstyne TX dump trailer and hauling business: business model, the 299 lb CDL finding, cost model, trailer scraper, customer leads and Ram financing"
metadata:
  node_type: memory
  type: project
---

Merged 2026-12-07 from 2 memories: project_dumptruck_business_buildout, project_dump_truck_business.

## project_dumptruck_business_buildout

Summary: Van Alstyne TX hauling cost model, scraper, leads, Ram financing
Origin session: b2013cb2-4779-4a74-ad01-d910345c66d3
Modified: 2026-08-21T07:56:45.722Z

**Summary moved from the memory index (2026-11-08):** DumpTruckBusinessBuildout repo state — Van Alstyne TX dump trailer/hauling business cost model, trailer scraper, customer leads, confirmed Ram financing

Repo: `~/repos/DumpTruckBusinessBuildout` (private, github.com/JoshuaZayne/DumpTruckBusinessBuildout).
A sourced costing/pricing/econometric model (not a business plan) for a dump
trailer / debris hauling business based in Van Alstyne, TX, 70-mile radius.
Every figure carries a confidence level + source. Full detail lives in the
repo's own README.md and TODO.md — read those first; this memory only tracks
what a future session can't re-derive from the repo alone.

**CDL finding**: the tow truck's published GCWR (32,720 lb) puts it over the
Class A CDL line with ANY trailer over 10,000 lb — the only non-CDL paths are
a ≤10,000 lb bumper-pull trailer, or a Ford F-600 straight truck (no trailer
combination at all). See `documentation/regulatory/motor_carrier/CDL_THRESHOLD_DECISION_MEMO.md`.

**Ram 3500 financing is CONFIRMED (2026-08-18)**: $88,000 final price,
$1,502/month for 60 months at 5% APR. This replaced an earlier $1,600/mo
estimate everywhere it appeared — `configuration/business/vehicle_and_equipment.yaml`
(`ram_3500_limited_mega_cab_srw` entry, now has `annual_interest_rate` /
`loan_term_months` / `monthly_payment_dollars` fields on the `TowVehicle`
dataclass), and 3 analysis scripts
(`compare_f600_financed_versus_ram_trailer.py`, `build_balance_sheet.py`,
`run_fleet_scale_1_to_50.py`). If the user renegotiates these terms again,
all 4 locations need updating together — grep for `RAM_MONTHLY_PAYMENT` and
`monthly_payment_dollars` to find them all.

**Trailer price scraper**: `scraper_trailers/` (lean port of
`~/repos/RamMegaCabDataScrapper`'s engine — no ML trees, no bandit learning,
no tangle.py literate-source build). Targets two specs: gooseneck
~20ft/wide(8-8.5ft)-deck dump trailers, and dump trailers with side
bins/toolbox (any hitch). 3 entry scripts:
- `scrape_dump_trailers.py` — curated marketplaces (Craigslist works via
  `www.craigslist.org/search/area/<city>?cat=sss&query=...`, the RAM scraper's
  old subdomain scheme is retired; Commercial Truck Trader + Equipment Trader
  work via `browser_fetch.py`, a stealth-patched Playwright tier
  [`--disable-blink-features=AutomationControlled` + `navigator.webdriver`
  patch + 6s wait beats their AWS WAF wall] plus a `jrwcap.com` financing-
  widget data extractor; eBay Motors is IP-reputation-blocked at the
  datacenter level, not a JS/WAF wall — needs a residential proxy/paid
  unlocker to ever work, not attempted).
- `build_dealer_network.py` — nationwide trailer-dealer discovery. PJ
  Trailers/Big Tex Trailers/Diamond C Trailers all run an OPEN,
  unauthenticated WordPress "WP Store Locator" API
  (`<domain>/wp-admin/admin-ajax.php?action=store_search&lat=&lng=...`);
  queried from every US state capital -> 526 real dealers in
  `data/reference/trailer_dealers/dealer_network.csv`. 12 other manufacturers
  tested don't use this plugin (would need individual investigation to add).
- `scan_dealer_network.py` — probes each dealer's own site for inventory
  (concurrent, generic card harvester). Live result 2026-08-18: 2,550 priced
  listings across 494 dealers, 9 real target-spec matches.

4 real bugs found + fixed via LIVE testing, each with a regression test:
cross-query dedupe missing across sources; the Trader Interactive financing-
widget path is per-site (`jrwcap.com/trader` vs `/equipmenttrader`, not one
fixed path); `_card_blob`'s fallback attached the SAME price to every listing
on a page when no clean single-card region existed (ported back a safety
check the RAM scraper has that got dropped when trimming); and a "no unit +
value>12 means inches" heuristic broke the far-more-common "7x14" (both feet)
notation. 70/70 tests passing.

**Customer leads**: `data/reference/customers/potential_customers.csv` (12
rows, matches the `CustomerSegment` enum in `domain/service_lines.py`), now
enriched with EBITDA/board/sales-contact columns. Highland Homes is flagged
`existing_personal_relationship` — they are building the user's own house
(see [[project-thicket-hill-highland-dispute]]) and are the single best lead on the
list. Harris Builders has a real named contact (owner Mike Harris) + local
phone + PO box — the best cold-call lead. EBITDA/board are honestly
`not_publicly_available`/`not_applicable` for 11 of 12 rows (private
companies) — no numbers invented; K. Hovnanian's NATIONAL PARENT (Hovnanian
Enterprises Inc, NYSE: HOV) has real, SEC-sourced FY2025 EBITDA ($226.4M) and
board data, clearly labeled as parent-level, not the local Rolling Ridge
community. No LinkedIn scraping (ToS). Two real reclassifications found while
enriching: Gravel Monkey (646 = NYC) and Mulch Mound (513 = Cincinnati) are
national multi-market brands operating locally, not local competitors as
first assumed; Crew Junk Removal's own site discloses it's a lead-gen
referral aggregator ("all service providers are independent"), reframing it
as a possible partner channel rather than a hauling rival.

**Phase 3 (2026-08-18 evening)**: MAXX-D Trailers added to the dealer
network via a second locator platform (LDV/`vnext.locator.js`, one-shot
`/location/getjsonalllocations` GeoJSON feed, `[lat, lng]` order not
standard `[lng, lat]`) behind Cloudflare — needs `browser_fetch.py`'s
Playwright tier, not plain `requests`. Network now 683 dealers (was 526).
MAC Corporation (maccorp.com, Indianapolis roll-off/waste equipment mfr,
also Cloudflare-gated) contact found: 317-545-3341 / 1-800-447-5205 /
customerservice@MACCorp.com — for a custom flatbed-over-wheel-wells
roll-off trailer inquiry.

**Real finding on trailer-hit yield**: the bottleneck is classification, not
dealer count. Baseline run: 3,631 real priced listings, only 8 matched the
target spec (0.2%) because `filter.py` requires an explicit "gooseneck"
text hint and only 257 listings had one. `extract.py` already has the fix
(`enrich_listing_from_detail_page`, built for Trader Interactive) but
`dealer_site_scraper.py` never calls it — visiting each listing's own
detail page (not just the search-card text) is the highest-leverage
untaken change.

**Contracts**: added `contracts/templates/commercial_hauling_services_agreement.md`
(customer-facing MSA, Company hauls FOR a commercial counterparty — distinct
from the existing rental and owner-operator-contractor templates). Trip-fee
+ disposal-pass-through pricing, sourced from `disposal_sites.csv`'s 121 RDF
rate ($52/ton) and shingle surcharge ($150), not fabricated. Exhibit A maps
the 4 customer segments to which rate lines matter most. Discovered
`build_contract_documents.py` had never actually been run — `python-docx`/
`reportlab` were missing from `requirements.txt` entirely; installed +
added. All 3 templates now build clean to Word/PDF, 141/141 tests passing.

**CDL study sheet**: `documentation/regulatory/motor_carrier/CDL_ACQUISITION_AND_STUDY_GUIDE_2026-08-18_231839.md`
— real Texas CLP→ELDT→knowledge tests→14-day hold→skills test→CDL path,
sourced live from dps.texas.gov (CDL/CLP knowledge tests went English-only
2026-06-01). `gh search repos` for CDL study guides came up empty (every
result 0-1 stars) — flagged as genuinely not useful rather than padded in.
Note the tension this pivot creates with `CDL_THRESHOLD_DECISION_MEMO.md`
(written specifically to justify staying non-CDL) — getting a CDL is a
legitimate reversal that unlocks 25,000+ lb gooseneck trailers, but the user
needs to consciously pick one path before buying a trailer.

**Phase 4 (same evening, "improve the code and output" -> "do all")**: 5 more
fixes, all tested. GVWR regex had the same digit-count bug as the length
regex (bare "25900 GVWR" misparsed). Added `distance_miles_from_home_base`
to every trailer listing (real dealer lat/lng already in the CSV, more
accurate than city lookup). Added non-destructive cross-dealer duplicate
flagging ("Also listed at" column). Added `check_dealer_reachability.py`
(site_status: ok/dns_or_ssl_failure/http_error/timeout, only the first is
skipped on future scans, nothing ever deleted). Added Load Trail as a THIRD
dealer-locator platform (`api_search` action on the same admin-ajax.php WP
Store Locator uses, found by reading the dealer-search plugin's JS, backed
by mydealertrack.net). **Final result: dealer network 526 -> 897 dealers,
target-spec matches 8 -> 165 (20.6x) this session** — and critically, the
enrichment fix ALONE (not more dealers) drove 12 -> 128 of that, confirming
classification was the real bottleneck, not coverage. Real secondary find:
"Also listed at" surfaced dealer-name-variant duplicates in the network CSV
itself ("Truck Country, LLC" vs "Truck Country LLC") — not fixed, flagged
as the next dealer-list-quality candidate.

Full build log: [[roadmap]] at
`~/repos/CodeMapping_Brain/content/roadmaps/2026-08-18_014952_dump-truck-trailer-scraper-and-leads.md`.

## project_dump_truck_business

Summary: business model and the 299-lb CDL finding
Origin session: f19d5582-3a75-4095-a4c3-e99e11bce98c

**Summary moved from the memory index (2026-11-08):** DumpTruckBusinessBuildout repo - Van Alstyne TX dump trailer business model, and the 299-lb CDL finding that blocks the original plan

Private repo **JoshuaZayne/DumpTruckBusinessBuildout**, local at `C:\Users\ohjos\DumpTruckBusinessBuildout`.
Costing/pricing/econometric model for a dump trailer + material delivery + debris hauling business
based in **Van Alstyne TX** (Grayson County), 70-mile radius. Started 2026-07-14.

**Constraints the user set:** non-CDL now / CDL later; under $25k startup capital; owner-operator
driving first, hire later; Ram 3500 is a mixed business+personal unit. Also asked for a 100%-business-use
model, and a 15+ trailer comparison table (delivered: 27 trailers).

## THE BLOCKING FINDING (the whole point of the repo)

The **non-CDL plan does not work**, and the margin is **299 pounds**. A real dealer build sheet
(VIN `3C63RRPL6TG166439`) puts the Ram 3500 **Limited Mega Cab 4x4 HO Cummins SRW** at
**GVWR 12,300 lb / payload 3,710 lb** — NOT the 11,700 lb a generic "Ram 3500 SRW" lookup returns.

    12,300 (truck) + 14,000 (standard gooseneck dump) = 26,300 lb
    Texas Class A CDL threshold                       = 26,001 lb

**Largest non-CDL trailer behind this truck = 13,700 lb.** Every gooseneck dump marketed as "14K" is
stamped at or above 14,000 (Big Tex "14GX" = 15,900; PJ "14K Low-Pro" = 15,400 — always plan off the
STAMPED rating, never the model name).

**Unresolved second problem:** 49 CFR 383.5 defines GCWR as the *manufacturer's label value when
displayed*. This truck's label reads **31,960 lb**. Under a strict reading, ANY trailer over 10,000 lb
requires Class A regardless of the sum. Texas DPS commonly applies sum-of-ratings instead. **Two
defensible readings, opposite answers, same truck.** Only a trailer rated **<= 10,000 lb** is safe
under both (it fails the "in excess of 10,000 lb" prong). Documented, not guessed.

## Other load-bearing findings

- **The truck is a bad hauling platform.** 3,710 lb payload, ~3,100 lb eaten by gooseneck pin before
  any cargo. The 23,000 lb tow rating is unreachable — you run out of bed before you run out of engine.
- **Bigger trailers carry LESS behind it.** 14k → 4.9 tons; 21k → 4.6; 26k → 3.1. Tare eats the fixed
  pin budget. The $34k Diamond C WDT yields **1.8 usable tons** = $18,504/ton of capacity.
- **Only 2 of 27 catalogued trailers are non-CDL** behind this truck.
- **A Ford F-600 (22,000 GVWR single vehicle) carries 7.3 tons with NO CDL** — more than the gooseneck
  path carries WITH one, and no combination-rating question at all. ~$62k used, over budget; financing
  it is the highest-value unmodeled variant.
- **Rock weighs out at ~46% box volume; mulch cubes out at ~35% payload.** For aggregate, box size is
  nearly irrelevant — only payload matters.
- **McCraw Landscape Supply is at 15048 US-75, IN Van Alstyne** (903-482-5649) — zero deadhead. Price
  list not published; that call is the highest-leverage action available.
- **Grayson County Bid 2023-06** = real submitted local hauling bids, **$0.209–0.320/ton-mile**. Best
  pricing anchor found. Roll-offs at **$370–695 / 20yd week** are the hard ceiling on debris pricing.
- **Sherman gives residents FREE curbside brush pickup** — hard price floor inside city limits.
- **Builders pay in 56–96 days** (five independent surveys agree; 5% pay on time). Three unpaid builder
  invoices = insolvency on one trailer. Do vendor paperwork now, take the work after a credit line.
- Diesel Sherman-Denison **$4.458/gal, up 46% YoY** — do not use last year's fuel price.

## Repo conventions

- **No abbreviations in code** (user requirement): `density_pounds_per_cubic_yard_nominal`, never `dens`.
- **Every price carries `confidence` + `source_url`.** confirmed_published / estimated_from_comparables /
  unverified_placeholder. Nothing is presented as fact that isn't.
- **No elasticity is measured** — all reasoned priors, labeled as such.
- Legal thresholds are constants, never tuned to make a scenario work.
- Paths resolve by walking up from the source file (cross-device per [[feedback_cross_device_paths]]).
- Run: `py -3.12 analysis/scripts/run_scenario_comparison.py` and `build_trailer_comparison_table.py`.
  Python 3.9 is on PATH but is too old — use `py -3.12`.

## Disposal sites (16 in `data/reference/locations/disposal_sites.csv`)

- **121 RDF, Melissa — $52/TON, 1-ton min, ~13 mi.** Closest Type I, card at gate, **no account
  needed**. Archive-verified. **+$150 PER LOAD for shingles** — that surcharge dominates roofing work.
- **TASWA, Whitesboro — $47.60/TON, $45 min, ~37 mi.** Cheapest per-ton. Two agents concur.
- **Big City Crushed Concrete, Sherman — FREE clean concrete, ~20 mi.** Best-margin lane: concrete
  disposal costs $31/load (driving only) vs $208 at 121 RDF.
- **Texas Pure, Plano — $22/CUBIC YARD green waste, $66 min.** Only confirmed commercial green-waste
  outlet in the radius. But **TASWA beats it on brush** ($102 vs $181/load) because brush is light and
  TASWA bills by the ton.
- **Garland Hinton $68/TON is the TRAILER rate** — $5/ton ABOVE the automated-truck rate. Trap.
- **Biggest hole: 380 McKinney C&D (~17 mi, Type IV) publishes no rate** and is probably the
  highest-volume destination. **Call 469-591-1380.** Also unpriced: WM Hillside Sherman (~16 mi,
  903-813-1905) and **Arcosa McKinney (972-504-0528) which reportedly PAYS for concrete.**

**Three refutations worth remembering** (each would have distorted the plan):
1. The dump-trailer "ban" is **not a ban** — NTMWD says a dump trailer "must pay for disposal
   services", i.e. it's disqualified from the FREE resident program, not barred.
2. **Transfer stations DO take C&D** (NTMWD Acceptable Waste Policy, Jan 2020).
3. **No $500/mo account required** — "Although not required." Card at the gate suffices.
4. Allen publishes NTMWD's **retired Sept-2024 rates** ($48/$65); live is $52/$75. Rule: operator's
   own current page > member city page > planning doc.

**Research integrity:** a sub-agent **fabricated results** (disclosed). All Cooke/Denton figures
(Denton Landfill, Gainesville) are quarantined as UNVERIFIED-POSSIBLY-FABRICATED — it transcribed fees
visually from scanned image PDFs. Grayson/Collin work is clean. **Wastebits is unreliable for this
region.** Camelot commercial access left as an OPEN CONFLICT. See
`documentation/methodology/source_verification_protocol.md`.

## Open / next

- Not yet built: fleet sizing, marketing CAC module, revenue/quote builder, charts. The outbound
  (supplier→customer) per-location cost table is also not built — only the disposal side is.
- Before any money: photograph the door-jamb FMVSS label; get the GCWR question answered in writing by
  a TX DPS CDL examiner; confirm Mega Cab DRW availability (contested, worth ~6,400 lb for $1,295);
  call McCraw; resolve Van Alstyne zoning (903-482-5426) on storing a commercial rig at the property.

Related: [[project-ram3500-truck]] (the truck purchase in flight — separate decision, do not
let it pick the business's equipment), [[user_github_and_devices]].
