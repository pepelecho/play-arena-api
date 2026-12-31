# Sports API & TV Schedule — free static JSON

Sports events with their start times and the channels that broadcast them in each country, as JSON files. There is no server and no API key: every address is a file you download.

A free sports TV guide API: find which TV channel broadcasts a match in Spain, the United Kingdom, the United States, Germany, France, Italy or Portugal. Fixtures for football (soccer), basketball, ice hockey, tennis, volleyball, American football, handball, cricket, rugby, cycling, winter sports and more, with teams, competitions, crests and logos.

| Sports | Competitions | Participants | Known aliases | Upcoming events |
|:---:|:---:|:---:|:---:|:---:|
| **36** | **457** | **7,377** | **35,195** | **2,078** |

## Quick start

- Index of every file: <https://raw.githubusercontent.com/pepelecho/play-arena-api/main/index.json>
- Every event: <https://raw.githubusercontent.com/pepelecho/play-arena-api/main/all.json>

```js
const base = "https://raw.githubusercontent.com/pepelecho/play-arena-api/main/";
const today = new Date().toISOString().slice(0, 10);            // UTC day
const { events } = await (await fetch(`${base}events/${today}.json`)).json();

for (const e of events.filter(e => e.broadcasts.GBR)) {         // ESP, GBR, USA, DEU, FRA, ITA, PRT
  const teams = e.participants.map(p => p.name).join(" - ");
  console.log(e.start, e.sport.names.en, teams, e.broadcasts.GBR.map(c => c.name).join(", "));
}
```

## Files

| Path | Contents |
|---|---|
| `index.json` | Index: languages, countries, image base path and every file with its size and SHA-256 hash. |
| `events/YYYY-MM-DD.json` | The events of one day (dates and times in UTC), with the channels of every country. |
| `all.json` | Every event of every day in a single file. |
| `countries/<COUNTRY>.json` | Only the events broadcast in one country, with only its channels. Each event has a `priority` (lower goes first): 0 top competition on TV, 1 top competition, 2 on TV, 3 streaming or bars only. The same value is in the seconds of `start`. Events are listed by day and sport with each competition together, placed by its best event; `leaguePriority` is that best value. |
| `catalog/sports.json` | Sports. |
| `catalog/competitions/<sport>.json` | Competitions of one sport. |
| `catalog/teams.json` | Every team and athlete in a single file. |
| `catalog/competitions.json` | Every competition in a single file. |
| `catalog/teams/<sport>/<COUNTRY>.json` | Clubs, national teams and athletes. INT = no country. |
| `catalog/channels/<COUNTRY>.json` | Channels of one country. |
| `imagenes/` | Crests and logos in WebP, 256 px at most. |

## How to use it

- Read enabled and paused in index.json first: when a country or sport is paused its broadcasts or events are removed, and they come back when the pause ends. Tell the user it is temporarily unavailable.
- Download index.json and compare the hashes: only the files that changed need to be downloaded again.
- For a schedule, the day on screen is enough (events/YYYY-MM-DD.json). Times are UTC: convert them to local time.
- broadcasts groups the channels by country (three-letter code): pick the country of residence.
- names has each name in Spanish, English, French, Italian, German and Portuguese; aliases has other known names. name is the Spanish or original one.
- logo is a relative path: append it to imageBaseUrl from index.json. If it is null there is no image.
- In participants, status is ok, tbd (to be decided) or unmatched (not identified yet; only the name is given).
- Identifiers (tm_, cp_, ch_, ev_) are stable. When two records are merged, replaces keeps the previous identifier.
- end is an estimate (endEstimated: true): the sources do not publish the finishing time, so it is worked out from the sport, competition and kind of event.

## An event (shortened)

```json
{
  "id": "ev_3172",
  "sport": { "id": "futbol", "name": "Fútbol", "names": { "en": "Football" } },
  "competition": { "id": "cp_5", "name": "Premier League" },
  "start": "2026-12-30T19:30:00Z",
  "participants": [
    { "role": "home", "id": "tm_57", "name": "Manchester United", "logo": "teams/soccer/GBR/manchester-united.webp", "status": "ok" }
  ],
  "broadcasts": {
    "ESP": [ { "id": "ch_16", "name": "DAZN 4", "dial": 197, "start": "2026-12-30T19:30:00Z" } ]
  }
}
```

## Updates

This repository is updated automatically after each event classification, around 03:00, 08:00, 12:00 and 18:00 (Madrid time), and whenever corrections are made. If nothing has changed, nothing is published. GitHub may take a few minutes to serve the new files.
