# Collector's Little Helper™ — Community Edition

> A coin catalogue starter kit for personal collectors. Personal, non-commercial use.

**Describe a coin → ask any AI assistant (or skip it) → check the entry → paste into your catalogue.**

Version 1.7.2 — see the [version history](https://sparkerkevscoins.github.io/collectors-little-helper) for what's changed.

**Upgrading from v1.7.1?** Nothing has moved. The new catalogue is optional; it adds an INDEX section that breaks your owned coins down by denomination (unique coins, total coins and estimated value for 1c to $10, other values, and pre-decimal). To move across, copy your Holdings rows from B to AF and paste them at column B of the new workbook.

**Upgrading from v1.7?** Nothing has moved: download the new Entry Form. The new catalogue is optional; it adds new metals (Copper, Zinc Alloy, Silver (.500), Silver Plated, Gold (.9167)) and December 2026 exchange rates. v1.7.1 also adds a Check Without AI button and a one-page printable First Coin guide (`CLH_First_Coin_Guide.pdf`).

**Upgrading from v1.6?** Nothing has moved: copy your Holdings rows from B to AF and paste them at column B of the new workbook. v1.7 holds 5,000 coins, keeps each Item ID fixed to its row, lets you filter Holdings, and accepts pre-decimal and world denominations (Penny, Florin, 10 Pfennig). **From v1.5:** the v1.6 and v1.7 catalogues add three columns for graded coins (AD–AF); copy B to AC instead. Full steps are in the workbook's START HERE tab, section ⑦.

---

## What's in the kit

| File | Purpose |
|---|---|
| `CLH_Catalogue.xlsx` | Protected Excel workbook — your master database |
| `CLH_Entry_Form.html` | Form for adding and updating coins, with or without an AI assistant, including graded (slabbed) coins — open in any browser |
| `CLH_QuickStart_Guide.html` | Printable quick start guide and field reference |
| `CLH_First_Coin_Guide.pdf` | One printed page: add your first coin, step by step, with or without an AI |
| `CLH_First_Coin_Video.mp4` | The same first coin, as a two-and-a-half-minute video with voiceover and captions |
| `CLH_Welcome_Video.mp4` | 90-second welcome: why Kev built the kit (his Dad's collection), who it's for and where to start |
| `CLH_INDEX_Tour_Video.mp4` | Two-minute tour of the INDEX tab: what the totals tell you and where to look next |
| `CLH_Update_Remove_Video.mp4` | Two-minute guide: change a coin with the Update a Coin tab, mark one as Sold, or clear a row added by mistake |
| `CLH_Filters_Video.mp4` | One-minute guide: find coins with the Holdings filter arrows, and why sorting is switched off |
| `CLH_Resources.html` | Curated guide to trusted dealers, communities, books and research sources, plus the kit author's own collecting story |

All five videos play on the site's [Watch and learn](https://sparkerkevscoins.github.io/collectors-little-helper/#videos) section.

`index.html` is the live download page (hosted via GitHub Pages) — it's the site itself, not a file you save alongside the others.

---

## Five steps to add a coin

1. **Describe your coin** — *Entry Form → New Entry tab*. Fill in what you know — the gold fields are the must-haves. Adding several coins? Click + Add Another Coin for each one. Then click Generate Entry and Copy to Clipboard.
2. **Ask any AI assistant** — *A new chat in Claude, ChatGPT, Gemini or Copilot*. Paste what you copied — the full instructions are already included. The AI replies with a grey code box (one block of labelled lines per coin) and a short summary of what it filled in and what it left blank. No AI? On the New Entry tab, click Check Without AI instead of Generate Entry, and go straight to step 4.
3. **Check the reply** — *Entry Form → Check & Copy tab*. Paste the AI's whole reply and click Check. Yellow cells were tidied automatically; red cells need you. Then click Copy rows for Holdings.
4. **Paste into your catalogue** — *CLH_Catalogue.xlsx → Holdings tab*. Click column B (Item Type) in the first empty row and paste (Ctrl+V on Windows, Cmd+V on Mac). The grey columns fill themselves.
5. **Save and back up** — *Your spreadsheet app*. Save (Ctrl+S / Cmd+S) and keep a copy somewhere other than this computer.

### Stuck?

| If this happens… | Do this |
|---|---|
| I don't know some of the details | Leave them blank. The AI fills only what it's sure of. For research, see the Resources page. |
| I'd rather not use an AI | On the New Entry tab, fill in the form and click Check Without AI instead of Generate Entry. It checks your entry against the catalogue's lists and gives you a row for Holdings. You won't get the AI's help with gaps, and that's fine. You can also type straight into Holdings: the dropdowns do most of the work. |
| The AI's reply has no grey code box, or the checker finds no entries | Ask the AI: "Please resend each entry inside a code block, with every field on its own line as Field name: value." |
| Check & Copy shows red cells | Fix the value in the box and click Check again — or copy anyway and correct that cell in the spreadsheet. Any field the AI left out is left blank — you'll see a note. |
| Excel says the cell is protected | You clicked a grey column. Click column B of an empty row and paste again. |
| Item ID or another grey column is blank | Item ID needs Country, Year and Title. Currency and Full Denomination need Denomination. The value columns need Acq. Price or Est. Value. |
| I need to change a coin I've already added | Entry Form → Update a Coin tab. Paste in the coin's row from Holdings, change it yourself or with the AI, then paste the updated row back over the same row at column B. |
| I need to remove a coin, or the example in row 2 | Sold or given away: change its Status to Sold. Added by mistake: select its cells from B to AF and press Delete. Select the cells, not the whole row, which is protected. |
| The Entry Form's buttons don't work on my iPad or iPhone | Use the online Entry Form in Safari: sparkerkevscoins.github.io/collectors-little-helper/CLH_Entry_Form.html. A downloaded copy opened from Files can't run its buttons. Nothing you type is sent anywhere. |
| I want to see only some coins (Wanted, one country, one denomination) | Use the filter arrows on the Holdings header row: you can filter on any column, and filtering changes nothing. Sorting is switched off on purpose: allowing it would mean unlocking the grey columns, and then a row pasted one column out could overwrite your formulas. To see your coins in a different order, copy Holdings into a new workbook and sort the copy. |
| Can I write the Item ID on a coin's holder? | Yes. Each Item ID is fixed to its row, so it doesn't change when you add, update or clear other coins. |
| My coin is pre-decimal or from another country | Type the denomination as a word: Penny, Florin, Half Crown, or as it's written on the coin (10 Pfennig). Decimal coins stay as numbers: 2 for $2, 0.5 for 50c. |
| I have a mint or proof set | While it's intact, keep it as one row with Item Type Set: that's how sets are bought, priced and sold. If you'd rather list each coin, give each coin its own row with From Proof Set? = Yes and the set's name in Notes. Don't put a value on the set and on its coins as well, or INDEX counts it twice. |
| Where are my totals? | CLH_Catalogue.xlsx → INDEX tab. |
| What does a term mean? | Entry Form → Glossary & Resources tab, or the Quick Reference in the Quick Start Guide. |

The same five steps and Stuck? table appear in the Entry Form's How to Use tab, the Quick Start Guide, and the catalogue's START HERE tab.

No macros. No special software. No subscriptions. Works in Microsoft Excel, Google Sheets and LibreOffice Calc.

---

## Getting started

Open `CLH_QuickStart_Guide.html` first — it covers:
- The title naming convention
- Field guide (required vs optional)
- The five steps to add a coin, and what to do if you get stuck
- The collector's journey: record, understand, organise, protect and pass on
- Finishes and mintage explained, looking after your coins, and what to do if you've inherited a collection (including sorting before you value)
- Glossary of numismatic terms (Proof, UNC, NIFC/NCLT, mintmarks, grading, storage formats and more)
- A pre-purchase checklist for first-time buyers

Then `CLH_Resources.html` for a curated guide to trusted dealers, communities, books, YouTube channels, shows and societies — plus the author's own collecting story.

---

## Live site

[sparkerkevscoins.github.io/collectors-little-helper](https://sparkerkevscoins.github.io/collectors-little-helper)

---

## Licence

© 2026 Kevin Burdette (Sparker Kev's Coins). All rights reserved.

Collector's Little Helper™ is a trademark of Kevin Burdette (Sparker Kev's Coins), Brisbane, Australia.

This kit is licensed under **Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0)**.

**You may:** download and use this kit for your own personal coin collection; share the unmodified kit with other collectors with attribution intact.

**You may not:** sell or commercially distribute this kit; rebrand it as your own work; use it as the basis of a commercial product or service without written permission.

Attribution required on any shared copy:
> *"Collector's Little Helper™ by Kevin Burdette (Sparker Kev's Coins) — sparkerkevscoins@gmail.com"*

See [`LICENSE`](LICENSE) for the full licence text.

---

## Contact

**Kevin Burdette — Sparker Kev's Coins**  
Brisbane, Australia  
sparkerkevscoins@gmail.com

For permissions beyond the scope of this licence, or to report issues with the kit, please get in touch.
