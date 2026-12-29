# Baku Business Explorer

Check a location in Baku before you sign the lease.

**Status: in development. Not launched, no public demo yet.** The source code is private.

![Overview dashboard](media/overview.png)

## What it does
- Counts mapped businesses and direct competitors within 250 m, 500 m and 1 km of a point
- Models start-up cost, monthly profit, break-even customers and payback in three scenarios
- Lists neighbourhoods where a kind of business is rarer than the city mix suggests
- Compares locations and produces a printable report

## What it does not do
It has no footfall data and no company's real revenue. Customer numbers are assumptions you should test. Map data is volunteer-collected and incomplete.

## Walkthrough
[Watch the demo](media/demo.mp4) (recorded from the app running locally, with a test account).

| Landing page | Area finder | Map | Report |
|---|---|---|---|
| ![](media/landing.png) | ![](media/finder.png) | ![](media/map.png) | ![](media/report.png) |

## Built with
Node.js and its built-in SQLite with no server packages, plain JavaScript in the browser, MapLibre GL, OpenFreeMap tiles. Accounts and plan limits are enforced on the server. Payments are wired to Stripe in test mode only. Much of the code was written with AI help.

Map data © OpenStreetMap contributors, available under the [Open Database Licence](https://opendatacommons.org/licenses/odbl/).

Text and screenshots © 2026 Wali Lambert. All rights reserved.

Photos in the screenshots come from Wikimedia Commons and Openverse under free licences (CC0, CC BY, CC BY-SA); the running site credits each author. Map © OpenStreetMap contributors.
