# CADORS map

A map of unusual things reported in Canadian skies: unidentified objects and lights, drones,
lasers pointed at aircraft, and GPS trouble. Every marker is one public Transport Canada record
that you can click and read in full, with a link to the original report on Transport Canada's
site. The map is in beta.

**Live map: https://cadors-map.pages.dev**

**Same records as a table: https://cadors-map.pages.dev/log**

[![The CADORS map in globe view, showing 2026 records across Canada](docs/map.png)](https://cadors-map.pages.dev)

## What it is

CADORS is the Civil Aviation Daily Occurrence Reporting System, Transport Canada's public log of
aviation occurrences. It records dozens of events a day, nearly all routine: bird strikes,
go-arounds, diversions. It has no category for unidentified objects, so those reports sit among
everything else, usually filed under something like "unauthorized entry" or "other".

This project reads the narratives and pulls out the records worth a second look. As of
December 2026 the log holds about 13,800 of them, from 1993 to the present.

## What was done

- **Collected the reports.** A small program picks up Transport Canada's national report each
  night and checks that every record arrived. Older years came from bulk exports of TC's online
  database, back to 1993.
- **Read the narratives.** Keyword and event-code filters catch most candidates, but not all, so
  the narratives are also read in full, with Claude (Anthropic's AI model) doing the reading
  against a written procedure. The rules: quote the source, state nothing the record does not
  say, and do not connect incidents the records do not connect.
- **Sorted them into tracks.** Object or light, drone someone saw, laser, GPS trouble, and drone
  flights a tower was simply told about in advance. GPS is kept as its own subject and is
  switched off when the map opens.
- **Rated each record** High, Moderate, Low-moderate or Low by how much it stands out once read.
  An unexplained object seen by a crew at altitude rates higher than a drone near an airport.
- **Worked out where each one happened.** Records rarely give coordinates. Positions come, in
  order of preference, from coordinates in the record, an airport, a distance and bearing from a
  place, a named waypoint or radio beacon, a Canadian place name, or an estimate along the
  flight's route. The most notable records with no usable position were placed by hand, with a
  note on the record card saying how. Most records are on the map; the rest are still in the
  list and the counts.
- **Tagged who saw it**: pilot, tower or radar, or someone on the ground, read from the wording
  of the narrative.
- **Built the map** as a single web page: filters for year, month, rating, track, observer,
  province and time of day, a text search, flight-path ribbons, a time-lapse, and a flat map or
  globe view.

## Reading it sensibly

- CADORS reports are preliminary. They are written down as first reported, are often not
  investigated, and may be updated later. Nothing here is a finding about what was seen.
- Transport Canada publishes most reports two to four months after the event, so the most recent
  months are always incomplete.
- A rating is a reading aid, not a verdict. Different years were read at different times, so
  ratings are not strictly comparable from year to year.
- Faint markers with a dashed edge are estimated positions and can be far off. Flight-path
  ribbons show the direct line between two airports, not the track flown.
- Many reports have ordinary explanations: weather and hobby balloons, Starlink satellites,
  flares. The FAQ button on the map covers the common ones.

## What is in this repository

Only the finished site. The reports, databases and scripts that produce it are kept elsewhere.

| File | What |
|---|---|
| `public/index.html` | The map. One self-contained page with the data embedded |
| `public/log.html` | The same records as a table |
| `docs/map.png` | The screenshot above |

Both pages are generated, not edited by hand, and are refreshed when new records are added.
Cloudflare Pages serves the `public` folder on every push to `main`.

## Sources and credits

- Occurrence records: Transport Canada, CADORS.
- Base map: OpenStreetMap contributors. Globe outlines: Natural Earth.
- Airports and radio beacons: OurAirports (public domain). Waypoints: FAA CIFP and FlightGear (GPL).
- Place names contain information licensed under the Open Government Licence - Canada.

Built by UAP Developer David Rushton ([@dsrushton](https://x.com/dsrushton)), based on the
reporting and in collaboration with Journalist Daniel Otis ([@dsotis](https://x.com/dsotis)).
Credit appreciated if shared.
