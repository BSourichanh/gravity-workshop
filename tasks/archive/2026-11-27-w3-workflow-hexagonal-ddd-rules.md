# Task — `gravity-workflow` : Intégration pragmatique Hexagonal & DDD dans règles et planner

- **Task ID :** `TASK-DOC-01d`
- **Spec ID :** `SPEC-DOC-01`
- **Spec source :** `specs/2026-11-27-hexagonal-ddd-documentation.md`
- **Acceptance Criteria Covered :** `AC-4`
- **Date / Statut :** `2026-11-27` — done *(commit `main` : `a9186e3`)*
- **Vague :** `3`
- **Nom de vague :** `Documentation Hexagonal & DDD`
- **Dépôt cible :** `gravity-workflow` (../gravity-workflow)
- **Branche attendue :** `main`
- **Dépendances :** `aucune`
- **Profil workflow :** `quick`

---

## Contexte & Objectif
Enrichir la règle à la demande `06-engineering-principles.md` (`trigger: model_decision`, `0` token `always_on`) dans `gravity-workflow` avec une section pragmatique **Architecture Hexagonale & DDD**, maintenir la synchronisation byte-à-byte avec `workspace-template/`, ajuster légèrement `AGENTS.md` (templates), `plugin/agents/planner.md` et la documentation associée (`02-charter-and-rules.md`, `docs/safety-and-hooks.md`).

## Décisions figées
- **Zéro impact `always_on` :** ne pas modifier `01-safety-boundaries.md*` ni créer un second fichier de règle dans `plugin/templates/.agents/rules/`. Tout enrichissement vit dans `06-engineering-principles.md` (`trigger: model_decision`).
- **Parité stricte byte-à-byte (vérifiée par `plugin_validator.py` et `tests/test_validators.py`) :**
  - `plugin/templates/.agents/rules/06-engineering-principles.md` == `workspace-template/.agents/rules/06-engineering-principles.md`.
  - `plugin/templates/AGENTS.md` == `workspace-template/AGENTS.md` (strictement `<= 2 500` octets).
- **Posture non bloquante en revue (`reviewer.md` exclu) :** ne pas modifier `plugin/agents/reviewer.md` afin de ne pas transformer l'Architecture Hexagonale/DDD en rejet `MAJOR` sur les scripts ou petits modules.
- **Critères pragmatiques dans `06-engineering-principles.md` :** indiquer brièvement les 3 repères (*langage ubiquitaire / Bounded Context*, *noyau domaine isolé des I/O*, *Ports & Adapteurs*) et une règle claire « Quand appliquer vs s'abstenir (KISS/YAGNI) ».

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/templates/.agents/rules/06-engineering-principles.md` *(règle template, 0 code)*
  - `workspace-template/.agents/rules/06-engineering-principles.md` *(règle workspace référence, 0 code)*
  - `plugin/templates/AGENTS.md` *(charte template, 0 code)*
  - `workspace-template/AGENTS.md` *(charte workspace référence, 0 code)*
  - `plugin/agents/planner.md` *(prompt agent, 0 code)*
  - `plugin/skills/gravity-workflow/references/02-charter-and-rules.md` *(fiche référence skill, 0 code)*
  - `docs/safety-and-hooks.md` *(doc publique, 0 code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** `plugin/agents/reviewer.md`, `01-safety-boundaries.md*`, `init_workspace.py`, `plugin/scripts/`, `plugin/_shared/`, tout code Python.

## Ancres exactes
- `plugin/templates/.agents/rules/06-engineering-principles.md (~L1-L12)` — *mettre à jour `description:` (`trigger: model_decision`) et ajouter `## Architecture Hexagonale & DDD (pragmatique)` avec critères quand appliquer vs KISS/YAGNI*
- `workspace-template/.agents/rules/06-engineering-principles.md (~L1-L12)` — *copie strictement identique byte-à-byte*
- `plugin/templates/AGENTS.md (~L15)` — *compléter le point 7 (`KISS, YAGNI, DRY, SOLID, CUPID`, Hexagonal/DDD pragmatique via `06-engineering-principles.md`), rester `<= 2 500` o*
- `workspace-template/AGENTS.md (~L15)` — *copie strictement identique byte-à-byte*
- `plugin/agents/planner.md (~L30)` — *mentionner dans le point 3 de vérifier les frontières domaine/ports/adapteurs via `06-engineering-principles.md` uniquement si la complexité métier le justifie*
- `plugin/skills/gravity-workflow/references/02-charter-and-rules.md (~L28-L32)` — *aligner la description du point 4 (`06-engineering-principles.md`)*
- `docs/safety-and-hooks.md (~L55-L61)` — *aligner la description de `06-engineering-principles.md`*
- `CHANGELOG.md (~L1-L20)` — *ajouter une entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Travail exclusif en `git worktree` isolé sur branche dédiée à partir de `main` (zéro commit/push/tag par les workers).
- UTF-8 sans BOM, fins de ligne LF (`\n`), parité stricte `plugin/templates/` <-> `workspace-template/` et `plugin/_shared/`.
- `AGENTS.md` templates `<= 2 500` octets ; `06-engineering-principles.md` conserve `trigger: model_decision` et `description:` non vide (`<= 24 000` o).

## Critères d'acceptation & Vérifications obligatoires
- [ ] `06-engineering-principles.md` et `AGENTS.md` identiques byte-à-byte entre `plugin/templates/` et `workspace-template/`.
- [ ] `planner.md`, `02-charter-and-rules.md` et `docs/safety-and-hooks.md` mis à jour dans le même lot sans lien cassé (`reviewer.md` intact).
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && python3 plugin/scripts/validate.py --workspace workspace-template --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir les fichiers modifiés, la confirmation de parité byte-à-byte `templates` <-> `workspace-template`, la confirmation `CHANGELOG.md` et les résultats exacts des 4 commandes.
