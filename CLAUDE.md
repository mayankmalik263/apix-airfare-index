# APIx — working rules

## Ponytail: always on
The `ponytail` skill (installed as the `ponytail` plugin) is ACTIVE ON EVERY
RESPONSE for this project, at intensity **full**, without needing to be
invoked. Climb the ladder before writing code: does it need to exist → does it
already exist here → stdlib → native → installed dependency → one line → the
minimum that works. Shortest working diff wins. Code first, then at most three
lines of what was skipped and when to add it.

Off only if the user says "stop ponytail" or "normal mode".

Never simplify away: the compliance gate, the 7-status vocabulary, Bronze
immutability, or anything a statistician reviewing the index would ask us to defend.

## Current state

- **What it is:** a daily, route-level airfare price index for India. FastAPI + SQLite, plain HTML/CSS/JS in
  `webapp/frontend` (no build step), ECharts vendored.
- **Run it to look at it:** set `APIX_SCHEDULER=off` first, then `python -m webapp.run`. Without that setting, a local
  start runs a catch-up collection at once.
- **Interface (branch `feat/wayfinding-ui`, 22 Dec 2026):** airport wayfinding look. Black, signal yellow `#FFC80A`,
  B612 (Airbus cockpit typeface, OFL, in `vendor/fonts`). Red and green mean only dearer and cheaper, always with a
  sign or an arrow. Light only. `app.css` is shared by the dashboard, `/login` and `/console`.
- **Rules kept:** 7 statuses, generated history labelled and dashed, every price traced to its stored page.

## Open items

- `feat/wayfinding-ui` is committed on this computer and holds `main`, but it is not pushed or merged. The README on
  GitHub already shows pictures of this interface, so publish the branch soon.
- The seed data here has only 3 days with fares (3, 4 and 8 Sep 2026). The live repo has 41, so the README pictures
  (16 Dec) differ from a local run.
- The README section "The booking curve" uses all 41 days of fares from the live repo, not only the 3 days here.

## Change log

- **2026-12-22 (booking curve text):** The README section now covers all 41 days (it was 8 Sep only): T+45 was cheapest
  on 26 of 41 days, and the curve changed between October and December. Calculated from the seed data of the live repo.

- **2026-12-22 (branch ready):** Brought `main` into the branch. New README pictures from the live site (119.28, 16 Dec).
  Collector fix from `mayankmalik263/apix` (caf9f84): a 403 from the fare API is `BLOCKED`, and the run stops asking
  after 3 refusals in a row. `collect.yml` got the check job and a 75-minute limit; its schedule stays off here.

- **2026-12-22 (chart gaps, live site):** `app.js`: the measured line breaks where days have no fares; phone chart fixed.
  The same frontend went to `mayankmalik263/apix`, which runs the Render site.

- **2026-12-22 (live link):** `README.md` on `main` links to https://apix-fz3l.onrender.com. That site deploys from the
  older repo `mayankmalik263/apix`, which collects daily.

- **2026-12-22 (README pictures):** Added four dashboard screenshots to `assets/screenshots/` and to `README.md`, on
  `main` only.

- **2026-12-22 (new interface):** Rewrote `index.html`, `app.js`, `app.css`, `vendor/fonts.css`; new favicon and logo;
  local fonts on `/login` and `/console`. New: route network, booking curve with a route picker, fare grid with a price
  trail beside it. Fixed: the source check now uses the day of the data (it showed 0 of 11 for today). Removed the
  "next run" countdown from the dashboard. API and index maths did not change.
