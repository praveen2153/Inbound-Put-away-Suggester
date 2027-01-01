# Inbound Put-away Suggester

A barcode-driven web app that tells a warehouse operator where to put an inbound item. It is built with Google Apps Script and uses Google Sheets as its database.

## Features

- Search by product code (FSN) or barcode (EAN), including several EANs in one cell
- Large colour-coded put-away suggestion
- Works with barcode scanners and handheld devices
- Sound alerts for found and not-found items
- Last 5 scans, with tap to view again
- Label download as PDF or PRN (ZPL)
- Data updates in the sheet apply on the next scan, without redeploying

## How it works

1. The operator scans or types a code.
2. Apps Script searches the data tab.
3. The app shows the suggestion and item details.

## Tech stack

Google Apps Script, Google Sheets, HTML, CSS, JavaScript, jsPDF

## Project structure

| File | Purpose |
|---|---|
| `Code.gs` | Serves the page and looks up items |
| `Index.html` | User interface, sounds, history and labels |

## Setup

1. Create a Google Sheet with a tab named `Food Data`.
2. Add these headers in row 1: `product_fsn`, `EAN`, `drr`, `Vertical`, `Category`, `Suggetion`.
3. Open **Extensions → Apps Script**.
4. Add `Code.gs` and an HTML file named `Index`.
5. Select **Deploy → New deployment → Web app**, choose who has access, and deploy.

## Sample data (made up)

| product_fsn | EAN | drr | Vertical | Category | Suggetion |
|---|---|---|---|---|---|
| DEMO000000000001 | 1000000000001 | 1 | rice | Food | SPR Bulk |
| DEMO000000000002 | 1000000000002 | 1 | coffee | Food | G2 Food |

## Authors

Built by [Praveen Kumar](https://github.com/praveen2153)
