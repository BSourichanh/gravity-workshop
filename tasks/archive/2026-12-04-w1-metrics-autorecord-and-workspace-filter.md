# Task — `gravity-metrics` : Auto-record silencieux sur `Stop`, suppression simple & filtre `Workspace/Dépôt`

- **Task ID :** `TASK-UX-33`
- **Spec ID :** `SPEC-UX-12`
- **Spec source :** `specs/2026-12-04-dashboard-ux-refonte-v2.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`
- **Date / Statut :** `2026-12-04` — `done`
- **Vague :** `1`
- **Nom de vague :** `Socle Backend Auto-Record, Spans & Filtres`
- **Dépôt cible :** `gravity-metrics` (../gravity-metrics)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Supprimer la friction « À enregistrer / Ignorées » côté moteur `gravity-metrics` et doter `dashboard_provider.py` d'un filtrage natif `Workspace` + `Dépôt` partagé entre `Sessions`, `Synthèse` (`kpis`, `efficiency`, `analytics`) et `Audits`.

## Décisions figées
- Décision 1 : Sur `Stop` (`fullyIdle is True` et payload sans erreur), dès qu'une capture Gravity est active (`active_captures.json`) et qu'un travail réel a eu lieu (`>= 1` appel d'outil OU `>= 2` tours LLM dans la fenêtre), effectuer un **upsert silencieux** via `archive_conversation(..., update_sealed=True)` en mode `cycle` comme `continuous`, **sans exiger la phase `Validation`** et **sans fermer la capture active**. Rester strictement fail-safe (`exit 0`).
- Décision 2 : L'action `remove` (`apply_remove` / `_cmd_remove`) supprime uniquement l'entrée ciblée (et rapports optionnels) **sans alimenter `ignored.json`**.
- Décision 3 : `get_metrics_view` accepte `workspace: str = ""` et `repo: str = ""` (en conservant la rétrocompatibilité exacte de `project: str = ""`), filtre `records`, `kpis`, `efficiency`, `analytics`, `by_project`, `by_workspace`, `active_sessions` et `audits`, inclut `workspace`/`repo` dans `sig`, et expose `workspaces`, `default_workspace` et `repos_by_workspace`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/hooks/stop_auto_record.py` *(code)*
  - `plugin/scripts/dashboard_provider.py` *(code)*
  - `tests/test_stop_auto_record_and_analytics.py` *(test, non-code)*
  - `tests/test_dashboard_provider.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/scripts/cli.py` (vérifier uniquement par test de non-régression que `apply_remove` n'écrit pas dans `ignored.json`), `../gravity/*`.

## Ancres exactes
- `plugin/hooks/stop_auto_record.py::_window_error_or_validation_state (~L61-L188)` — *calculer `llm_calls` / `tool_calls` sur la fenêtre propre (`>= 1` outil ou `>= 2` tours LLM) sans bloquer sur `has_validation`*
- `plugin/hooks/stop_auto_record.py::_maybe_auto_record (~L190-L244)` — *upsert silencieux via `archive_conversation(..., update_sealed=True)` en `cycle` comme `continuous` sans retirer la capture active*
- `plugin/scripts/dashboard_provider.py::get_metrics_view (~L357-L400)` — *ajouter `workspace: str = ""` et `repo: str = ""` (rétrocompatible `project`), filtrer `records`/`kpis`/`efficiency`/`analytics`/`by_project`/`by_workspace`/`active_sessions`/`audits`, exposer `workspaces`/`default_workspace`/`repos_by_workspace` et intégrer à `sig`*
- `plugin/scripts/dashboard_provider.py::main (~L595-L627)` — *accepter `--workspace`/`--repo` et paramètres JSON `workspace`/`repo`*
- `plugin/scripts/cli.py::_cmd_remove (~L477-L502)` — *référence vérifiée par test de non-régression : suppression sans insertion dans `ignored.json`*
- `tests/test_stop_auto_record_and_analytics.py` — *tests upsert dès `tool_calls >= 1` ou `llm_calls >= 2` (`cycle` & `continuous`), non-upsert si vide/erreur, capture maintenue active, non-inscription dans `ignored.json` lors de `apply_remove`*
- `tests/test_dashboard_provider.py` — *tests filtrage `workspace` + `repo` (`"all"` vs dépôt précis), cohérence `kpis`/`analytics`/`audits`, présence `workspaces`/`default_workspace`/`repos_by_workspace`, rétrocompatibilité `project` et cache `since_signature`*
- `CHANGELOG.md (~L1-L40)` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev` (`../gravity-metrics`), 100 % stdlib Python 3.10+, `< 800 L`/fichier `.py`, zéro écriture workspace sur hook `Stop`, UTF-8 sans BOM, LF, `"python3"`, `_shared/` intact (`SPI-4`), contrat `SPI-1..3` rétrocompatible.

## Critères d'acceptation & Vérifications obligatoires
- [ ] Upsert silencieux sur `Stop` dès `tool_calls >= 1` ou `llm_calls >= 2` (`cycle` & `continuous`) sans fermer la capture active ; `apply_remove` n'alimente pas `ignored.json` (`AC-1`).
- [ ] `get_metrics_view` filtre par `workspace` + `repo` (rétrocompatible `project`) et expose `workspaces`, `default_workspace`, `repos_by_workspace` (`AC-2`).
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés et résultat exact des validations (`validate.py --strict`, `agy plugin validate`, `unittest`).
