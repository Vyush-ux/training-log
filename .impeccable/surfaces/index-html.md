---
version: 1
slug: "index-html"
primary_target: "index.html"
related_targets: []
---

Scope: the whole Training Log app (Today, Insights, Badges, Settings), visitor mode Operate.
Audience and job: the owner (later other people with their own sync code) ticking off today's habits in seconds on phone, iPad and laptop; glancing at streak, level and insights.
Constraints: every feature and customization stays; One Piece worlds (Alabasta / Wano / Water 7 by time of day) and the easter eggs stay; single static index.html.

## Direction contract

THESIS: The app is the departure board of a sea-train concourse (Water 7's Puffing Tom station): today's habits are the departures, the day, level and streak are flap counters, and the current world is the port the board announces. It refuses the glassy-cards-over-wallpaper habit tracker.

OWN-WORLD: Matte flap-black panels (#0b0b0d) framed in brushed steel (#2a2d31 / #5b5e63), letter white #f2f2f2, one lamp colour per world (Alabasta amber #ffb000, Wano vermilion #ff4f3a, Water 7 sea-train cyan #3fd0ff), cancel red only for destructive actions. One condensed caps grotesk (Oswald) for headings, numbers and labels, letter-spaced; a plain condensed sans (Barlow) for reading text; hairline steel rules between rows.

STORY: The visitor sees which port and which day it is, how far today has got, then the board of today's departures; they tick rows and watch the counters flip. They trust the streak because it is on the board.

FIRST VIEWPORT: Top bar: port name in flap cells (NOW AT: WATER 7) with theme toggle and settings gear. Then the board header: DAY 062 in large flap cells, greeting line beneath, three counter blocks (TODAY 64%, LEVEL 09, STREAK 05) and the XP rail. Below it the first board: WORKOUT with fixed columns (check, habit, streak, XP). The world scene shows only through the concourse window at the very top. Bottom nav: four standard tabs in board style.

FORM: Split-flap concourse board (catalog challenger signals-instruments-split-flap-concourse, adopted by the user over the assigned woodblock direction). seed:32848c956b6302f2. Signature move: counters and the port name flip character by character when they change (cascade, under 600 ms, single update under reduced motion). Raises kept from the round: fixed column rhythm for every checklist row; one panel owns each screen; numbers next to their recent history; a hue per Settings section.

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance
