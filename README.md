# Medical Inventory Tracker (Google Sheets)

A Google Sheets–based pharmacy and medical-supplies inventory tracker that I built for a field clinic pharmacy. It keeps a live stock register of ~480 line items (medicines, lab reagents, consumables, dressings, vaccines and equipment) and a formula-driven dashboard for stock control and expiry management.

> **Data note:** the data in this repository is **test data**, provided to demonstrate how the tracker works.

## What's inside

| File | Description |
|---|---|
| `Medical_Inventory_Tracker.xlsx` | Export of the Google Sheet with all three tabs, formulas, pivot tables and charts |
| `data/inventory_data.csv` | The stock register as plain CSV |

### Sheets

1. **Stock register (`sheet1`)**: one row per product batch: expiry date, product name, route of administration, drug category, priority status (Critical / Urgent / Regular / Non-essential), stock on hand, re-order level, status and notes.
2. **RawData**: the cleaned register that feeds the dashboard, with re-order levels set at 50% of stock on hand and columns for periodic stock counts.
3. **Dashboard**: live KPIs and summaries:

| Metric | Formula |
|---|---|
| Total stock items | `=COUNTA(RawData!B2:B484)` |
| Urgent items | `=COUNTIF(RawData!E2:E484,"URGENT")` |
| Items below re-order level | `=COUNTIFS(RawData!F2:F484,"<"&RawData!G2:G484)` |
| Expiring in < 30 / < 90 days | `=COUNTIF(RawData!A2:A484,"<="&TODAY()+30)` |
| Already expired | `=COUNTIF(RawData!A2:A484,"<"&TODAY())` |

It also has `QUERY`-based summaries by drug category and priority, a category × priority pivot table, and charts.

## Using it

- **Google Sheets:** upload `Medical_Inventory_Tracker.xlsx` to Google Drive and open with Google Sheets (the `QUERY` summaries recalculate there).
- **Excel:** opens directly. Core `COUNTIF` metrics and pivots work, but the `QUERY` blocks show their last computed values.

## Related projects

- [ACO-Procurement](https://github.com/Yensombre/ACO-Procurement): optimises reorder points and order quantities for the same kind of medicine list.
- [unisfa-ghanmed4-health-dashboard](https://github.com/Yensombre/unisfa-ghanmed4-health-dashboard): R Shiny dashboard for personnel health screening.

## Author

Capt. Prince Ezekiel Yensombre Allan, PharmD, MSc Pharmacometrics.
