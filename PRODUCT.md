# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Right now: the owner, tracking their own Winter Arc (a 151-day self-improvement challenge, Oct 1 to Feb 28) every day on a phone, an iPad (home screen web app) and a laptop. In the future: other people with their own sync codes, who did not build the app, so everything must be clear without explanation.

## Product Purpose

A gamified daily habit tracker. Each day the user ticks off workouts, nutrients, water, sleep, weight, school goals and a mood check-in; the app turns that into XP, levels, streaks, a completion ring, insights and badges, so sticking with the challenge feels rewarding. Success: the user opens it daily, logging takes seconds, and the streak keeps going.

## Positioning

A personal training log wrapped in One Piece adventure: three themed worlds (Alabasta by day, Wano at dusk, Water 7 at night) that change with the time of day, plus hidden easter eggs (Onigashima's roar and the Kaido vs. Gear 5 battle). It is a fan project, not affiliated with Oda, Shueisha or Toei.

## Operating Context

Used several times a day in short sessions: a tap to tick a habit, a quick check of today's ring, an occasional look at Insights or Badges, rare trips into Settings. Data syncs through Firebase Firestore under a 6-character sync code; each device keeps an offline cache. On iPhone/iPad the home screen app has storage separate from Safari.

## Capabilities and Constraints

- Single static file (`index.html`) on GitHub Pages; no build step. Firebase JS SDK from gstatic.
- Features to keep (their look and interaction may change to fit the redesign): Today checklist cards (workout quests, nutrients, water glasses, sleep, weight, school subjects/goals, check-in, daily goal log), week strip, completion ring, XP/levels/attribute levels, streaks, log history, Insights (tiles, Voyage heatmap, weight chart, attributes), 17 badges with detail view, long-press to write your own greeting/quote, Settings with every current customization (16 sections: texts, challenge dates, layout order, quests, nutrients, water, sleep, weight units, school, XP rules, badge targets, themes/schedule, custom picture/video backgrounds, sound and custom roar files, app icon and name, sync/backup/reset).
- Synced vs device-only split stays (backgrounds, sounds and look are device-only; icon/name and everything else synced).
- Must stay user friendly.

## Brand Commitments

- Keep the One Piece idea: three time-of-day worlds (Alabasta, Wano, Water 7) and the easter eggs (Onigashima roar, Kaido vs. Gear 5 Luffy battle, long-press edits). The artifacts and visuals themselves are to be replaced.
- No real person, no copied logos.
- README voice: casual, first person, the owner's own words.

## Evidence on Hand

Generated hero image `hero-day` (cobalt silk over desert) from the earlier restyle. No testimonials, users or metrics; do not invent any.

## Product Principles

1. Logging is one tap; nothing stands between opening the app and today's list.
2. Every customization stays possible, but defaults are good enough that nobody needs Settings.
3. Clear to a stranger: no feature that only makes sense to its builder.
4. The adventure is atmosphere and reward, never an obstacle to reading or tapping.

## Accessibility & Inclusion

Respect reduced motion; readable contrast on every theme; works one-handed on a phone.
