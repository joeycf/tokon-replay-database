# Tōkon pipeline report

## ⚠ ACTION REQUIRED

1 self-expiring gate(s) are due:

- **patch-table** (stale-patch-table, due 2026-11-16)
  The newest patch in scripts/patches.ts is 2026-11-02, and the feed was last confirmed quiet 2026-11-16, 22 days ago. Run `npm run data:patch-check` against the vendor's news feed. If a patch shipped and is not in the table, every replay since is filed under the previous token — silently wrong. If genuinely nothing shipped, run it as `npm run data:patch-check -- --confirm-quiet` and commit scripts/patches.ts: that records today and quiets this alarm for 10 days.

_Generated 2026-12-08T19:48:28.375Z_

## Coverage

| channel | uploads | parsed | share |
| --- | ---: | ---: | ---: |
| highLevelReplays | 448 | 448 | 100.0% |
| proReplays | 14 | 13 | 92.9% |
| hadoukenReplays | 903 | 204 | 22.6% |
| replaysHub | 694 | 684 | 98.6% |
| fightingStationX | 3730 | 224 | 6.0% |
| fgcReplaysHub | 2993 | 41 | 1.4% |
| marvelTokonYT _(events only)_ | 46 | 11 | 23.9% |
| replayTheater _(index)_ | 1 | 93 | — |
| **total** | | **1718** | |

## Index intakes

Fetched by the daily cron since 2026-09-02, and ADD-ONLY: a committed record is
carried whether or not the catalogue still lists it, so this count can only rise.
The cron does not depend on the pull succeeding — on any failure there is no dump,
the committed records are carried, and the run stays green.

| intake | records | pin | this run | pages | new | not in this pull |
| --- | ---: | ---: | --- | ---: | ---: | ---: |
| `replayTheater` | 93 | 93 | rebuilt from a cursor delta | — | — | — |

Entries **collapsed as double-submitted**: **0** of 1 tagged. The same match submitted twice under two tag spellings; one copy kept, chosen on the tag so the survivor does not depend on submission order.

_Entries skipped as already-known: **0** of 1 in this pull — none was a video this repo has already fetched, published or ruled on. A statement about this pull's tagged rows, not the catalogue: the cross-check below measures the catalogue-wide overlap._

## Character provenance

How every one of the 3436 sides got its characters.

| tier | sides | share |
| --- | ---: | ---: |
| title | 202 | 5.9% |
| description | 984 | 28.6% |
| index | 186 | 5.4% |
| footage | 188 | 5.5% |
| human | 1845 | 53.7% |
| review | 31 | 0.9% |

- complete (4/4): **3233/3436** (94.1%)
- oversize (>4, mid-set team change): **13** — counted in usage, excluded from pairing
- bench alignment: handle 1129 · character-subset 40 · ambiguous 13
- title slot order: handle-first 2771 · chars-first 201 · parallel-lists 244
- tier conflicts (queued for review): 1
- title refutations (a person ruled the title wrong): **13** side(s) — named, with their evidence, by `npm run test:e2e`
- decomposed-Ō titles seen: 0

### Side-size distribution

| fighters on a side | sides | share |
| --- | ---: | ---: |
| 1 | 185 | 5.4% |
| 2 | 17 | 0.5% |
| 3 | 1 | 0.0% |
| 4 | 3220 | 93.7% |
| 5 _(mid-set change)_ | 10 | 0.3% |
| 6 _(mid-set change)_ | 2 | 0.1% |
| 7 _(mid-set change)_ | 1 | 0.0% |

- **203 side(s) awaiting a drain** across 102 record(s) — oldest published **16 day(s)** ago

> The bench queue is at 102 (nudge threshold 40).
> Run `npm run data:catchup` locally — the cron cannot do this: extraction
> needs a logged-in YouTube session from a residential address.

## Queues

- review queue (never published): **2** — character-completion 2
- bench queue (published, incomplete): **102**

## Player identity

21 identity(s) resolved from more than one spelling. The
retired ids are 301-redirected from vercel.json — run `npm run data:redirects`
after changing scripts/players.ts, or the old URLs 404.

| canonical | absorbed |
| --- | --- |
| `ajaxfidelity` | `ajax-fidelity` |
| `blueskyguy` | `blue-sky-guy` |
| `boymanguy` | `boy-man-guy` |
| `dragon-von-doom` | `dragonvondoom` |
| `galefwq` | `gale-fwq` |
| `ghost-of-evo` | `ghostofevo` |
| `gotham-paladin` | `gothampaladin` |
| `hulk-mash` | `hulkmash` |
| `jaazzrap` | `jaazz-rap` |
| `jonnie-a` | `jonniea` |
| `kingcreed` | `king-creed` |
| `mr-marben` | `mrmarben` |
| `mrchupy` | `mr-chupy` |
| `nychrisg` | `nychris-g` |
| `poppyjan` | `poppy-jan` |
| `ray-monkey` | `raymonkey` |
| `sasukedavid` | `sasuke-david` |
| `sonicfox` | `sonic-fox` |
| `tiempo-gris` | `tiempogris` |
| `tokon-player` | `to-kon-player` |
| `vivid-aspiration` | `vividaspiration` |

## Replay Theater cross-check

An independent reading of **120** of our own records, from the catalogue's
UNTAGGED entries — online replays it indexes that we also parse from a tracked
channel. Neither side saw the other, so this is the only accuracy number on this
page the pipeline did not produce about itself. It changes nothing: a disagreement
is recorded in data/theater-disagreements.json with both claims and is never
written into a record. The catalogue does not outrank a confident parse and never
outranks a human override.

_Measured on the last full sweep, at catalogue entry 488423. 107 catalogue video(s) point at videos_
_we do not hold; 0 are VODs the catalogue segments, which the index intake owns._

| field | population | agree | partial | disagree | cannot witness |
| --- | ---: | ---: | ---: | ---: | ---: |
| players (both handles) | 120 | 120 (100.00%) | 0 | 0 | — |
| fighters (per side) | 240 | 239 (99.58%) | 0 | 0 (0.00%) | 1 |

**Cannot witness** is not disagreement. The catalogue holds four character columns
a side; a side of ours that is longer — a mid-set team change — is something it
could not have said, and a catalogue string no roster alias covers is a witness we
decline to read rather than guess at. Both are counted here and neither is scored
against the parser.

Side order differed on **3** record(s); the comparison realigns on the
handles before reading fighters, so a swapped pair is not scored as a character
disagreement — which, at two sides a record, would have been 6 here.

No disagreements on that sweep.

## Tournament placements — Liquipedia Tier 1–2, CC BY-SA 3.0

No data/tournaments.json — Tōkon has no Liquipedia page yet (scripts/tournaments.ts `LIQUIPEDIA_GAME` is null). The day one appears, set the constant and run `npm run data:tournaments` (manual, network) to pull its winner and runner-up tables.

## Misses

| reason | count |
| --- | ---: |
| other-game | 4484 |
| not-tokon | 1586 |
| pre-launch | 663 |
| not-a-match | 309 |
| short-duration | 97 |
| not-an-event | 35 |
| char-unresolved | 23 |
| no-vs-title | 13 |
| no-handle | 13 |
| bad-handle | 1 |

- `no-handle` (checklist 5r): **13** title(s) with no fighter slot and a side that is only fighter names. No person to recover, so refused rather than queued.
  - Phoenix Cyclops vs Wolverine ▰ Online Match ▰ Marvel Tokon Fighting Souls  (`fightingStationX` 8FenYyfKZ0I)
  - Phoenix Cyclops vs Storm ▰ Online Match ▰ Marvel Tokon Fighting Souls  (`fightingStationX` Tdt8UaRFUak)
  - Phoenix Cyclops vs Deadpool ▰ Online Match ▰ Marvel Tokon Fighting Souls  (`fightingStationX` 1Q-5_a8fD3I)
  - Peni Parker vs Phoenix Cyclops ▰ Online Match ▰ Marvel Tokon Fighting Souls  (`fightingStationX` yqlVwzWNk4o)
  - Black Panther vs Phoenix Cyclops ▰ Online Match ▰ Marvel Tokon Fighting Souls  (`fightingStationX` ZIZAH2velJI)
  - Phoenix Cyclops vs Spider-Man ▰ Online Match ▰ Marvel Tokon Fighting Souls  (`fightingStationX` 24kwOWehdNo)
  - Carnage vs Phoenix Cyclops ▰ Online Match ▰ Marvel Tokon Fighting Souls  (`fightingStationX` R7L7m1RFQjI)
  - Blade vs Phoenix Cyclops ▰ Online Match ▰ Marvel Tokon Fighting Souls  (`fightingStationX` ygJROv87bHE)
  - Star-Lord vs Phoenix Cyclops ▰ Online Match ▰ Marvel Tokon Fighting Souls  (`fightingStationX` gRTj42xOWKU)
  - Phoenix Cyclops vs Phoenix Cyclops  ▰ Online Match ▰ Marvel Tokon Fighting Souls  (`fightingStationX` 8kddhKdYxEI)
  - Magik vs Phoenix Cyclops ▰ Online Match ▰ Marvel Tokon Fighting Souls  (`fightingStationX` 3hYWzU_KtMA)
  - Loki vs Phoenix Cyclops ▰ Online Match ▰ Marvel Tokon Fighting Souls  (`fightingStationX` LGZF9PzD2Pk)
  - Phoenix Cyclops vs Phoenix Cyclops ▰ Online Match ▰ Marvel Tokon Fighting Souls  (`fightingStationX` UrW3VESB8ig)

- `marvelTokonYT` events-only gate: **35** upload(s) carried no known event brand.
  - MARVEL Tokon ▰ Save The Queen (Magik) vs FilipinoChamp (Black Phanter) High Level Match
  - MARVEL Tokon ▰ Moku (Magneto) vs Skinoff (Captain America) - High Level Match
  - UNOKOA'S INSANE DUO | Loki & Blade | Marvel Tokon
  - MARVEL Tokon ▰ Bleed - INSANE DUO Black Panther x Storm ▰ High Level Match
  - MARVEL Tokon ▰ MrChupy Demoniac CARNAGE ▰ High Level Match
  - …and 30 more

## Unmatched text in character slots

Text no roster alias covered. A new fighter, a new nickname, or a typo —

| text | count | example |
| --- | ---: | --- |
| `D.` | 2 | HYJ7FPVIMo4 |
| `Raked` | 2 | 8YIAqBNiMhU |
| `M.MarvelD.` | 1 | KU7BPzGBOr8 |
| `B.Penther` | 1 | tKpnZ4wyuPg |
| `Paker` | 1 | lvIsJvSRS5o |
| `SipderMan` | 1 | 7Muj4Ha1FyI |
| `GreenGoblin` | 1 | gy5Cd9rpbng |

## Handles that resemble the game name

Handles matching `/t[ōo]kon|marvel/i`. The parser read the slot correctly —
the uploader put this in the handle position. Listed so a placeholder or a
garbled game name gets a human verdict instead of a quiet player page.

| handle | records | example |
| --- | ---: | --- |
| `TOKON` | 9 | 1_WCacg-NBs |
| `TOKON PLAYER` | 6 | 9G-yCsKqlDI |
| `HTokon` | 5 | n0zzl9LS9do |
| `JOHN TOKON` | 4 | fy_q-s3C8m8 |
| `DR. MARVEL` | 2 | P1UvhORYCpM |
| `The Tokon Texan` | 2 | 26SqJz0Xlpo |
| `MARKTOKON` | 1 | 0rL0Mx_AFI8 |
| `Marvel larper` | 1 | Z1uK06owFng |
| `JUGADOR TOKON` | 1 | AXxi2TgiEQM |
| `TOKON DEEZ` | 1 | R8ixtuzZlY4 |
| `marvel chokon` | 1 | 8Y6fDQNgFPk |
| `TOKON J` | 1 | 5yZnENL-6sM |
| `Marvel Games` | 1 | KbA1UgtZFO0 |

