# Clipper Fuel Planner

A single web page that tells a King Air 350 crew how many gallons to buy at each stop so FBO fees are waived and extra fuel goes on where it is cheapest. It is a purchasing aid and does not replace flight planning, weight and balance, or the PIC's fuel decision.

Live page: https://craigvz0815.github.io/FuelPlanner/

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole planner. No build step and no server. |
| `manifest.webmanifest`, `sw.js` | Home Screen install and the Android share target. |
| `icon-*.png` | App icons. |
| `logo*.svg` | King Air 350 mark. The planner carries its own copy inside `index.html`. |

## Where the data lives

No airport, fee or fuel-price data is stored in this repository. The FBO library is a Google Sheet behind a crew passcode. A device loads it once with the passcode and keeps the last copy for offline use.

- Importing an itinerary in the planner adds that trip's FBO fee and fuel lines to the sheet. The PDF is not stored.
- Any pilot with the passcode can report fees after asking FBO staff. A report overrides the itinerary figures.
- The Apps Script behind the sheet holds the passcode and is not kept here.

## Updating the planner

1. In this repository choose **Add file > Upload files** and drop in the new `index.html`. It replaces the old one.
2. Commit. The live page updates within about a minute.
3. On a phone, tap the round refresh button at the top of the planner. The version number is beside it.

GitHub keeps every earlier version under **History**.
