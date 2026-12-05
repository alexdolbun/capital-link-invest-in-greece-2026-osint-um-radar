# 28th Annual Capital Link Invest in Greece Forum 2026 — people & org map

Open, source-linked dataset behind the $UM-Radar event node for the **28th Annual Capital Link Invest in Greece Forum**, held **Monday 7 December 2026** at **The Metropolitan Club, 1 East 60th Street, New York**, with the **Capital Link Hellenic Leadership Award Dinner** the same evening at the **New York Yacht Club, 37 West 44th Street**.

Live pages:

- UnicornsMap.com — https://unicornsmap.com/radar/capital-link-invest-in-greece-forum-2026
- ArcticTradeLanes.com — https://www.arctictradelanes.com/radar/capital-link-invest-in-greece-forum-2026

## What is in here

| File | Contents |
|---|---|
| `data/roster-91-speakers.json` | 91 speaker records parsed from the organiser agenda: name, title, organisation, session-type, organiser headshot URL |
| `data/capital-link-greece-2026.json` | The node layer shipped to both sites (event card + person/org records) |
| `data/venues.geojson` | Two venue points with OSM ids and provenance |

## Method

1. Parsed the organiser's own agenda page (`capitallink.com/forums/28th-annual-capital-link-invest-in-greece-forum`) — speaker cards are structured `speaker_name` / `speaker_title` / `speaker_company`, so names and titles are taken verbatim rather than inferred.
2. Cross-checked the event frame against the syndicated organiser release carried by Hellenic News of America, All About Shipping, Greek News USA and AHEPA: date, venue, "20 sessions – 95 top level speakers", luncheon keynotes (H.E. Christos Dimas; Evangelos Mytilineos), award dinner programme (Ambassador Antonis Alexandridis; Congresswoman Nicole Malliotakis; honoree Alexandros Exarchou).
3. Geocoded both venues with OpenStreetMap Nominatim; the addresses are the organiser's own.
4. No attendance, deal value, AUM or private contact data is asserted anywhere. Where an organisation appears only in the organiser's sponsor/participant list, it is recorded as a participating organisation, not as an attendee of a specific session.

## Caveats

- The organiser says 95 speakers; the parsed agenda exposes 91 distinct speaker cards. The four-speaker gap is unverified and is not padded.
- Headshot URLs point at the organiser's own CDN (`capitallink.com/wp-content/uploads/...`); they are press images used with attribution, not AI-generated.
- Sessions are attributed only where the agenda places the person on that panel.

Compiled 2026-12-05 for UnicornsMap.com $UM-Radar and ArcticTradeLanes.com $ATL.
