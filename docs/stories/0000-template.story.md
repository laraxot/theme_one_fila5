---
<<<<<<< HEAD
title: "<!-- short problem + chosen outcome -->"
type: story
status: proposed # proposed | in-progress | review | done | superseded | cancelled
date: YYYY-MM-DD
module: <!-- Owner module/theme, e.g. One -->
epic: # optional
decision-makers: # optional list (MADR 4.0.0 RACI)
consulted: # optional
informed: # optional
related:
  - # relative links to ADR, contracts, sibling stories
qmd: "bmad story template MADR <!-- keywords -->"
---

<!-- Copia del template unico laravel/Modules/Xot/docs/stories/0000-template.story.md (ADR Xot 0059).
     Nuova story: docs/stories/NNNN-titolo-con-trattini.story.md nel modulo/tema owner
     (laravel/Modules/<Mod>/docs/stories/ o laravel/Themes/<T>/docs/stories/; cross-module:
     docs/stories/ alla root). Sequenza NNNN per cartella: il prossimo numero libero.
     docs/bmad/stories/ non si usa piu' (ADR ../../../../Modules/Xot/docs/adr/0059-story-solo-in-docs-stories.md).
     Eccezione al numero: solo questo template, `0000-template.story.md`.
     Nomi numerati: ../../../../Modules/Xot/docs/adr/0055-story-sempre-numerate-nnnn.md
     Corpo MADR: ../../../../Modules/Xot/docs/adr/0039-bmad-stories-use-madr.md · MADR 4.0.0: ../../../../Modules/Xot/docs/adr/0049-adopt-madr-4.md
     Gate: Modules/Xot/tests/Unit/Docs/BmadStoriesAreMadrFormatTest.php,
           Modules/Xot/tests/Unit/Docs/StoryFilenamesAreNumberedTest.php
     ADR gemello (MADR 4.0.0 completo): ../../../../Modules/Xot/docs/adr/0000-template.md
     Corrispondenze con forme BMAD precedenti:
     - Fact-gate → Context and Problem Statement + Decision Drivers
     - Fix / Decision → Decision Outcome
     - Pest / verification → Confirmation + Esito -->

# <!-- Title: the problem solved and the outcome chosen -->

## Context and Problem Statement

<!-- 2–3 sentences. End with the question this story answers. -->

## Decision Drivers

- <!-- force or constraint that weighs on the choice -->

## Considered Options

- <!-- option 1 -->
- <!-- option 2 -->

## Decision Outcome

Chosen option: "<!-- option -->", because <!-- driver that justifies it -->.

### Consequences

- Good, because <!-- … -->
- Bad, because <!-- … -->
- Neutral, because <!-- optional -->

### Confirmation

<!-- How we know the work respects the decision: Pest filter, PHPStan scope,
     review checklist, or documented skip (e.g. host 10.100.200.15). -->

<!-- Optional (MADR 4.0.0): ## Pros and Cons of the Options — one ### per option
     with Good/Neutral/Bad, because …; ## More Information — links, supersedes,
     when to revisit. Put them here, before the BMAD extensions. -->

## Acceptance Criteria

- [ ] <!-- observable AC 1 -->
- [ ] <!-- observable AC 2 -->
- [ ] Sprint key `Module/slug` updated in `docs/sprint-status.yaml`

## Esito

<!-- Fill when status → done. Example:
Pest: N passed (A assertions) / skip reason if any
PHPStan: Modules/<Mod> OK | not applicable (docs-only)
Sprint: Module/slug → done
-->
=======
title: "STORY — <!-- problema + soluzione in una riga -->"
type: story
status: proposed            # proposed | in-progress | review | done | cancelled
date: YYYY-MM-DD
module: <!-- NomeModulo -->
decision-makers:
qmd: "bmad story MADR template Context Drivers Options Outcome Confirmation"
related: []
---

<!-- File: docs/bmad/stories/<slug>.story.md (o docs/stories/).
     Formato obbligatorio: MADR breve (stesso scheletro del harness ADR).
     SSoT template: Modules/Xot/docs/bmad/stories/0000-template.story.md
     Gate: Modules/Xot/tests/Unit/Docs/BmadStoriesAreMadrFormatTest.php -->

# <!-- Titolo: il problema risolto e la soluzione scelta -->

## Context and Problem Statement

<!-- 2-3 frasi. Chiudi con la domanda a cui la story risponde. -->

## Decision Drivers

- <!-- forza, vincolo, reclamo utente, invariante di dominio -->

## Considered Options

- <!-- status quo / non fare -->
- <!-- opzione scelta -->

## Decision Outcome

Scelta: **<!-- opzione -->**, perché <!-- driver -->.

### Consequences

- Buono, perché <!-- … -->
- Cattivo, perché <!-- … -->

### Confirmation

<!-- Pest (exit code + conteggio), PHPStan, o skip documentato host 10.100.200.15. -->
>>>>>>> laraxot/dev
