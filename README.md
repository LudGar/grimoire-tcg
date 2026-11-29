# Grimoire — TCG Collector

A single-page web app for tracking your Trading Card Game (TCG) physical card collection. 
Designed for collectors who want full control over their game definitions, expansion checklists, and pull-rate analytics.

---

## Features

- **Custom TCG Systems** — Define your own rarities, colors, pull rates, and stat fields (Attack, Defense, Cost, etc.).
- **Expansion Management** — Organize sets with abbreviations, release dates, series/IP grouping, and custom sections (Booster, Starter, Special, Promo).
- **Card Catalog** — Add cards with names, numbers, types (Leader/Unit/Skill/Item), elements, images, and effect text. Drag-and-drop reordering.
- **Collection Tracking** — Mark cards as owned, set quantities, and track duplicates. You change them in the grid view, where each tickmark shows how many you own; the binder and storage box only show them.
- **Visual Checklists** — Grid view and realistic **Binder view** with ring-bound pages, pocket sizes (4/9/12/16), and cover/divider designer. Click a card in a set's card list to turn to its page and open it; stepping to the next or previous card turns the pages with you.
- **Themes** — Five built-in themes, plus one of your own: pick a background and an accent, and the rest is worked out so text stays readable. Kept in this browser.
- **Storage Box** — Your spare copies (everything beyond the first) stand in a box as edges colored by element, sorted behind rarity dividers. Move across them to flip through and see each card, click to open a card, and copy the whole list as text for trading.
- **Pull Rate Analytics** — Per-rarity completion bars, theoretical odds, and booster/box counters calculated automatically from your tracked cards.
- **Search with Quick Add** — Find any card by name (in any of the four languages), number (`bt09 27`) or rarity across all sets, and count it into your collection right there. Press `/` to open it.
- **Home Dashboard** — "Recently Added" and "Rarest Pulls" highlights per system.
- **Themes** — Switch between *Grimoire Ledger*, *Gilt Reliquary*, *Moonlit Athenaeum*, *Black*, and *Light*.
- **Multilingual** — Interface and card data in **Korean**, **English**, **German** and **Japanese**. Card translations are machine-made and unofficial.
- **Sign-in & Sync (optional)** — Sign in to keep your collection in step across devices (Supabase). Signed out, everything stays in your browser.
- **Import / Export** — Export your collection progress as JSON, or import it on another device. Expansion card lists can also be exported/imported independently.
- **Image Hosting** — Point expansions to a custom image base URL (e.g., GitHub Pages) with automatic fallback to original sources. Includes a Python helper script to batch-download card art.
- **eBay Prices & Collection Value** — Card tiles and the detail view show the median asking price of active eBay listings for every printing; the stats bar shows what your copies of the current expansion are worth, and Home shows your total collection value, value per expansion and a value-over-time chart. See [eBay Prices](#ebay-prices).
- **Add to Home Screen** — On a phone, use the browser's *Add to Home screen* to open Grimoire from its own icon, without the browser bars. It still needs a connection.
- **Static-First** — Runs entirely in the browser with `localStorage` persistence. Optionally backed by a lightweight Python server (`server.py` + SQLite) for local development.

---

## Tech Stack

- **Frontend:** Vanilla HTML/JS with a custom template runtime (`dc-runtime`) that compiles `x-dc` templates to React 18 components.
- **Styling:** Inline CSS via design tokens (CSS custom properties) — no build step required.
- **State:** `localStorage` (primary on GitHub Pages) with optional `fetch` to `/api/state` for local server usage.
- **Data:** The card database is loaded from Supabase. `grimoire-data.json` in the repo is the fallback while Supabase can't be reached, and what a local preview shows. Card pictures are served from the repo.

---

## Publishing Card Data

1. Put the exported `grimoire-data.json` into the repo folder. Add `?source=live` to a local preview's
   address to compare it with what is published.
2. If it names new pictures, commit and push those first.
3. Run the publish script with your Supabase secret key (kept outside this repo). It shows what
   changes, refuses to remove cards or sets unless told to, and updates the site's data and the
   price job's card list together. The last ten versions are kept and can be restored.
4. Commit `grimoire-data.json` too, so the fallback copy stays current.

Visitors can only read: writing needs the secret key.

---

## eBay Prices

Card tiles (hover the card, or a variant tick in the grid view) and the card detail view show the median asking price
of active eBay Buy It Now listings for each printing. Your collection's value - owned copies x that
median, per expansion and in total - is shown in the expansion stats bar and on Home, along with a
value-over-time chart.

Prices are refreshed every three days by a scheduled job in the Supabase database; the eBay API keys
are stored there and never appear in this repo or the page. Every refresh appends a dated point to
each card's history, which is what the timeline is drawn from. `grimoire-prices.json` is the
fallback the page uses while the database can't be reached, so it can be older than what you see
normally. Values are computed on the page; your owned cards stay in your browser unless you sign in to sync.

**Estimates.** An L, C, CC, R, RR, SR or UR card without matching listings is given an estimate: the
median price of that rarity in its own set (when at least three cards there are listed), otherwise in
the same kind of set. Common and rare parallels have no listings at all, so CC is valued like R and RR
like SR. Estimates are marked with ≈, are added up separately from listed prices, and give way to a
real price as soon as one appears. They are left out of the value chart, the most valuable cards and
the price changes. Other rarities and promos without listings show no price and are counted as
"without listings" rather than valued at zero.

---
