# Task — `gravity-architect` : Clôture auto fin Validation & état 4 phases RO

- **Task ID :** `TASK-UX-03`
- **Spec ID :** `SPEC-UX-01`
- **Spec source :** `specs/2026-11-27-dashboard-ux-phases-auto-metrics.md`
- **Acceptance Criteria Covered :** `AC-2`, `AC-3`
- **Date / Statut :** `2026-11-27` — `done`
- **Vague :** `1`
- **Nom de vague :** `Fondations continuité session & capture`
- **Dépôt cible :** `gravity-architect` (../gravity-architect)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Actuellement, la clôture `gravity-metrics` en fin de phase Validation repose sur une instruction prompt manuelle, et `dashboard_provider.py` n'expose pas l'état des 4 phases du cycle (`Conception`, `Planification`, `Production`, `Validation`). Ce lot automatise de manière silencieuse et *best-effort* la clôture lors de `sync_tracking.py --ack-editorial` (uniquement si WIP propre) et expose `cycle_phases` en lecture seule dans `dashboard_provider.py`.

## Décisions figées
- Dans `sync_tracking.py`, déclencher la clôture `gravity-metrics` uniquement lorsque `--ack-editorial` est passé **et** que tous les dépôts suivis sont propres (`0` WIP), en invoquant `gravity-metrics/scripts/cli.py archive <cid> --workspace <ws>` en *best-effort* (silencieux et non bloquant si `gravity-metrics` ou `cid` absent, avec `--update-sealed` si déjà scellé, jamais `--force`).
- Dans `dashboard_provider.py`, calculer `cycle_phases` (4 étapes `conception`, `planification`, `production`, `validation` + `current_phase`) en lecture seule à partir des `specs/`, `tasks/` et `delta.md`.
- Mettre à jour `SKILL.md` et `references/workflows-and-hygiene.md` pour refléter l'automatisation hybride.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/scripts/sync_tracking.py` *(code)*
  - `plugin/scripts/dashboard_provider.py` *(code)*
  - `plugin/skills/gravity-architect/SKILL.md` *(doc, non-code)*
  - `plugin/skills/gravity-architect/references/workflows-and-hygiene.md` *(doc, non-code)*
  - `tests/test_architect_auto_close_and_phases.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `core/waves.py`, `scripts/init_workspace.py`, `scripts/atelier_status.py`.

## Ancres exactes
- `plugin/scripts/sync_tracking.py::run_sync (~L123-L197)` — *clôture `gravity-metrics` silencieuse best-effort sur `--ack-editorial` avec WIP propre*
- `plugin/scripts/dashboard_provider.py::_build_waves_summary (~L415-L429)` — *ajouter helper RO de synthèse des 4 phases du cycle*
- `plugin/scripts/dashboard_provider.py::get_architect_view (~L444-L497)` — *exposer `cycle_phases` et `current_phase` dans la charge `architect`*
- `plugin/skills/gravity-architect/SKILL.md (~L17-L22)` — *mentionner auto-clôture hybride en Validation*
- `plugin/skills/gravity-architect/references/workflows-and-hygiene.md (~L38-L47)` — *documenter clôture auto sur `--ack-editorial` + filet `Stop`*
- `tests/test_architect_auto_close_and_phases.py` — *tests mockés clôture auto (WIP propre vs sale, absence plugin) et `cycle_phases`*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, zéro `git commit`/`push`/`tag` par le builder/worker.
- 100 % bibliothèque standard Python 3.10+, UTF-8 sans BOM, LF.
- Posture lecture seule stricte de `dashboard_provider.py` (zéro écriture disque, `shell=False` sur tout appel CLI).
- `sync_tracking.py --ack-editorial` ne doit jamais échouer si `gravity-metrics` n'est pas installé.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `sync_tracking.py --ack-editorial` déclenche la clôture `gravity-metrics` en *best-effort* quand `WIP` est propre et reste no-op silencieux si `gravity-metrics` est absent ou `WIP` sale.
- [ ] `dashboard_provider.py --view architect --json` retourne `cycle_phases` (4 phases) et `current_phase`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && python3 -m unittest discover -s tests -v
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
