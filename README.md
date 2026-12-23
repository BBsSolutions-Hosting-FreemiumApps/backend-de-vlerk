# backend-de-vlerk

Alleen het beheer-demo-gedeelte van De Vlerk: statistieken,
bezettingskalender en demo-boekingenlijst met status, afgesproken
prijs, annuleren met reden en verwijderen.

- Live: https://backend-de-vlerk.bbss.pro (Cloudflare Pages, noindex)
- Demo zonder inlog, met demo-data in `localStorage` van de browser.
  Er staan geen echte klantboekingen in dit scherm.
- De bezettingskalender leest live vrij/bezet via de bestaande API
  op https://devlerk02.bbss.pro.
- Boekingspagina voor klanten:
  [frontend-de-vlerk](https://github.com/BBsSolutions-Hosting-FreemiumApps/frontend-de-vlerk).
- Eén `index.html`, geen buildstap. Zie `STATUS.md`.
