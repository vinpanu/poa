# POA private website

This repository serves two things on GitHub Pages:

- `app/`: Vince's private POA website (PS-046 and REQ-WEB; Build Packages M3-PK003, task R5, and M3-PK004), at https://vinpanu.github.io/poa/app/. Page code only: no health data is in any file here. It shows nothing until Vince signs in with his own POA account, then reads his day, his week and his reports through the POA connector's read actions.
- `oauth/consent.html`: the POA connector's sign-in page (Build Package M3-PK001, task T08), where Claude connects to POA.

## The retired project status site

Until 2026-12-12 the root of this site (https://vinpanu.github.io/poa/) was a password-protected project status website, refreshed every 15 minutes by the workflow "Update site data". Vince retired it on 2026-12-12: its pages (`index.html`, `assets/`), its encrypted data (`data/`), its build script (`tools/build.mjs`) and its workflow (`.github/workflows/build.yml`) were removed, and the workflow was turned off. They stay in this repository's history: the last commit that held them is the parent of the commit that removed them.
