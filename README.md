# One — scheletro tema Laraxot

Scheletro di tema frontend minimale per Laraxot: struttura e convenzioni pronte, nessuna catena di build da mantenere finché il progetto non ne ha bisogno.

## Perché esiste

Serve a iniziare un tema nuovo senza trascinarsi Vite/Tailwind quando non servono ancora: si parte leggeri e si aggiunge la build solo quando il frontend cresce.

## Cosa fa

- Struttura base `app/`, `resources/`, `public/`, `lang/`, `docs/`.
- Nessun `package.json` né config Vite/Tailwind in root: niente build frontend da eseguire.
- Changelog e release automation configurati (`.releaserc.json`, `CHANGELOG.md`).

## Confini — cosa non fa

- Non è un tema finito con componenti pronti: è uno scheletro da specializzare.
- Non contiene logica di dominio né pagine di progetto.
- Per un frontend completo con Tailwind/Vite/Flowbite vedere il tema Zero.

## Stack e requisiti

- PHP ^8.3 (`composer.json`: `laraxot/theme_one`, MIT).
- Applicazione Laravel/Filament 5 ospite dell’ecosistema Laraxot.

## Installazione e uso

Si monta come tema dentro un’applicazione Laraxot e si personalizzano viste e asset in `resources/`. Nessun comando di build previsto allo stato attuale.

## Documentazione

Documentazione in `docs/`; changelog in `CHANGELOG.md`.

## Sviluppo

- Branch di lavoro: `dev`.
- Prima di modificare: leggere `docs/` se presente e rispettare le convenzioni Laraxot (moduli grandi e chiari, niente duplicati di dominio).
- Contributi via issue e pull request su GitHub, con descrizione del cambiamento e verifica effettuata.

## Licenza

MIT (dichiarata in `composer.json`).
