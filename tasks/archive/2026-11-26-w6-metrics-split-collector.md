# Task — `gravity-metrics` : Décomposition SRP de `metrics/collector.py` (5 modules < 750 L)

- **Task ID :** `TASK-MET-01a`
- **Spec ID :** `SPEC-MET-01`
- **Spec source :** `specs/2026-11-26-spec-met-01-metrics-collector-locks-and-spi.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `done` *(commit `refonte/socle` : `bbd7c19`)*
- **Vague :** `6`
- **Nom de vague :** `M5 Metrics — Split Collector`
- **Dépôt cible :** `gravity-metrics` (../gravity-metrics)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `aucune` *(M3 `2026-11-26-w5-gravity-shared-signal-bus-and-spi` archivée `done`)*
- **Profil workflow :** `deep`

---

## Contexte & Objectif
Décomposer le monolithe critique `plugin/metrics/collector.py` (`2 975` L `[main]` / `3 588` L `[dev]`, `FAIL > 1 500` L) en 5 modules SRP strictement `< 750` L chacun : `prompt_classifier.py`, `transcript_index.py` (appuyé sur `_shared.transcript_reader`), `agent_tree.py`, `milestone_analyzer.py` et `collector.py` (façade d'agrégation conservant l'API publique), tout en intégrant les corrections de collecte `[dev]` (cache froid, erreurs ventilées, fenêtre `/gravity` sans `_bridge_links`).

## Décisions figées
- Décision 1 : Conserver tous les symboles publics et constantes réexportés par la façade `metrics/collector.py` (`collect_run_metrics`, `resolve_conversation_id_in_brain`, `resolve_gravity_window`, `slugify_label`, `suggest_auto_label`, et impérativement `METRICS_MARKER`, `METRICS_OPEN_MARKER`, `slugify_label` importés par `metrics/markdown_report.py:7`).
- Décision 2 : Supprimer toute dépendance à `.bridge_links` dans `collector.py` et s'appuyer sur `_shared.transcript_reader` dans `transcript_index.py`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/metrics/collector.py` *(code, 1/5)*
  - `plugin/metrics/prompt_classifier.py` *(code, 2/5)*
  - `plugin/metrics/transcript_index.py` *(code, 3/5)*
  - `plugin/metrics/agent_tree.py` *(code, 4/5)*
  - `plugin/metrics/milestone_analyzer.py` *(code, 5/5)*
  - `tests/test_metrics.py`, `tests/test_closure_and_pending_hygiene.py`, `tests/test_wave2_analytics_and_validate.py` *(tests, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** `history.py`, `lifecycle.py`, `store.py`, `technical_signals.py`, `pricing_catalog.json` (`TASK-MET-01b`).

## Ancres exactes
- `plugin/metrics/collector.py::collect_run_metrics (~L2500-L2975)` — *façade d'agrégation `< 650` L (réf. `[dev] ~L2735-L3588`) sans `bridge_links`*
- `plugin/metrics/prompt_classifier.py::suggest_auto_label (~L1-L480)` — *new file : extrait de `collector.py` (`[dev] ~L127-L563`)*
- `plugin/metrics/transcript_index.py::parse_agent_transcript (~L1-L320)` — *new file : extrait de `collector.py` (`[dev] ~L596-L838`) appuyé sur `_shared.transcript_reader`*
- `plugin/metrics/agent_tree.py::build_agent_tree (~L1-L720)` — *new file : extrait de `collector.py` (`[dev] ~L841-L1680`)*
- `plugin/metrics/milestone_analyzer.py::analyze_milestones (~L1-L720)` — *new file : extrait de `collector.py` (`[dev] ~L1686-L2732`)*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `< 750` L par module, zéro import `bridge_links`.

## Critères d'acceptation & Vérifications obligatoires
- [x] Chacun des 5 modules (`collector.py` + 4 sous-modules) fait `< 750` L (`0` WARN `--strict`).
- [x] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [x] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest tests/test_metrics.py tests/test_workflow_precision_v043.py
  ```

## Retour attendu pour l'atelier
Fournir nombre de lignes exact des 5 modules, résultat `unittest` et confirmation `CHANGELOG.md`.
