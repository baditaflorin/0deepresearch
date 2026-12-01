---
title: Openly licensed datasets of real-world events worldwide
date: 2026-12-01T02:22:00
draft: false
description: 'I found 54 distinct datasets that pass a reasonably strict “openly reusable event data” test and a further set of important borderline or excluded sources. I did not pad the list to 100: after removing mirrors, obvious subsets, article/mention corpora, non-commercial datasets, unclear licences, and multiple views of the same underlying event population, I could not verify 100 genuinely independent open event datasets to the standard you specified.'
---

# Openly licensed datasets of real-world events worldwide

## Executive summary

I found **54 distinct datasets that pass a reasonably strict “openly reusable event data” test** and a further set of important borderline or excluded sources. I did **not** pad the list to 100: after removing mirrors, obvious subsets, article/mention corpora, non-commercial datasets, unclear licences, and multiple views of the same underlying event population, I could not verify 100 genuinely independent open event datasets to the standard you specified.

The full source-by-source matrix is in the accompanying workbook:

[Download the full event-dataset research workbook](sandbox:/mnt/data/open_licensed_event_datasets_worldwide_2026-11-28.xlsx)

It contains the complete inventory, direct dataset/API and documentation URLs, licence wording and restrictions, geographic and temporal coverage, event-unit definition, count and count method, update/access information, deduplication notes, 24 field-availability columns, a discovery-suitability ranking, excluded/borderline sources, a data dictionary, and primary research URLs.

The most important conclusion is that there are really **two very different “event data” markets**.

The first is very large machine-coded or administrative event corpora: GDELT, police/crime records, EventKG, UCDP, road crashes, earthquakes, storm events, public-health reports and similar sources. GDELT alone had **563.735 million Event 2.0 records by early 2021**, and its current event stream is updated every 15 minutes; that figure is a historical lower bound rather than a current count. GDELT explicitly permits unrestricted academic, governmental and commercial use and redistribution, subject to attribution/linking requirements. citeturn439677search0turn439677search1turn385520search13

The second is the much smaller but operationally more valuable class for a consumer-facing **“what is happening near me?” event discovery system**: municipal and tourism calendars such as OpenAgenda, Helsinki Linked Events, Nantes, Taiwan’s Ministry of Culture feed, Puglia, Paris, Madrid, Brisbane, Montréal, Toulouse, South Tyrol and similar feeds. They tend to have thousands or tens of thousands of current events rather than hundreds of millions, but are substantially richer in event names, start/end times, venues, organisers, booking links, prices, status and images. Helsinki, for example, publishes its Linked Events data under CC BY 4.0 and updates it hourly. citeturn137011search0

The largest verified event-unit counts I found were approximately:

| Rank | Dataset | Verified event-unit count | Millions | Interpretation |
|---|---|---:|---:|---|
| 1 | GDELT Event Database | 563,735,007+ | 563.735+ | Historical lower bound for **Events 2.0 alone**, not a current total and not deduplicated real-world incidents |
| 2 | data.police.uk street-level crime | >19,000,000 | >19.000 | Police-recorded crime/ASB records; monthly bulk data |
| 3 | EventKG v3 | 1,348,561 | 1.349 | Integrated knowledge-graph event entities |
| 4 | UCDP GED 26.1 | 417,968 | 0.418 | Georeferenced lethal organised-violence incidents |
| 5 | CDC NORS | ≈66,700 | 0.0667 | Reported disease outbreaks |
| 6 | Open Data Hub South Tyrol Events | 59,431 | 0.0594 | Current/historical tourism and public-event inventory |
| 7 | Mass Mobilization | >10,000 | >0.010 | Protest events across 162 countries |
| 8 | NOAA Significant Earthquakes | >5,700 | >0.0057 | Curated historically significant earthquakes |
| 9 | Paris Que Faire | 3,254 | 0.00325 | Snapshot of current public agenda at research time |
| 10 | Brisbane City Council Events | ≤2,000 | ≤0.0020 | Export is deliberately capped at the next 2,000 events |
| 11 | Fáilte Ireland Events | 1,589 | 0.00159 | Current tourism-event inventory |
| 12 | NOAA Significant Volcanic Eruptions | >800 | >0.0008 | Curated significant-eruption catalogue |

GDELT’s count is a count of machine-coded event records, **not 563 million independently verified real-world incidents**. One underlying incident can generate multiple news reports and coded events. Its EventMentions table is even larger, but I excluded mention/article counts because they are not the requested event unit. citeturn439677search1turn385520search13

The UK police bulk-data service reports more than 19 million records and is licensed under the Open Government Licence; it is therefore one of the largest genuinely open administrative incident corpora in the inventory. citeturn298272search13turn298272search14turn298272search16 EventKG reported **1,348,561 integrated event entities** in v3.0 and distributes the graph under CC BY 4.0. citeturn462434search5turn462434search10 UCDP’s current GED 26.1 API reports **417,968 events** and defines them as individual incidents of organised violence at a particular time and place; UCDP distributes its current datasets under CC BY 4.0. citeturn157288search0turn157288search1

The count ranking should therefore **not** be interpreted as a quality ranking. A 3,000-record city cultural calendar can be much more valuable for event discovery than a 500-million-record geopolitical corpus.

## What qualifies as an event

I used a broad but deliberately event-centred taxonomy.

**Scheduled/public-attendance events** include concerts, festivals, conferences, exhibitions, courses, markets, community activities, guided tours, sporting fixtures, cultural programmes and similar things that have an intended time and usually a location. These are the strongest candidates for a global discovery product because their natural schema includes a title, venue, organiser and consumer-facing link.

**News-derived and geopolitical events** are machine-coded actor/action incidents extracted from news. GDELT is the dominant open corpus here. UCDP and Mass Mobilization are narrower research datasets whose records are curated around conflict and protest respectively. UCDP’s event unit is explicitly a geographically and temporally bounded organised-violence incident, while Mass Mobilization covers more than 10,000 protest events in 162 countries from 1990–2020. citeturn157288search1turn143745search6turn143745search7

**Natural-hazard and disaster events** include earthquakes, volcanic eruptions, tsunamis, storms, tropical cyclones, wildfire incidents, NASA EONET natural events and FEMA declarations. NOAA’s Significant Earthquake Database contains more than 5,700 significant events from 2150 BC to the present and exposes magnitude, depth, intensity and socio-economic effects; its Data.gov metadata identifies the dataset as CC0. citeturn850208search0turn850208search1turn850208search9 NOAA’s Storm Events Database covers significant U.S. weather events from 1950 onward, with current data through August 2026 at the research date, and is likewise listed under CC0. citeturn920870search5turn920870search6

**Transport and public-safety events** include police incidents, aviation accidents, fatal road crashes and personal-injury collisions. The UK STATS19 system, for example, has collision-level data back to 1979 and is available under the Open Government Licence; casualty and vehicle records are relational children and must not be counted as additional events. citeturn298272search9turn298272search10

**Public-health and regulatory events** include disease outbreaks, drug/device adverse-event reports, recalls and enforcement actions. These need particularly careful grain control: an FDA adverse-event *report* is not necessarily one unique clinical incident because follow-ups and multiple reporters can refer to the same underlying event.

I explicitly excluded or demoted datasets whose rows are primarily **articles, mentions, observations, venue entities, people, casualties, vehicles or measurements**. For example, GDELT EventMentions is useful provenance but is not an independent event population; NOAA tsunami run-up observations are observations associated with a tsunami event rather than additional tsunamis; and Brisbane’s event-location dataset is a venue/entity table, not an event dataset.

## Best sources for public-event discovery

For the narrower objective of building a global event-discovery engine, raw event count is the wrong optimisation target. I scored datasets on a 50-point heuristic covering identity and descriptive fields; dates, timezone, recurrence and status; venue/address/geography; organiser and participants; event/organiser/registration/source links; price/images/language; and ingestion practicality.

The strongest sources I found are approximately:

| Source | Discovery fit | Why it matters | Main trade-off |
|---|---:|---|---|
| **Taiwan Ministry of Culture – Arts & Culture Events** | ~49/50 | Exceptional combination of title, description, category, dates, venue/location, organiser-like units, sales URL, source website, prices, images and geolocation | Taiwan only |
| **Nantes Métropole Agenda** | ~48/50 | Organisers, venue site/email/phone, URL, prices, cancellation/full/postponed flags, image, geolocation | Regional |
| **OpenAgenda public-events ecosystem** | ~47/50 | Multilingual text, canonical URL, timings, registration links, rich locations, provenance/agenda information | Cross-posting creates substantial duplicate risk |
| **Kleve municipal calendar** | ~46/50 | Unusually strong organiser and venue URLs plus price, image and descriptive fields | Small geography |
| **Korean National Cultural Festival standard data** | ~46/50 | Organising/supervising/sponsoring organisations, homepage, fees, location and geocoordinates | Provider-level consistency varies |
| **Puglia Events** | ~44/50 | Good organiser/source information, public/tourism event semantics, open CKAN access | Regional |
| **Helsinki Linked Events** | ~43/50 | Good canonical event model, recurrence/super-events, offers, images, accessibility and keywords | Image rights can differ from event-data licence |
| **DZT German tourism knowledge graph** | ~41/50 | National aggregation across tourism organisations and strong linked-data model | Record-level CC0/CC BY/CC BY-SA rights must be propagated |
| **BayernCloud Tourism Events** | ~40/50 | Large regional aggregator with schema.org-style tourism objects | Same mixed per-record licence issue and source overlap |
| **Brisbane City Council Events** | ~39/50 | Booking/cost/venue-rich public calendar | Public export deliberately capped |
| **Toulouse cultural agenda** | ~39/50 | Strong cultural-event and venue information | Regional |
| **Paris Que Faire** | ~38/50 | Mature municipal public agenda, good URLs and geospatial metadata | ODbL complicates database combination |
| **Emilia-Romagna Tourism Events** | ~38/50 | Continuous tourism feed with direct API | Regional |
| **Italy Ministry of Culture events** | ~38/50 | National cultural linked data | Organiser/pricing population varies |
| **Madrid public agenda** | ~37/50 | Rich official city calendar under CC BY | City only |
| **Toronto Festivals & Events** | ~37/50 | Public festival/special-event calendar under Toronto OGL | Curated subset rather than exhaustive city events |
| **Montréal Public Events** | ~36/50 | Daily official public-event feed with geospatial outputs | Regional |
| **Fáilte Ireland Events** | ~35/50 | National tourism inventory under CC BY 4.0 | Current inventory is relatively small |
| **Berlin VHS Courses** | ~35/50 | Organiser/venue/registration/fee-oriented scheduled education | Course versus individual-session grain needs modelling |
| **Bonn municipal calendar** | ~34/50 | Useful official agenda and CC0 licensing | Open export intentionally omits images |

Taiwan is particularly interesting because its Ministry of Culture schema exposes the kinds of fields normally found only in commercial ticket/event systems: `showUnit`, master/sub/support units, source website, sales URL, image URL, scheduled show information, location, geocoordinates and price. The dataset is updated daily under Taiwan’s Open Government Data Licence. citeturn647805search0

Nantes is one of the richest municipal schemas I found. Its open agenda exposes organiser information, venue website/e-mail/phone, start and end times, cancellation/full/postponed states, prices, image data and geolocation, and is refreshed hourly under France’s Licence Ouverte. citeturn624055search4turn624055search5turn624055search9

OpenAgenda is strategically valuable because it is an **aggregator rather than one city**. Its event model supports multilingual descriptions, canonical URLs, registration contacts/links, multiple timings and rich location records including address, country, coordinates, website and timezone. Its public extract is available under Licence Ouverte 2.0, while OpenAgenda’s native API also carries event-level rights metadata; that means images and externally supplied content should not automatically inherit the database licence. citeturn691550search0turn691550search2turn691550search7

South Tyrol is notable for scale among open tourism-calendar sources: its parent Events dataset showed **59,431 records** at the research date and aggregates events from multiple providers. That aggregation is useful but also produces an important duplicate-management problem; I therefore treated its provider child feeds as components of the same population rather than separate datasets. citeturn427651search0turn427651search3

Paris Que Faire had **3,254 records in the API snapshot** inspected during research, is updated daily and is published under ODbL. That count is a rolling inventory, not a lifetime corpus size. citeturn137011search3turn137011search4turn137011search5 Brisbane similarly has a strong schema, but its public transformed extract is capped at the next **2,000** events, so 2,000 is an export ceiling rather than a corpus-size estimate. citeturn647805search6 Fáilte Ireland’s current event resource contained **1,589 records** and is distributed under CC BY 4.0. citeturn751416search6turn751416search10turn751416search15

One architectural implication is important: **the best discovery layer will probably be assembled from hundreds or thousands of regional open calendars rather than from one “global open Ticketmaster”.** The globally comprehensive open sources are mostly news/conflict/natural-hazard knowledge bases; the sources with organiser, booking and venue metadata are predominantly national, regional or municipal.

## Licensing and sources that did not make the cut

The inventory uses a stricter definition of “open” than “I can download it for free”.

The easiest licences for a commercial aggregation pipeline are **CC0, public-domain grants and similar zero-condition licences**. CC BY, the UK/Canadian Open Government Licences and France’s Licence Ouverte are generally commercially usable but require attribution. ODbL is more operationally difficult because a publicly distributed adapted database can trigger database-level share-alike obligations. CC BY-SA similarly introduces share-alike for adapted licensed material. Mixed-record systems such as BayernCloud and Germany’s tourism knowledge graph require you to carry licence and attribution metadata at the record or work level rather than assigning one blanket licence to the output.

GDELT is unusual: it uses custom terms rather than a standard Creative Commons/Open Data Commons licence, but those terms explicitly allow unlimited academic, governmental and commercial use and permit mirroring/redistribution, with GDELT citation and linkage. citeturn439677search0

UCDP uses CC BY 4.0; its annual GED should be treated as the canonical historical dataset and its monthly Candidate feed as a fresher, overlapping preliminary stream rather than a separate population. citeturn157288search1

Several famous event datasets are **not** in the main inventory for exactly this reason. ICEWS’ current repository terms restrict its data to research/educational purposes and prohibit commercial use, so I excluded it despite its obvious analytical importance. citeturn143745search3 POLECAT likewise has research/educational-only and no-commercial custom terms, notwithstanding repository metadata that can look permissive at first glance. citeturn462434search2

I also excluded ACLED and the Global Terrorism Database from the main open list because free access or academic availability does not amount to an unrestricted open-data licence suitable for arbitrary commercial redistribution. Vancouver Police GeoDASH is explicitly limited to non-commercial public use, so it also fails the requested criterion. citeturn887069search30turn887069search40

Formula One’s Jolpica API is another useful illustration: it is technically open and free to query, but its current data terms are **CC BY-NC-SA 4.0 / non-commercial**, with commercial use requiring separate arrangements, so it does not qualify for this main commercial-open inventory. citeturn315298search4turn315298search5turn315298search6

A separate rights problem exists even inside qualifying datasets. Event data may be open while **photographs, logos, article text, trademarks, performer biographies and externally hosted media are not**. Helsinki explicitly warns that image licensing can be narrower than the event-data licence. Likewise, a GDELT source-news URL is provenance: it does not turn the linked publisher’s article into reusable open content. citeturn137011search0turn439677search0

## Recommended ingestion architecture

A scalable system should store at least three layers rather than immediately merging everything into one “events” table.

The **source-event layer** should retain each publisher’s immutable or best available source ID, the original payload, source dataset, source URL, source-specific event unit, retrieval timestamp and exact rights metadata. Never discard those fields during normalisation. For mixed-licence aggregators, store licence URI, licensor, attribution text and media-specific rights at record or asset level.

The **normalised occurrence layer** should separate an event concept from individual occurrences. A festival that runs 5–7 June, a recurring weekly class and a football match are not the same temporal structure. A practical model is:

`Event` → concept/title/description/type/organiser  
`Occurrence` → start/end/timezone/status/venue  
`Venue` → address/geography/coordinates  
`Organisation/Participant` → organiser, promoter, team, performer or actor  
`Offer` → registration/ticket URL, price/currency, availability  
`SourceAssertion` → source dataset, source event ID, provenance URL, retrieval time, licence  
`Media` → image URL plus its own rights/credit fields

This immediately avoids several common counting mistakes: one event with six showtimes is not necessarily six event concepts; one police occurrence with three offence-code rows is not three crimes; one crash with five people is not five crashes; one earthquake with several network solutions is not several earthquakes.

For **cross-source deduplication**, I would use a staged probabilistic pipeline rather than a single fuzzy-title threshold. Normalise time to UTC while retaining local timezone; geocode into a canonical venue representation; create organiser and venue entity aliases; and generate candidate pairs using combinations of spatial radius, temporal proximity, normalised title tokens, organiser identity, external URLs and participant overlap.

Scheduled-event matching should weight title, occurrence time, venue and organiser most heavily. News/conflict deduplication needs a different model: actor pairs, event type, geospatial cell, temporal window and source-provenance diversity matter more than title similarity. Natural-hazard datasets should primarily deduplicate against stable agency IDs and physical-event parameters rather than text.

For a discovery product, I would **not merge GDELT directly into the same consumer-visible pool** as concerts and festivals. It is better as a separate incident/news-event channel that can enrich or alert the public-event layer. The same applies to crime, adverse-event and crash datasets.

A practical first production stack would be:

- **Global incident intelligence:** GDELT + UCDP + EventKG, with GDELT article URLs treated strictly as provenance. GDELT supplies breadth and immediacy; UCDP supplies higher-quality conflict-event semantics; EventKG supplies historical linked entities. citeturn439677search1turn157288search0turn462434search5
- **Open public-event aggregator:** OpenAgenda plus direct municipal/national feeds such as Taiwan, Helsinki, Nantes, Paris, Madrid, Puglia, Emilia-Romagna, Montréal, Toronto, Brisbane, South Tyrol and Fáilte Ireland. Prefer direct feeds to an aggregator whenever they are demonstrably richer or fresher, but preserve an aggregator event ID as another source assertion rather than an independent event. citeturn691550search2turn647805search0turn137011search0turn624055search9
- **Hazards:** USGS ComCat + NOAA Storm Events/significant-event catalogues + FEMA + wildfire feeds. USGS ComCat exposes a preferred earthquake-event model and multiple contributing products, so event IDs rather than individual network origins/products should define event grain. citeturn578644search13turn578644search15
- **Public safety/transport:** data.police.uk, STATS19, FARS/NTSB and selected genuinely open city police feeds, with explicit parent/child table modelling. citeturn298272search13turn298272search9
- **Health/recall events:** CDC NORS, openFDA and CPSC, but maintain a report-versus-real-incident distinction and deduplicate follow-up submissions. OpenFDA explicitly publishes its data under public-domain/CC0 terms. citeturn125325search5turn125325search6

For production, I would assign every record a deterministic internal key such as:

`source_namespace + source_event_id + occurrence_id`

and separately maintain a cross-source `canonical_event_id`. That prevents a deduplication model revision from corrupting source identity.

## Limits, gaps and conclusions

The main limitation is **count comparability**. Most government event calendars expose a rolling current inventory and do not publish a lifetime count. I therefore left counts as **unknown** rather than deriving misleading numbers from pages, byte sizes or unrelated row counts. Where a count was a snapshot, cap or historical lower bound, the workbook says so explicitly.

The second limitation is licensing metadata. Some open-data portals make a resource obviously reusable but do not expose a sufficiently precise licence at the dataset page. Under your instruction not to fabricate licences, I excluded several otherwise interesting sources rather than infer a grant from portal branding. This is why the verified list stopped at **54 rather than 100**.

The third is geography. Europe, North America and Taiwan are disproportionately represented among the richly structured, openly licensed public-event feeds I could verify. There is a real gap in comparably standardised, explicitly open, machine-readable public-event feeds across much of Africa, Latin America, South Asia, Southeast Asia and the Middle East. That gap is partly data availability and partly discoverability/licensing documentation.

The fourth is sports. Open sports data exists, but many well-known sports APIs use non-commercial, unclear or source-derived terms, and several ostensibly open files are result/statistics tables whose row grain is athlete performance rather than a discrete match/event. I therefore avoided inflating the list with sports-statistics corpora that do not satisfy your event-unit requirement.

The most important practical finding is that **open event volume and event-discovery utility are negatively correlated in many cases**. The largest corpora are machine-coded incidents; the richest consumer-event metadata lives in much smaller official calendars. A strong global system should therefore optimise for **coverage through federation of many local feeds**, not search for one enormous universal dataset.

The workbook is designed to be directly ingestible into a sourcing pipeline and to make those distinctions explicit:

[Download the 54-dataset workbook with field matrix, licensing, ranking, exclusions and data dictionary](sandbox:/mnt/data/open_licensed_event_datasets_worldwide_2026-11-28.xlsx)

- **Verified main inventory:** 54 independent openly reusable datasets; no padding to 100.
- **Largest corpus:** GDELT, with a verified historical lower bound of 563.735 million Events 2.0 records, but substantial real-world duplicate/mention risk. citeturn385520search13
- **Best public-event metadata:** Taiwan Ministry of Culture, Nantes, OpenAgenda, Helsinki, Puglia and several German/French municipal or tourism feeds.
- **Best architecture:** retain source assertions and rights separately, model event concepts and occurrences separately, then deduplicate into canonical events.
- **Licensing priority:** favour CC0/public-domain/zero licences first; treat attribution and especially ODbL/CC BY-SA as explicit pipeline constraints.
- **Key market gap:** no single high-volume, globally comprehensive, openly licensed equivalent of a commercial event-ticketing graph with consistently populated organiser, booking, price and venue metadata.
