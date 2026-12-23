# STATUS — backend-de-vlerk

Overdrachtspunt tussen sessies. Werk dit bestand bij na elke ronde.

## Stand van zaken (23 december 2026)

- Afgesplitst van `boekton-de-vlerk-front-back-end` op aanwijzing van
  Ben: alleen het beheer-demo-gedeelte (statistieken, kalender,
  demo-boekingen met status/prijs/annuleren/verwijderen). Geen
  boekingswizard en geen Mijn boeking.
- Live: https://backend-de-vlerk.bbss.pro (Cloudflare Pages-project
  `backend-de-vlerk`, noindex). Repo:
  `BBsSolutions-Hosting-FreemiumApps/backend-de-vlerk`.
- Demo zonder inlog; boekingenlijst is demo-data in `localStorage`.
  De kalender leest live vrij/bezet via https://devlerk02.bbss.pro
  (`CONFIG.apiBase`).
- Klantpagina: https://frontend-de-vlerk.bbss.pro (aparte repo).

## Open vóór echte livegang

- Beheer achter inlog (fase 2b) met de echte boekingenlijst uit de
  database; nu bewust alleen demo-data, geen echte klantgegevens
  op een publiek adres.
- Automatische mails bij annuleren (fase 2c).

## Werkwijze

- Code: eerst auditronde (alleen rapport), fixronde pas na expliciete
  goedkeuring van Ben. Eén builder per ronde.
- Commitberichten in het Nederlands. Niet pushen/deployen zonder
  expliciete toestemming.
