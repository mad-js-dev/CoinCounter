# CoinCounter

Static coin calculator for supermarket safeboxes (Spain). One screen,
two tabs (Monedas sueltas / Paquetes cerrados), steppers ±1/±10 with
hold-to-repeat, **nothing ever saved** — no storage, no backend, no
cookies.

**Live:** https://mad-js-dev.github.io/coincounter-app/

## Structure
- `index.html` — the whole app (single file, vanilla HTML/CSS/JS).
- Packet contents follow the Banco de España standard
  (1/2/5c ×50, 10/20/50c ×40, €1/€2 ×25).

## Docs
Specs + decision log: private mirror `mad-js-dev/coincounter`
(`decisions/0001-0004`, `specs/`) and the wiki hub.
Deploy steps: see the notebook's `runbooks/deploy.md`.
