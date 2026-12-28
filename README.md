# OHQS Pre-Listing Home Sale Repair & Inspection-Prep Scope Studio

**Live Studio:** [instabids.github.io/ohqs-pre-listing-home-sale-repair-scope-studio](https://instabids.github.io/ohqs-pre-listing-home-sale-repair-scope-studio/)

Offline-first, zero-cookie, zero-dependency browser utility helping **home sellers, listing agents, and transaction coordinators** organize pre-listing repairs and inspection-prep work by priority tier and trade, map each repair into standardized **Open Home Quote Standard (OHQS) `v1.13.0`** scope checklists (`75` published trade packs · `73` live 5-module packs · `77` municipal `.gov` permit overlays across `45` U.S. states + DC / `63` cities), and export trade-grouped anonymous **3-Bid Contractor RFP Packets** (`Bidder A / Bidder B / Bidder C`) in **Print/PDF, Markdown, CSV, and JSON**.

## Physical Safety & Privacy Boundaries

- **OHQS `STANDARD.md §3.5` Physical Safety:** All photo, measurement, and walkthrough prompts use ground-level, safe-distance documentation only — never climb roofs, never open electrical panel doors or remove dead-front covers, and never step into standing water near outlets or appliances.
- **100% Client-Side & Zero Storage:** Zero runtime `fetch()`, zero cookies, zero `localStorage`/`sessionStorage`, zero `innerHTML`, and zero server transmission of property notes or seller details.
- **Zero Price Estimates:** Organizes written scope items, site measurements, exclusions, permit checklists, and anonymous contractor RFP packets only — never dollar prices, seller-credit estimates, or legal/real-estate advice.

## Development & Validation

```bash
python3 scripts/sync_prelisting_data.py
python3 tests/validate_prelisting_studio.py
```

## Canonical Links & About InstaBids

- **Live Contractor Bid-Sheet Builder:** [instabids.ai/us/scope-checklists/contractor-bid-sheet-builder](https://instabids.ai/us/scope-checklists/contractor-bid-sheet-builder)
- **Written Scope & Change-Order Builder:** [instabids.ai/us/tools/contractor-written-scope-and-change-order-builder](https://instabids.ai/us/tools/contractor-written-scope-and-change-order-builder)
- **U.S. Building Permits Hub:** [instabids.ai/us/building-permits](https://instabids.ai/us/building-permits)
- **OHQS Coverage Directory:** [instabids.ai/us/scope-checklists/coverage](https://instabids.ai/us/scope-checklists/coverage)
- **Canonical Open-Source Hub:** [instabids.github.io](https://instabids.github.io/)

Homeowners anywhere in the US can post a job; once you send it, InstaBids finds contractors to bid on it.

## License

Code: MIT (`LICENSE`). Bundled OHQS `v1.13.0` schema & overlay data: CC BY 4.0 (`DATA-LICENSE.md`). Copyright (c) 2026 InstaBids Labs, Inc.
