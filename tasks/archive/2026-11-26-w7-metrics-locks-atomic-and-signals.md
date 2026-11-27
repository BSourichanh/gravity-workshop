# Task — `gravity-metrics` : Verrous Windows fail-closed, I/O atomique `history`, `store` (`SPI-3`) & `technical_signals`

- **Task ID :** `TASK-MET-01b`
- **Spec ID :** `SPEC-MET-01`
- **Spec source :** `specs/2026-11-26-spec-met-01-metrics-collector-locks-and-spi.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `done` *(commit `refonte/socle` : `890fcdb`)*
- **Vague :** `7`
- **Nom de vague :** `M5 Metrics — Locks, Atomic I/O & Signals`
- **Dépôt cible :** `gravity-metrics` (../gravity-metrics)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w6-metrics-split-collector`
- **Profil workflow :** `deep`

---

## Contexte & Objectif
Corriger les deux bugs critiques de persistance dans `gravity-metrics` : remplacer l'écriture non atomique `history.py:302` (`write_text` sans `fsync`+`os.replace` ni `newline="\n"`) et remplacer `history_lock`/`state_file_lock` (passage silencieux sans verrou sous Windows après 100 échecs `msvcrt.locking`) par `_shared.atomic_io` + `_shared.file_lock` (fail-closed `TimeoutError`) ; mettre à jour `store.py` (suppression `PendingBridgeJobsError`, portage `update_sealed`/`self_archiving` de `dev`, et émission `signal_v1` via `_shared.signal_bus` `SPI-3`) ; porter `technical_signals.py` et `pricing_catalog.json` (`dev`).

## Décisions figées
- Décision 1 : Aucun passage silencieux sans verrou (`TimeoutError` explicite sur épuisement de `exclusive_file_lock`).
- Décision 2 : Chaque enregistrement dans `store.py::record_session_metrics` émet atomiquement le signal `session-metrics` (`SPI-3`) via `_shared.signal_bus`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/metrics/history.py` *(code, 1/5)*
  - `plugin/metrics/lifecycle.py` *(code, 2/5)*
  - `plugin/metrics/store.py` *(code, 3/5)*
  - `plugin/metrics/technical_signals.py` *(code, 4/5)*
  - `plugin/config/pricing_catalog.json` *(code/config JSON, 5/5)*
  - `tests/test_lifecycle_and_ux_v050.py`, `tests/test_neon_errors_cold_cache.py`, `tests/test_technical_and_workspace.py` *(tests, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** `pre_invocation_metrics.py`, `dashboard_provider.py`, `audits_reader.py` (`TASK-MET-02`), `workspace_resolver.py` (`TASK-MET-03a`).

## Ancres exactes
- `plugin/metrics/history.py::save_history (~L17-L58, ~L250-L312)` — *remplacer `history_lock` par `_shared.file_lock` (fail-closed `TimeoutError`) et `save_history` (`~L302`) par `_shared.atomic_io` (`newline="\n"`)*
- `plugin/metrics/lifecycle.py::state_file_lock (~L23-L275)` — *remplacer `state_file_lock` par `_shared.file_lock` et écritures par `_shared.atomic_io`*
- `plugin/metrics/store.py::record_session_metrics (~L34-L394)` — *retirer `PendingBridgeJobsError` (`~L34`), porter `update_sealed`/`self_archiving` (`[dev] ~L175-L368`) et émettre `signal_v1` (`SPI-3`)*
- `plugin/metrics/technical_signals.py::extract_technical_signals (~L1-L192)` — *new file sur `refonte/socle` : portage `[dev] ~L17-L192`*
- `plugin/config/pricing_catalog.json::profiles (~L14-L135)` — *ajouter alias `gemini-pro-orchestrator-neon*` et `gemini-flash-worker-agy*` sous `2026_nov_standard` / `2027_standard` (`[dev]`)*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `< 550` L par module, verrous fail-closed Linux/Windows.

## Critères d'acceptation & Vérifications obligatoires
- [x] `save_history` atomique LF ; `history_lock`/`state_file_lock` fail-closed `TimeoutError` ; `signal_v1` émis dans `$GRAVITY_HOME/signals/session-metrics/`.
- [x] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [x] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest tests/test_lifecycle_and_ux_v050.py tests/test_neon_errors_cold_cache.py
  ```

## Retour attendu pour l'atelier
Fournir tests fail-closed verrou Windows simulé, preuve émission `signal_v1` (`SPI-3`) et confirmation `CHANGELOG.md`.
