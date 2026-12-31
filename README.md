# Zebby

A phone-first infusion log for people on immunoglobulin therapy (SCIG or IVIG) for CVID and other primary immunodeficiencies. It replaces the paper binder.

**Status: early test version.** Keep your paper records while testing.

## What it does

- Infusions: lot number, size and expiry per vial, needle sites on a body map, rate, times and reactions
- Lot number search
- Weekly dose plan with totals and missed infusions
- Daily symptoms, infections, lab results and appointments
- Doctor summary as a PDF, lot numbers as a spreadsheet, and backup and restore
- Photos of reactions, kept on the device and included in backups and the PDF
- Kid mode: a zebra that grows and gains a stripe with each infusion. The child picks the colour. Nothing is lost for a late or missed infusion
- Setup that lets each person choose what to track

## Where the data goes

Entries and photos stay in the browser storage of the device they are typed on. There is no account and no server, and the page's content security policy blocks it from contacting any other site. That also means clearing the browser erases the log, so save a backup often.

## Not medical advice

This is a record. It does not recommend doses, check for recalls, send reminders or alert a clinic.

## Running it

It is a static site with no build step. Serve the folder with any web server, for example `python3 -m http.server`, and open it in a browser.

| File | Purpose |
| --- | --- |
| `index.html` | The whole app |
| `sw.js` | Offline support. Change `CACHE` when files are added or removed |
| `vendor/` | jsPDF 2.5.2 and jsPDF-AutoTable 3.8.4 (MIT) |
| `fonts/` | Barlow and Baloo 2 (SIL Open Font License) |
