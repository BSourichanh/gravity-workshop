# Task — `gravity-metrics` : Moteur Efficacité Token & Autocompact (`SPI-4`)

- **Task ID :** `TASK-UX-11-W2B`
- **Spec ID :** `SPEC-UX-11`
- **Spec source :** `specs/2026-12-03-token-efficiency-autocompact-and-dashboard-fixes.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`
- **Date / Statut :** `2026-12-03` — `done`
- **Vague :** `2`
- **Nom de vague :** `Intégration Backend & Correctifs P0`
- **Dépôt cible :** `gravity-metrics` (../gravity-metrics)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-03-w1-gravity-token-efficiency-ssot`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Projeter `token_efficiency.py` depuis le SSOT (`gravity`) vers `gravity-metrics/plugin/_shared/` et brancher le calcul d'`auto_compact_count`, `manual_compact_count` et `efficiency` dans la chaîne de collecte et d'archivage (`technical_signals.py`, `transcript_index.py`, `collector.py`, `history.py`) en conservant tous les champs existants (dont USD) pour rétrocompatibilité.

## Décisions figées
- Décision 1 : Projeter `_shared/token_efficiency.py` via `python3 ../gravity/scripts/sync_shared.py --apply --repos gravity-metrics` (adapter le chemin relatif en worktree si nécessaire) et vérifier le hash SHA-256.
- Décision 2 : Garder `transcript_index.py < 800 L` (actuellement `779 L`) en déléguant toute la logique d'efficacité et de compaction à `_shared.token_efficiency`.
- Décision 3 : Persister `auto_compact_count`, `manual_compact_count`, `compaction_count` et `efficiency` dans `to_session_record` (`history.py`) sans casser la lecture des anciens records `history.jsonl` dépourvus de ces clés.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/_shared/token_efficiency.py` *(code, projeté depuis `../gravity/shared/gravity_shared/token_efficiency.py`)*
  - `plugin/metrics/technical_signals.py` *(code)*
  - `plugin/metrics/transcript_index.py` *(code)*
  - `plugin/metrics/history.py` *(code)*
  - `plugin/metrics/collector.py` *(code)*
  - `plugin/.shared_manifest.json` *(métadonnée SHA-256 non-code)*
  - `tests/test_token_efficiency_metrics.py` *(test, nouveau, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/scripts/dashboard_provider.py` et `plugin/scripts/cli.py` (traités en Vague 3 `TASK-UX-11-W3A`).

## Ancres exactes
- `plugin/_shared/token_efficiency.py::new_efficiency_acc/update_efficiency_acc/finalize_efficiency (~L1-L260)` — *synchronisé depuis `gravity/shared/gravity_shared/token_efficiency.py`*
- `plugin/metrics/technical_signals.py::TechnicalSignalAccumulator (~L64-L130)` — *déléguer la distinction `auto_compact_count` / `manual_compact_count` et les compteurs d'efficacité au noyau partagé*
- `plugin/metrics/technical_signals.py::aggregate_technical_signals (~L140-L192)` — *agréger `auto_compact_count`, `manual_compact_count`, `compaction_count` sur la session*
- `plugin/metrics/transcript_index.py::_get_transcript_index (~L276-L438)` — *alimenter `eff_acc` incrémental sans dépasser `800 L`*
- `plugin/metrics/transcript_index.py::parse_agent_transcript (~L457-L560)` — *exposer `auto_compact_count`, `manual_compact_count` et `efficiency` par agent*
- `plugin/metrics/collector.py::collect_run_metrics (~L145-L600)` — *agréger `efficiency` session (`root_useful_tokens` vs `total_useful_tokens`) et `auto_compact_count` / `manual_compact_count` dans `summary` et `technical_signals`*
- `plugin/metrics/history.py::to_session_record (~L34-L229)` — *sérialiser `auto_compact_count`, `manual_compact_count` et `efficiency` de façon rétrocompatible*
- `tests/test_token_efficiency_metrics.py` — *tester collecte + sérialisation `history.py` avec `auto_compact` vs `manual_compact` et rétrocompatibilité anciens records*
- `CHANGELOG.md (~L1-L40)` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev` (`../gravity-metrics`), 100 % stdlib Python 3.10+, tout `.py < 800 L`, UTF-8 sans BOM, LF.
- `_shared/` strictement aligné SHA-256 avec `../gravity/shared/gravity_shared/`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `collect_run_metrics` et `to_session_record` exposent `auto_compact_count`, `manual_compact_count`, `compaction_count` et `efficiency` (`AC-1`, `AC-2`).
- [ ] `transcript_index.py` reste strictement `< 800 L` et tous les tests existants + nouveaux passent.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, nombre de lignes de `transcript_index.py`, résumé des tests ajoutés/passés et résultat exact des vérifications.
