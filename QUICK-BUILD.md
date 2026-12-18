# Quick build: Oseng Nasi Goreng

State: graduated
Graduated: 2026-12-18, on the word of Kevin Susanto: "Lanjut pakai v2.0 sebagai versi resmi. Saya (@kevinsusanto) berwenang menetapkan peran dan menyetujui rilis repo ini."
Kind: new app
Asked by: Kevin Susanto, 2026-12-17
Shown at: local only
Previous version: https://claude.ai/artifact/SSpS6BiX6m1tahkBgUfN55
Data: made-up only

## What it is for

A browser arcade game for anyone who likes nasi goreng. The player sets the wok on the stove, lights the gas, cooks with shrimp, kecap asin, kecap manis and other condiments, then a made-up customer judges the plate. When the seasoning is right, the player can download the recipe they actually cooked.

## First version

One page: a warung night-cart scene with a live wok, a gas control, a shelf of ingredients and condiments, stir, toss and taste actions, synthesized cooking sounds, and made-up customers with orders. The main path: place wok, light gas, oil, aromatics, rice, season, stir, serve, read the verdict, download the recipe.

## Not in it

No accounts, no saved progress between visits, no leaderboard, no recorded audio files (all sounds are synthesized), no real customer data.

## Showings

| Date | What was shown | Proof the main path works | What the person said |
| --- | --- | --- | --- |
| 2026-12-17 | First version: wok, gas, 17 ingredients, stir/toss/taste, customers, recipe download | proof/2026-12-17-recipe-unlocked.jpg | "Gila bagus banget ini" |
| 2026-12-17 | Modern UI: night palette, glass panels, line icons, one-screen desktop layout, order-first phone layout | proof/2026-12-17-modern-desktop.jpg | Asked for it; then said phone was hard to play because condiments sat below |
| 2026-12-17 | One-screen phone layout: wok, actions and a tabbed condiment tray that follows the cooking step | proof/2026-12-17-phone-one-screen.jpg | "Udah aku coba di hape, enak sekarang, tapi enakkan main di desktop karena gede" |
| 2026-12-17 | Landscape phone layout: big wok on the left, order, controls and condiment tray on the right | proof/2026-12-17-phone-landscape.jpg | Asked for it ("Yes, add landscape") |
| 2026-12-17 | Fredoka font, the owner's logo, sosis, bakso, petai, bawang goreng and four new dishes | proof/2026-12-17-logo-fredoka-desktop.jpg | Chose Fredoka and new ingredients; sent the logo |
| 2026-12-17 | WTL Game OS opening (mark and reveal from While-True-Lab/wtl-game-os PR 8), Skip button, "Powered by WTL Game OS" | proof/2026-12-17-wtl-game-os-bumper.jpg | Asked for it ("Bumper nya tolong pake WTL game os") |
| 2026-12-17 | Sauces and oil poured from a measuring spoon (sdt small, sdm big) with "+1 sdt kecap asin, total N" label; live Asin/Manis/Pedas gauges against the order | proof/2026-12-17-spoon-taste-gauges.jpg | Players were unsure how much kecap went in and whether it was too salty |
| 2026-12-17 | Stir sound rebuilt: friction scrape through a ringing wok body, rice rustle, sreek-sreek-cheng stroke rhythm on Oseng, sizzle swell after each stroke | proof/2026-12-17-spoon-taste-gauges.jpg | Asked for a spatula-on-wok sound like YouTube videos; owner played it: "aman" |
| 2026-12-17 | Steam drawn as soft rising puffs and curling wisps, thicker with heat and each stroke | proof/2026-12-17-steam-wisps.jpg | Asked for the fine steam to be more visible — reaction pending |
| 2026-12-18 | Visual v2 local preview with street cart, wok, order checklist, garnish and customer reactions | proof/2026-12-18-v2-game1280.jpg | Requested upgrades 1–4, feedback pending |

## Handover

Built: Version 2.0 of the static browser game with a night cart, touch and keyboard controls, cooking audio, seasoning gauges, plating, reactions, scoring and downloadable recipes.
Not built: Saved cookbook, combo mode and warung progression remain outside this release.
Made-up data to replace: None. Customers and orders are fictional by design.
Not known yet: Physical phone behavior and live verification of the v2.0 build on GitHub Pages.
