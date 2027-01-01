# Tōkon pipeline report

## ⚠ ACTION REQUIRED

2 self-expiring gate(s) are due:

- **thor-jane-foster** (unreleased-character, due 2027-01-01)
  thor-jane-foster should now be playable. If it is, in this order (Phoenix Cyclops, 2026-11-02, needed every step): (1) ACCENT — --char-thor-jane-foster in design/handoff/tokens.css (DERIVED in-session by engine checklist 14c: anchor on the vendor art, ≥8–12° of hue off every roster accent or a documented ΔL ≥ .12 split, ≥4.5:1 on --color-surface, 3–4 candidates and a person picks) and the same hex in accents in app/app.config.ts; (2) ROSTER — the fighter in ROSTER in scripts/characters.ts with its team and every spelling the titles already use (report.md's residue, review-queue.json), and this entry dropped from UNRELEASED; (3) ART — IDENTITY and POSTER_NAME rows in scripts/art.ts, then `npx tsx scripts/art.ts --only=thor-jane-foster` (a full run re-picks EVERY fighter's art from today's wiki) and the portrait checked by eye — RENDER_PICK when the largest file is a card, not a render; (4) `npm run data:characters` (it refuses a missing portrait, so art comes first), then `npm run data:og`; (5) a null for thor-jane-foster in comboforge.characters in app/app.config.ts until `verify:comboforge` confirms ComboForge carries it; (6) the release patch in scripts/patches.ts, then fresh dumps and `npm run data:parse` + `npm run data:emit` — the records already published without the fighter are fixed only by a re-parse; (7) the prose that counts the roster (grep for the old count). If thor-jane-foster has NOT shipped, re-date this row to the new window — do not delete it.

- **patch-table** (stale-patch-table, due 2026-12-14)
  The newest patch in scripts/patches.ts is 2026-12-14, 18 days old. Run `npm run data:patch-check` against the vendor's news feed. If a patch shipped and is not in the table, every replay since is filed under the previous token — silently wrong. If genuinely nothing shipped, run it as `npm run data:patch-check -- --confirm-quiet` and commit scripts/patches.ts: that records today and quiets this alarm for 10 days.

_Generated 2027-01-01T16:05:28.718Z_

## Coverage

| channel | uploads | parsed | share |
| --- | ---: | ---: | ---: |
| highLevelReplays | 565 | 565 | 100.0% |
| proReplays | 14 | 13 | 92.9% |
| hadoukenReplays | 908 | 207 | 22.8% |
| replaysHub | 822 | 809 | 98.4% |
| fightingStationX | 3916 | 224 | 5.7% |
| fgcReplaysHub | 3084 | 41 | 1.3% |
| marvelTokonYT _(events only)_ | 46 | 11 | 23.9% |
| replayTheater _(carried)_ | — | 93 | — |
| **total** | | **1963** | |

## Index intakes

Fetched by the daily cron since 2026-09-02, and ADD-ONLY: a committed record is
carried whether or not the catalogue still lists it, so this count can only rise.
The cron does not depend on the pull succeeding — on any failure there is no dump,
the committed records are carried, and the run stays green.

| intake | records | pin | this run | pages | new | not in this pull |
| --- | ---: | ---: | --- | ---: | ---: | ---: |
| `replayTheater` | 93 | 93 | carried (pull found no new tournament entries) | — | — | — |

_The pull ran and found no new tournament entries, so the committed catalogue_
_was carried unchanged._
_The cursor still advanced — a quiet day is the ordinary case here, not a_
_failed one._

_Entries skipped as already-known: **0** — this pull carried no tagged rows to check._

## Character provenance

How every one of the 3926 sides got its characters.

| tier | sides | share |
| --- | ---: | ---: |
| title | 292 | 7.4% |
| description | 1216 | 31.0% |
| index | 186 | 4.7% |
| footage | 297 | 7.6% |
| human | 1904 | 48.5% |
| review | 31 | 0.8% |

- complete (4/4): **3562/3926** (90.7%)
- oversize (>4, mid-set team change): **14** — counted in usage, excluded from pairing
- bench alignment: handle 1366 · character-subset 44 · ambiguous 13
- title slot order: handle-first 3258 · chars-first 204 · parallel-lists 244
- tier conflicts (queued for review): 1
- title refutations (a person ruled the title wrong): **13** side(s) — named, with their evidence, by `npm run test:e2e`
- decomposed-Ō titles seen: 0

### Side-size distribution

| fighters on a side | sides | share |
| --- | ---: | ---: |
| 1 | 301 | 7.7% |
| 2 | 35 | 0.9% |
| 3 | 28 | 0.7% |
| 4 | 3548 | 90.4% |
| 5 _(mid-set change)_ | 11 | 0.3% |
| 6 _(mid-set change)_ | 2 | 0.1% |
| 7 _(mid-set change)_ | 1 | 0.0% |

- **364 side(s) awaiting a drain** across 193 record(s) — oldest published **39 day(s)** ago

> The bench queue is at 193 (nudge threshold 40).
> Run `npm run data:catchup` locally — the cron cannot do this: extraction
> needs a logged-in YouTube session from a residential address.

## Queues

- review queue (never published): **4** — character-completion 4
- bench queue (published, incomplete): **193**

## Player identity

25 identity(s) resolved from more than one spelling. The
retired ids are 301-redirected from vercel.json — run `npm run data:redirects`
after changing scripts/players.ts, or the old URLs 404.

| canonical | absorbed |
| --- | --- |
| `ajaxfidelity` | `ajax-fidelity` |
| `blueskyguy` | `blue-sky-guy` |
| `boymanguy` | `boy-man-guy` |
| `dragon-von-doom` | `dragonvondoom` |
| `f-champ` | `fchamp` |
| `galefwq` | `gale-fwq` |
| `ghost-of-evo` | `ghostofevo` |
| `gotham-paladin` | `gothampaladin` |
| `hulk-mash` | `hulkmash` |
| `jaazzrap` | `jaazz-rap` |
| `jonnie-a` | `jonniea` |
| `kingcreed` | `king-creed` |
| `majin-burno` | `majinburno` |
| `master-of-reaper` | `masterofreaper` |
| `mr-cool-guy` | `mrcoolguy` |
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
| other-game | 4610 |
| not-tokon | 1684 |
| pre-launch | 663 |
| not-a-match | 342 |
| short-duration | 120 |
| not-an-event | 35 |
| char-unresolved | 25 |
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
| `Paker` | 2 | 6FaAyCt7Ork |
| `Raked` | 2 | 8YIAqBNiMhU |
| `M.Marvel` | 1 | dlsJgPdctWI |
| `M.MarvelD.` | 1 | KU7BPzGBOr8 |
| `B.Penther` | 1 | tKpnZ4wyuPg |
| `SipderMan` | 1 | 7Muj4Ha1FyI |
| `GreenGoblin` | 1 | gy5Cd9rpbng |

## Handles that resemble the game name

Handles matching `/t[ōo]kon|marvel/i`. The parser read the slot correctly —
the uploader put this in the handle position. Listed so a placeholder or a
garbled game name gets a human verdict instead of a quiet player page.

| handle | records | example |
| --- | ---: | --- |
| `HTokon` | 13 | 9HgncxfU4Hw |
| `TOKON` | 10 | uFpPg6XKN74 |
| `TOKON PLAYER` | 6 | 9G-yCsKqlDI |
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

