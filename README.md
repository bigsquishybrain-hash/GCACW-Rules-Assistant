# GCACW Rules Assistant

A single-page, offline-capable rules assistant for MMP's **Great Campaigns of the American Civil War** (Standard Basic Game Rules v1.6, Charts & Tables v1.6), in the same layout as the ASL, BCS, OCS and GTS assistants:
Rules in Play, Pre-Game, Turn Phases, Tables (calculators), Ask, Rules Library and Charts.

- Rules are layered by precedence: house rules & scenario SSRs > scenario > errata > game rules (Basic `B…` and Advanced `A…`) > game optional rules > Standard rules v1.6.
- 13 games: All Green Alike, Stonewall Jackson's Way, Here Come the Rebels!, On to Richmond!, Battle Above the Clouds, Roads to Gettysburg, Thunder on the Mississippi, Grant Takes Command, Atlanta Is Ours, Rebels in the White House, Hood Strikes North, Long Roads to Antietam, Long Roads to Gettysburg (charts, player aids, map overlays and Jackson Lives sheets are images only).
- Calculators from the v1.6 chart card: Combat Chart (ratio, artillery, flank, tactical, terrain), movement & force march, extended march, assault command & grand assault, cavalry retreat, initiative, retreat charts, movement tables.
- Ask uses Claude: inside the Claude app it uses the app's sampling; on GitHub Pages it uses your own Anthropic API key stored only in your browser.

Text was extracted from the rulebook PDFs; scenario set-up tables extract imperfectly. The PDFs are the authority.

Deploy: GitHub Pages from `main`, root. Bump `VERSION` in `sw.js` on each release.
