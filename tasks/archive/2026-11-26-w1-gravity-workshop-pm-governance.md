# Task — `gravity-workshop` : Gouvernance PM, budgets Hot/Warm & réconciliation pré-refonte

- **Task ID :** `TASK-WS-01`
- **Spec ID :** `SPEC-GOV-01`
- **Spec source :** `specs/2026-11-26-spec-gov-01-pm-governance-and-git-base.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`
- **Date / Statut :** `2026-11-26` — `done`
- **Vague :** `1`
- **Nom de vague :** `M2 Gouvernance PM & Base Git`
- **Dépôt cible :** `gravity-workshop` (../gravity-workshop)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Assainir `gravity-workshop` en M2 suite à la validation M1 (`e36789a`) : résorber les dépassements de budgets Hot/Warm, verrouiller la règle mono-workspace dans `AGENTS.md`, mettre à jour `projects.json` v6, réconcilier les `4` specs et `9` tasks `ready` pré-refonte, réintégrer `docs/INDEX.md` + `9` fiches Warm (`<= 4 000` B), et corriger les 4 notes documentaires issues du handover M1.

## Décisions figées
- Décision 1 : Exécuté et commité sur `gravity-workshop/refonte/socle` via commit `45a5ee3` (`[TASK-WS-01] Fix M1 doc caveats, enforce Hot/Warm budgets and reconcile PM baseline`).
- Décision 2 : Aucune modification de `.py`, `archives/`, `tracking/snapshots/`, ni `archive/pre-refonte-*`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `projects.json` *(code/config JSON, 1/5)*
  - `AGENTS.md`, `ECOSYSTEM.md`, `ROADMAP.md`, `README.md`, `tracking/projects/*.md`, `specs/_TEMPLATE.md`, `tasks/_TEMPLATE.md`, `specs/archive/`, `tasks/archive/`, `docs/**/*.md` *(docs non-code)*
- **Exclu :** `tracking/snapshots/`, `archives/`, `archive/pre-refonte-*`, les 4 dépôts de code.

## Ancres exactes
- `projects.json::schema_version (~L1-L146)` — *passage v6, `refonte_branch: "refonte/socle"`, `shared_ssot`, `hot_budgets`, `sync_shared.py --check`*

## Critères d'acceptation & Vérifications obligatoires
- [x] `AGENTS.md` (`2 399` B <= `2 500`), `ECOSYSTEM.md` (`3 877` B <= `6 000`), `tracking/projects/*.md` (`<= 3 367` B <= `3 500`), `IMPACT.md` (`4 402` B <= `6 000`), `docs/INDEX.md` + `9` fiches Warm (`<= 3 891` B <= `4 000`).
- [x] Commit `45a5ee3` sur `gravity-workshop` `refonte/socle` (`git fsck --no-dangling` exit `0`).
