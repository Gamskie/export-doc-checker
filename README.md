# Export Document Checker

A small, client-side web tool that cross-checks the key fields across the three core export documents — **Commercial Invoice**, **Packing List**, and **Bill of Lading** — and flags the mismatches that can hold a container at the port.

**Live demo:** open `index.html` in any browser (or via GitHub Pages). No install, no backend, nothing uploaded — all checks run in your browser.

## Why I built it
I prepare and verify export documentation every week. The hard part isn't any single document — it's **consistency**: one mismatched gross weight, package count, or HS code between the Invoice, Packing List, and B/L can delay a shipment. This tool does that cross-check in a few seconds.

## What it does
- Enter the key fields from each of the three documents (leave blanks where a document doesn't carry a field).
- **Check consistency** highlights every row where the filled values disagree, and lists each issue in plain language (e.g. `Gross weight — Invoice: "18,500" vs B/L: "18,050"`).
- Numeric fields ignore commas, spaces, and units, so `18,500 kg` matches `18500`.
- A built-in **net ≤ gross** weight sanity check per document.
- **Load sample data** demonstrates it instantly with a few deliberate mismatches.

## Tech
Plain HTML, CSS, and vanilla JavaScript — a single self-contained file, no dependencies. Designed to be readable and easy to extend (add fields in the `FIELDS` array).

## Roadmap / next
- Import fields directly from an Excel/CSV export instead of manual entry.
- Add HS-code format validation and port-code (UN/LOCODE) checks.

---
Built by **Gamma Wira Wibowo** — export operations + junior web developer. Bandung, Indonesia.
[github.com/Gamskie](https://github.com/Gamskie) · [linkedin.com/in/gammawira](https://linkedin.com/in/gammawira)
