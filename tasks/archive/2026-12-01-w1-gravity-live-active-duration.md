# Task — `gravity` : Backend Live & Projection Durée Active

- **Task ID :** `TASK-MET-05`
- **Spec ID :** `SPEC-MET-07`
- **Spec source :** `specs/archive/2026-12-01-active-agent-duration.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`, `AC-3`, `AC-4`
- **Date / Statut :** `2026-12-01` — `done`
- **Vague :** `1`
- **Nom de vague :** `Moteur Durée Active (Metrics & Live)`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Basculer la durée calculée dans le cockpit Live et la projection archive → Live vers la **durée active pure** alignée sur `gravity-metrics` :
1. Exclure les attentes humaines (`USER_INPUT`) et les messages système/réveils sous-agents (`SYSTEM_MESSAGE` hors `/task-*`) du calcul incrémental des agents et des phases racine (`live_phases.py`, cap `120.0s`).
2. Agréger la durée session (`summary.duration_s` / `summary.active_s`) par union fusionnée des intervalles actifs de tous les agents (`<= wall_clock_s`), tout en conservant `lifespan_s`, `idle_gap_s` et `wall_clock_s`.
3. Mettre à jour `project_session_detail_to_live` pour prioriser `active_s` avant `lifespan_s`/`wall_clock_s` avec repli automatique sur les archives legacy.

## Décisions figées
- Décision 1 : Factoriser les helpers purs `is_active_step_gap`, `append_active_interval`, `merge_active_intervals` et `intervals_duration_s` dans `live_phases.py` (`<= 255 L`) et les importer dans `live_provider.py` (`<= 685 L`).
- Décision 2 : Capturer `acc["active_intervals"]` dans `get_live_session_state` via closure autour de `build_entry_fn` afin de ne pas toucher à la signature de `discover_live_tree` dans `live_progress.py`.
- Décision 3 : Garder `live_progress.py` strictement `<= 798 L` (n'ajuster que `_project_detail_agent` et `project_session_detail_to_live`).
- Décision 4 : Respecter la fenêtre `start_step` (`_read_windowed_transcript` réinitialise/accumule `active_intervals` uniquement sur les steps de la fenêtre).

## Périmètre (`3` fichiers code `<= 5`)
- **Inclus :**
  - `plugin/dashboard/providers/live_phases.py` *(code, `<= 255 L`)*
  - `plugin/dashboard/providers/live_provider.py` *(code, `<= 685 L`)*
  - `plugin/dashboard/providers/live_progress.py` *(code, strictement `<= 798 L`)*
  - `tests/test_live_phases.py` *(test, non-code)*
  - `tests/test_live_and_metrics_actions.py` *(test, non-code)*
  - `tests/test_dashboard_providers.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** fichiers UI `plugin/mcp/ui/*` (réservés à `TASK-MET-06`), `shared/gravity_shared/`.

## Ancres exactes
- `plugin/dashboard/providers/live_phases.py::update_root_phase_acc (~L122-L154)` — *ajouter `is_active_step_gap`, `append_active_interval`, `merge_active_intervals`, `intervals_duration_s` (exportés dans `__all__`), et n'ajouter `min(MAX_PHASE_STEP_DELTA_S, delta)` à `pm[step_phase]["duration_s"]` que si `is_active_step_gap(step_type, obj.get("content"))` est vrai*
- `plugin/dashboard/providers/live_provider.py::_new_transcript_acc (~L128-L137)` — *ajouter `"active_intervals": []` à l'accumulateur incrémental*
- `plugin/dashboard/providers/live_provider.py::_apply_transcript_obj (~L160-L198)` — *si `prev_ts` et `ts` sont valides et `is_active_step_gap(step_type, obj.get("content"))` est vrai, appeler `append_active_interval(acc["active_intervals"], t1 - min(d, MAX_PHASE_STEP_DELTA_S), t1)`*
- `plugin/dashboard/providers/live_provider.py::_build_agent_entry (~L267-L286)` — *calculer `lifespan_s = round(max(0.0, (t1 - t0).total_seconds()), 1)`, `active_s = round(intervals_duration_s(acc.get("active_intervals") or ()), 1)`, `idle_gap_s = round(max(0.0, lifespan_s - active_s), 1)`, définir `"duration_s": active_s` et exposer `"active_s"`, `"lifespan_s"`, `"idle_gap_s"`*
- `plugin/dashboard/providers/live_provider.py::get_live_session_state (~L471-L637)` — *collecter les `acc["active_intervals"]` via wrapper `build_entry_fn`, calculer `session_active_s` par `intervals_duration_s(merge_active_intervals(...))`, `wall_clock_s` (`session_started_at` -> `session_last_ts`), `sum_agent_active_s`, et exposer `"duration_s": session_active_s`, `"active_s": session_active_s`, `"wall_clock_s"`, `"sum_agent_active_s"` dans `summary`*
- `plugin/dashboard/providers/live_progress.py::_project_detail_agent (~L659-L695)` — *prioriser `active_s` avant `duration_s` et `lifespan_s` pour `duration_s`, et exposer `active_s` / `lifespan_s` sur l'agent projeté*
- `plugin/dashboard/providers/live_progress.py::project_session_detail_to_live (~L698-L782)` — *prioriser `d_sum.get("active_s")` puis `record.get("active_s")` (repli `wall_clock_s` / `agents[..]["duration_s"]`) pour `summary.duration_s` / `summary.active_s` tout en conservant `summary.wall_clock_s` (`live_progress.py <= 798 L`)*
- `tests/test_live_phases.py`, `tests/test_live_and_metrics_actions.py`, `tests/test_dashboard_providers.py` — *tester exclusion `USER_INPUT` et `SYSTEM_MESSAGE` sous-agent/système, conservation `/task-*`, union multi-agents parallèle, phases racine alignées et projection archive (`active_s` + repli legacy `wall_clock_s`/`lifespan_s`)*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % Python 3.10+ stdlib, UTF-8 sans BOM / LF, zéro symlink suivi.
- `plugin/dashboard/providers/live_phases.py <= 255 L`, `live_provider.py <= 685 L`, `live_progress.py <= 798 L`, aucun `.py >= 800 L`.
- Zéro modification dans `_shared/` ; `sync_shared.py --check --repos gravity` et `validate.py --strict` passants.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `duration_s` / `active_s` Live des agents et phases racine excluent `USER_INPUT` et `SYSTEM_MESSAGE` hors `/task-*` (`AC-1`).
- [ ] `summary.duration_s` / `summary.active_s` reflète l'union des intervalles actifs (`<= wall_clock_s`) (`AC-2`).
- [ ] Projection archive priorise `active_s` avec repli automatique sur les archives legacy (`AC-3`).
- [ ] Limites de lignes (`live_progress.py <= 798 L`) respectées (`AC-4`).
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur (`python3` sous Linux/macOS, `python` sous Windows) :
  ```bash
  python3 scripts/sync_shared.py --check --repos gravity && python3 plugin/scripts/validate.py --strict && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, nombre de lignes de `live_phases.py`, `live_provider.py` et `live_progress.py`, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
