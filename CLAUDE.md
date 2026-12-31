# Legends of the Game — project notes

Static site for legendmemoria.org. Plain HTML/CSS/JS, no build step, deployed as-is.

- **Hosting: this repo does not publish the site.** GitHub Pages is off here. legendmemoria.org
  is served by GitHub Pages from `main` of the **LegendsOfTheGame/legendmemoria** repo (checked
  2026-11-01). To publish the tracker, merge the change to `main` here. Do not copy files into
  legendmemoria by hand.
  - The "Sync Apex and Lunar" workflow in legendmemoria (`.github/workflows/sync-apps.yml`, script
    `tools/sync_apps.py`) runs every hour at minute 41. It copies `apex/` from `main` here, removes
    the Google Fonts `<link>` and the `manifest.json` `<link>` (that site loads nothing from other
    hosts and has no manifest), writes `apex/version.json`, commits, and starts a Pages build.
  - `apex/version.json` is `{"v": "<commit here, 8 characters>", "t": "<sync time, UTC>"}`. The rail
    shows the commit and the time under the version. Without the file it shows "local dev".
  - To publish sooner, run the workflow by hand from the legendmemoria Actions tab.
  - A file added to `apex/` here is copied too. A new link to another host in `apex/index.html` is
    not removed: add it to `APEX_DROP` in `tools/sync_apps.py` if the site must not load it.
  The site was moved off Netlify (the user found it a constant headache); don't suggest going
  back to it.

- `index.html` — landing page
- `apex/index.html` — Challenge Memoria, the Apex Legends weekly/daily challenge tracker. Single
  self-contained file, plus the pinned Vue 3.5.13 in `apex/vendor/`. User data lives only in the
  browser's `localStorage` (key `cm5`).
- **Version:** MAJOR.MINOR.PATCH, the same rules as the HSC Ops Hub. The version is in two places
  in `apex/index.html`: `<title>` and `#app-version` (text and `data-version`). Change both
  before you commit a user-facing change. Put the version in the commit subject, for example
  `Apex: ... (v0.15.1)`.
  - Minor: something new to record, or a new area. Patch: fixes and conveniences.
  - PATCH stops at 9: the patch after x.y.9 is x.(y+1).0. MINOR stops at 99.
  - History: v0.14 ran to 1 November 2026, including the Season 31 commit. v0.15 was the reskin
    and the daily-reset fix. The Vue move went live still labelled v0.15. v0.15.1 adds the
    version line. v0.15.2 makes the weekly reset follow 10:00 Pacific. v0.15.3 saves the last
    daily and weekly reset in `cm5`, so a reset missed while the page was closed is applied on
    load. v0.16.0 adds the "Loot X items from Strongholds" challenge (BR only). v0.16.2 adds
    **Import list**: one challenge on each line, for the dailies or one week.
    v0.16.3: a completed daily legend no longer puts its class first in Best Pick.
    v0.16.4: **Import list** compares a line only with weeks of the same split, and lets the
    player select the week when the game repeats a challenge in one split.
    v0.17.0 (30 December 2026) added a second Mantle Boost challenge by mistake.
    v0.16.5 replaces v0.17.0: there is one `mantle_boost` type again, and **Import list** ignores
    "in any mode" at the end of a line. Those words set no limit, so they do not make a new
    challenge type. The number goes back because v0.17.0 added nothing new.
- **A new challenge type** needs its pattern in `IMP_RULES` also, or **Import list** does not
  recognize it. The pattern must match the text of `chText()`. The AI prompt in the import
  window (`impPrompt()`) takes its challenge texts from the same two places.
- Season timing is in the `SEASONS` list in the CONSTANTS block near the top of the `<script>`
  in `apex/index.html`. Each entry has `num`, `name`, `start` (season start in UTC, not split
  start), `wks` and `p1Wks` (weeks in Split 1). Add the next season as a new entry when it is
  announced; do not edit the old one. The tracker uses the last entry whose start has passed. At
  the switch it moves the previous season's weekly challenges into `S.archive[<season>]` in the
  save, so a push before launch is safe. The header and the `iSeason` chip read from the entry.
- **Write times in UTC**, with Eastern Time (ET) alongside when helpful. This is the user's
  preference. EA announces in Pacific Time, so convert PT times you're given.
- **Weekly, season and split resets follow 10:00 Pacific, so they move in UTC.** Confirmed
  2026-11-01: the in-game Battle Pass Weeklies timer put the S30 end at 18:00 UTC on 2026-11-03,
  and esports.gg gave the S31 start as 10:00 PT. `weekStart()` counts weeks in Pacific calendar
  days at 10:00 Pacific (`WK_RST_PT`), so a season that crosses a US DST change (S32 crosses
  2027-03-14) keeps the right hour. Fixed in v0.15.2.

  | Reset                                | PT    | UTC summer (PDT) | UTC winter (PST) | ET            |
  |--------------------------------------|-------|------------------|------------------|---------------|
  | Weekly, season and split start (Tue) | 10:00 | 17:00            | 18:00            | 13:00         |
  | Daily (`DAY_RST_PT`)                 | 03:00 | 10:00            | 11:00            | 06:00         |

  Daily winter time confirmed 2026-11-01: the in-game "Refreshes: 15h 1m" at 19:58 UTC gives
  11:00 UTC. The code reads the Pacific offset each day, so the daily reset needs no DST fix.

## Apex season timeline

A "split" is a mid-season release, similar to a Windows 11 feature update (e.g. 25H2): same
season, new version. Times are UTC; dates below are written YYYY-MM-DD.

Terminology: the tracker's "Part" is the game's "Split" (Part 2 = Split 2). Labels use the
Windows-release style the community uses: "H" is the split and "W" is the week number within
that split. So `S30H2W1` means Season 30, Split 2, week 1 (`wkLabel()` in the code). Use the
code internally (code, saves, notes). The page shows "Season 30 Split 2 Week 1" (`wkName()`),
except the compact week buttons, which show "W1" with the full name as a tooltip. Saves also
carry a `weekLabels` map with these labels; the code itself keys weeks by season week number. In the code,
`getPW()` maps season weeks 1–`p1Wks` to Part 1 and the rest to Part 2 (S30: `p1Wks` 6, weeks
7–13 = P2W1–P2W7).

| Season / split       | Start (UTC)      | ET               | Notes |
|----------------------|------------------|------------------|-------|
| S28 (Breach)         | 2026-02-10       |                  | Ended 2026-05-05 (esportstales). Old code had 18:00 UTC; time unconfirmed |
| S29 (Overclocked)    | 2026-05-05       |                  | Ended 2026-08-04 (esportstales) |
| S30 (Marked) Split 1 | 2026-08-04 17:00 | 13:00 EDT        | Confirmed (user + search result, 10 am PT) |
| S30 (Marked) Split 2 | 2026-09-15 17:00 | 13:00 EDT        | Confirmed (user + search result, 10 am PT) |
| S30 P2W6             | 2026-10-20 17:00 | 13:00 EDT        | Matches in-game countdown seen by the user on 2026-09-27 (22d 20h at 20:24 UTC) |
| S30 P2W7             | 2026-10-27 17:00 | 13:00 EDT        | Final week; may have no weekly challenge track of its own |
| S30 (Marked) ends    | 2026-11-03 18:00 | 13:00 EST        | **Confirmed**: in-game "Season ends in 36 days" on 2026-09-27; Battle Pass Weeklies "Expires: 1d 22h" at 19:10 UTC on 2026-11-01. 13 weeks |
| S31 (Cipher) starts  | 2026-11-03 18:00 | 13:00 EST        | **Confirmed**: esports.gg, 10 am PT |
| S31 (Cipher) ends    | 2027-02-09 18:00 | 13:00 EST        | **Confirmed**: in-game "Season ends in 97d 22h" at 19:24 UTC on 2026-11-03. 14 weeks (`wks` 14). Weekly tracks W2 to W6 visible |
| S31 (Cipher) Split 2 | 2026-12-15 18:00 | 13:00 EST        | apexlegendsstatus.com countdown "Releases 15/12 @ 13:00" (41d 22h 17m at 19:42 UTC on 2026-11-03). 6 + 8 weeks, `p1Wks` 6. Not yet seen in game |

Sources for season dates, in order of trust: the in-game timers the user reports, then
<https://www.esportstales.com/apex-legends/season-end-date> (user's preferred reference for season
start/end dates; check it when a new season or split is announced), then search results.
Search-engine AI summaries are estimates, not confirmed dates.

### Season length history (from esportstales)

Season length varies (12–14 weeks), and splits are not always equal. `wks` and `p1Wks` in
`SEASONS` must be checked every season, not assumed.

| Season             | Start      | End        | Weeks | Splits (weeks) |
|--------------------|------------|------------|-------|----------------|
| S20 Breakout       | 2024-02-13 | 2024-05-07 | 12    | 7 + 5 |
| S21 Upheaval       | 2024-05-07 | 2024-08-06 | 13    | 7 + 6 |
| S22 Shockwave      | 2024-08-06 | 2024-11-05 | 13    | 6 + 7 |
| S23 From the Rift  | 2024-11-05 | 2025-02-11 | 14    | 6 + 8 |
| S24 Takeover       | 2025-02-11 | 2025-05-06 | 12    | |
| S25 Prodigy        | 2025-05-06 | 2025-08-05 | 13    | |
| S26 Showdown       | 2025-08-05 | 2025-11-04 | 13    | |
| S27 Amped          | 2025-11-04 | 2026-02-10 | 14    | |
| S28 Breach         | 2026-02-10 | 2026-05-05 | 12    | |
| S29 Overclocked    | 2026-05-05 | 2026-08-04 | 13    | |
| S30 Marked         | 2026-08-04 | 2026-11-03 | 13    | 6 + 7 |
| S31 Cipher         | 2026-11-03 | 2027-02-09 | 14    | 6 + 8 |

Pattern since S20: Feb season 12 weeks, May 13, Aug 13, Nov 14 (seasons start on the first or
second Tuesday of those months). S30 followed it (13 weeks, longer split second, like S22).
Lesson: the number of weekly challenge tracks visible in game is not the number of weeks in the
split. Use the in-game "Season ends in N days" timer to confirm the end date each season.
S31 runs 14 weeks, 2026-11-03 to 2027-02-09 (confirmed 2026-11-03), as the pattern predicted.
