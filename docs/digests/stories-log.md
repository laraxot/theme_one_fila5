---
title: "Story condensate"
type: digest
status: active
qmd: "story chiuse condensate decisione esito log"
---

# Story condensate

Voci condensate per il tetto di 100 `.md` (ADR Xot 0045). Testo integrale: `git show 45beddfab6df:docs/<file>` nel repo del pacchetto (serve la storia: `git fetch --unshallow`).

## Organizzazione docs — Theme One

`stories/0004-docs-organization.story.md` · done · 2026-10-21

**Context and Problem Statement**

**Decision Drivers**

- Richiesta utente / acceptance criteria della story
- Vincoli BMAD, second brain, Pest gate e dati sacri

**Considered Options**

- Status quo (non fare)
- Implementare come descritto nel Decision Outcome

**Decision Outcome**

**Obiettivo**

Rendere la documentazione del tema One navigabile e coerente: un indice canonico,
nessun duplicato case-only, frontmatter/qmd completi, blueprint Filament esplicito
e debito storico tracciato senza riscrivere il contenuto di dominio.

**Baseline verificata**

- 115 file `.md`; 3 senza frontmatter, 48 senza `qmd`.
- 19 `.lock` stale del task `docs-100-merge` (2026-10-05, PID non attivi).
- Coppie che collidevano su filesystem case-insensitive:
  `ARCHITECTURE.md`/`architecture.md`, `FRAMEWORKS.md`/`frameworks.md`,
  `PRD.md`/`prd.md`, `README-en.md`/`readme-en.md`, `SCHEMA.md`/`schema.md`. […]

## Docs zen: convenzioni .md del tema One

`stories/0005-docs-zen-conventions.story.md` · done · 2026-11-25

**Context and Problem Statement**

Story ombrello `laravel/Modules/Xot/docs/bmad/stories/docs-zen-conventions-swarm.story.md` (lane D).
Rumore nei docs (alias, copie, template inventati, nomi non conformi) degrada QMD e confonde gli agenti.

**Decision Drivers**

- Richiesta utente / acceptance criteria della story
- Vincoli BMAD, second brain, Pest gate e dati sacri

**Considered Options**

- Status quo (non fare)
- Implementare come descritto nel Decision Outcome

**Decision Outcome**

**Perche'**

Story ombrello `laravel/Modules/Xot/docs/bmad/stories/docs-zen-conventions-swarm.story.md` (lane D).
Rumore nei docs (alias, copie, template inventati, nomi non conformi) degrada QMD e confonde gli agenti.

**Prima / Dopo**

| Metrica | Prima | Dopo |
|---|---:|---:|
| file .md | 120 | 111 |
| copie esatte (md5) | 0 | 0 |
| nomi datati | 0 | 0 |
| nomi non kebab | 2 | 2 | […]

## PHPStan gate check — Themes/One (swarm 21 moduli)

`stories/0007-quality-gates-phpstan-swarm.story.md` · done · 2026-09-23

**Context and Problem Statement**

**Decision Drivers**

- Richiesta utente / acceptance criteria della story
- Vincoli BMAD, second brain, Pest gate e dati sacri

**Considered Options**

- Status quo (non fare)
- Implementare come descritto nel Decision Outcome

**Decision Outcome**

**Contesto**

Task swarm: 21 agenti paralleli, uno per Modulo/Tema, per eseguire PHPStan e
sistemare le segnalazioni reali, poi git status + BMAD + second brain per
modulo. Questo agente ha lavorato SOLO su `laravel/Themes/One`.

Nota preesistente in `docs/phpstan-level10-analysis.md`: il gate canonico del
progetto gira su `laravel/phpstan.neon` con perimetro `Modules` (non
`Themes`), quindi una corsa scoped su `Themes/One` non è direttamente
equivalente al gate globale. Questa story registra evidenza/comando/esito
della corsa scoped richiesta esplicitamente dal task swarm, senza sostituirsi
al gate canonico. […]

## Organizzazione docs — Theme One

`stories/0008-docs-organization.story.md` · done · 2026-10-21

**Context and Problem Statement**

**Decision Drivers**

- Richiesta utente / acceptance criteria della story
- Vincoli BMAD, second brain, Pest gate e dati sacri

**Considered Options**

- Status quo (non fare)
- Implementare come descritto nel Decision Outcome

**Decision Outcome**

**Obiettivo**

Rendere la documentazione del tema One navigabile e coerente: un indice canonico,
nessun duplicato case-only, frontmatter/qmd completi, blueprint Filament esplicito
e debito storico tracciato senza riscrivere il contenuto di dominio.

**Baseline verificata**

- 115 file `.md`; 3 senza frontmatter, 48 senza `qmd`.
- 19 `.lock` stale del task `docs-100-merge` (2026-10-05, PID non attivi).
- Coppie che collidevano su filesystem case-insensitive:
  `ARCHITECTURE.md`/`architecture.md`, `FRAMEWORKS.md`/`frameworks.md`,
  `PRD.md`/`prd.md`, `README-en.md`/`readme-en.md`, `SCHEMA.md`/`schema.md`. […]

## Docs zen: convenzioni .md del tema One

`stories/0009-docs-zen-conventions.story.md` · done · 2026-11-25

**Context and Problem Statement**

Story ombrello `laravel/Modules/Xot/docs/bmad/stories/docs-zen-conventions-swarm.story.md` (lane D).
Rumore nei docs (alias, copie, template inventati, nomi non conformi) degrada QMD e confonde gli agenti.

**Decision Drivers**

- Richiesta utente / acceptance criteria della story
- Vincoli BMAD, second brain, Pest gate e dati sacri

**Considered Options**

- Status quo (non fare)
- Implementare come descritto nel Decision Outcome

**Decision Outcome**

**Perche'**

Story ombrello `laravel/Modules/Xot/docs/bmad/stories/docs-zen-conventions-swarm.story.md` (lane D).
Rumore nei docs (alias, copie, template inventati, nomi non conformi) degrada QMD e confonde gli agenti.

**Prima / Dopo**

| Metrica | Prima | Dopo |
|---|---:|---:|
| file .md | 120 | 111 |
| copie esatte (md5) | 0 | 0 |
| nomi datati | 0 | 0 |
| nomi non kebab | 2 | 2 | […]

## PHPStan gate check — Themes/One (swarm 21 moduli)

`stories/0011-quality-gates-phpstan-swarm.story.md` · done · 2026-09-23

**Context and Problem Statement**

**Decision Drivers**

- Richiesta utente / acceptance criteria della story
- Vincoli BMAD, second brain, Pest gate e dati sacri

**Considered Options**

- Status quo (non fare)
- Implementare come descritto nel Decision Outcome

**Decision Outcome**

**Contesto**

Task swarm: 21 agenti paralleli, uno per Modulo/Tema, per eseguire PHPStan e
sistemare le segnalazioni reali, poi git status + BMAD + second brain per
modulo. Questo agente ha lavorato SOLO su `laravel/Themes/One`.

Nota preesistente in `docs/phpstan-level10-analysis.md`: il gate canonico del
progetto gira su `laravel/phpstan.neon` con perimetro `Modules` (non
`Themes`), quindi una corsa scoped su `Themes/One` non è direttamente
equivalente al gate globale. Questa story registra evidenza/comando/esito
della corsa scoped richiesta esplicitamente dal task swarm, senza sostituirsi
al gate canonico. […]
