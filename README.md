# Fixed Wing Forms

CAP fixed-wing aircrew forms for TN-173, installable on phone, tablet and computer.

## Forms
- **CAPS 71-4 (16 May 2024) – AFAM-approved Proficiency Flight Profiles.** Pick a profile, check off the items, enter name/rank/CAPID, mission/sortie numbers and date, then view, print or save that profile's own pages from CAPS 71-4 with the checkmarks in the original boxes. Name, rank, CAPID, mission #, sortie # and date print in the top margin above the page border.

## Files
- `index.html` – the app (profile text and checkbox positions extracted from `caps-71-4.pdf`)
- `caps-71-4.pdf` – the original CAPS 71-4; every PDF the app saves is built from its pages
- `manifest.webmanifest`, `sw.js`, icons – home-screen install and offline use

Static site; deploy with Cloudflare Pages (no build command, output directory `/`).
