# Task — `gravity-workflow` : Scission `profile_engine`/`evo_engine`, `metrics_signals` (`SPI-3`) & `state_writer` (`"0/0"`)

- **Task ID :** `TASK-WF-02`
- **Spec ID :** `SPEC-WF-01`
- **Spec source :** `specs/2026-11-26-spec-wf-01-workflow-monoliths-and-hooks.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `done` *(commit `refonte/socle` : `afb1d83`)*
- **Vague :** `8`
- **Nom de vague :** `M5 Workflow — Profile, Evo & Signal Bus`
- **Dépôt cible :** `gravity-workflow` (../gravity-workflow)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w7-workflow-split-inline-scripts`
- **Profil workflow :** `deep`

---

## Contexte & Objectif
Décomposer `observability/profile_engine.py` (`1 224` L `[main]` / `1 278` L `[dev]` -> `< 650` L) en extrayant `observability/evo_engine.py` (`< 450` L) ; migrer `observability/metrics_signals.py` de la lecture directe de `history.jsonl` vers `_shared.signal_bus` (`SPI-3` `$GRAVITY_HOME/signals/session-metrics/<slug>.json`) ; migrer `observability/state_writer.py` (`"0/8"` -> `"0/0"`, `_shared.file_lock` / `_shared.atomic_io`) ; et brancher `hooks/stop_session_logger.py` sur `_shared.hook_runtime`.

## Décisions figées
- Décision 1 : `--no-verify` / `unsafe` jamais persistés dans `profile.json` (`ValueError`) ; `evo` reste strictement consultatif (`suggested_profile`).
- Décision 2 : `metrics_signals.py` lit prioritairement `signal_v1` via `_shared.signal_bus` (plus de lecture directe interne de `history.jsonl`).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/observability/profile_engine.py` *(code, 1/5)*
  - `plugin/observability/evo_engine.py` *(code, 2/5)*
  - `plugin/observability/metrics_signals.py` *(code, 3/5)*
  - `plugin/observability/state_writer.py` *(code, 4/5)*
  - `plugin/hooks/stop_session_logger.py` *(code, 5/5)*
  - `tests/test_profile_engine.py`, `tests/test_metrics_signals.py`, `tests/test_hooks_runtime.py` *(tests, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** `workflows/*` (`TASK-WF-03`), autres hooks (`TASK-WF-04b`).

## Ancres exactes
- `plugin/observability/profile_engine.py::update_profile_settings (~L109-L682, ~L910-L1224)` — *déléguer moteur `evo` à `evo_engine.py`, réduire `< 650` L*
- `plugin/observability/evo_engine.py::evolve_on_stop (~L1-L440)` — *new file : extrait de `profile_engine.py` (`_read_recent_live_events`, `collect_signals`, `compute_metrics_delta`, `compute_score`, `evolve_on_stop ~L683-L1075` `[main]` / `~L728-L1120` `[dev]`)*
- `plugin/observability/metrics_signals.py::collect_metrics_signals (~L16-L194)` — *consommer `signal_v1` via `_shared.signal_bus` (`SPI-3`) au lieu de lire `history.jsonl`*
- `plugin/observability/state_writer.py::update_live_state (~L66-L335)` — *remplacer `exclusive_file_lock` / `_atomic_write_json` par `_shared.{file_lock,atomic_io}` et `"0/8"` (`~L229`) par `"0/0"`*
- `plugin/hooks/stop_session_logger.py::main (~L16-L79)` — *utiliser `_shared.hook_runtime`*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `< 650` L par module, verrous fail-closed.

## Critères d'acceptation & Vérifications obligatoires
- [x] `profile_engine.py < 650` L, `evo_engine.py < 450` L, `0` `"0/8"` dans `state_writer.py`, `SPI-3` actif dans `metrics_signals.py`.
- [x] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [x] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest tests/test_profile_engine.py tests/test_metrics_signals.py tests/test_hooks_runtime.py
  ```

## Retour attendu pour l'atelier
Fournir tailles finales, résultat tests `profile_engine`/`metrics_signals` et confirmation `CHANGELOG.md`.
