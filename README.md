> Status: BACKUP SNAPSHOT, saved Dec 10, 2026 unless README says otherwise. Not live canonical.

# Shopping and GameStop Lists — Space Backup

![shopping-and-gamestop-lists-space](assets/hero.svg)

Backup snapshot of the Muse space **Shopping and GameStop Lists** (slug: `shopping-and-gamestop-lists`), saved **Dec 10, 2026**, in case the space is lost.

## What this repo holds

- `index.html` — static backup snapshot of the space's content: the Walmart shopping list (7 items, groceries $26.42, phone $103.39, total $129.81), the GameStop PS4 cart (PROTOTYPE 2 $24.99 + GTA V $9.99, subtotal $34.98), 10 Saved for Later games, and the PlayStation Store link for PROTOTYPE 2. All data is verbatim from the space's data plan.
- `client-build/` — the space's actual built client bundle (HTML shell + CSS/JS assets) as built Dec 1, 2026, preserved for fidelity. It needs the space's server actions and database to show live data, so `index.html` is the readable record.

## About the live space

The live space is a fullstack Muse space (React client + server actions + database). Built Nov 22, 2026 by combining the separate Shopping List and GameStop PS4 Games spaces, which were deleted after the combined build was verified. It has editable lists (add/delete items, check off bought items, move games between Cart and Saved for Later) and a login / sign-up feature added Dec 1, 2026 (additive only, does not gate the lists).

This repo is a backup snapshot, not the live space.
