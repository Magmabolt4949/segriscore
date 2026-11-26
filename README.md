# SegriScore

Household waste segregation scoring for gated housing societies. Built for BITSPreneur 2026 (PIEDS, BITS Pilani).

**Team:** Kanav Modi, Darsh Sawla, Manomay Kale, Varad Antarkar, Ridam Chittora

## What it does

- **Collector app:** scan the flat's QR code and mark each of the 4 streams (wet, dry, sanitary, special) as segregated or mixed in a few seconds. Hindi toggle included.
- **Resident view:** a private weekly score, the monthly rebate earned, and a bilingual "Which bin? / कौन सा डिब्बा?" search.
- **RWA dashboard:** tower-wise compliance, red-flag flats with WhatsApp reminders, a rebate ledger, kg weigh-ins and a CPCB-style report export.
- **Setup:** add towers and floors, print QR sticker sheets, or load 14 days of sample data for a demo.

## Run it

It's a single static `index.html` with no build step. Open it in a browser, or deploy the folder to any static host. Data is saved on the device (localStorage).

## Built from validation

57 survey responses and on-ground interviews shaped this MVP:
- Scores are private, because 46% only accept a score if it stays private.
- The "Which bin?" guide was added because 32% weren't sure what goes where.
- Pricing is ₹10 per flat per month, after pushback from RWAs.
