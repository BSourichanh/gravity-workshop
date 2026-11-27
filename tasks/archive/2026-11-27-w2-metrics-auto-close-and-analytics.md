# Task — `gravity-metrics` : Filet `Stop` auto-clôture, moyennes par type & audits comparables

- **Task ID :** `TASK-UX-04`
- **Spec ID :** `SPEC-UX-01`
- **Spec source :** `specs/2026-11-27-dashboard-ux-phases-auto-metrics.md`
- **Acceptance Criteria Covered :** `AC-2`, `AC-4`
- **Date / Statut :** `2026-11-27` — `done`
- **Vague :** `2`
- **Nom de vague :** `Filet auto-clôture, analytics tokens & phases Live`
- **Dépôt cible :** `gravity-metrics` (../gravity-metrics)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-27-w1-metrics-session-continuity`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
En complément de la clôture déclenchée par `gravity-architect`, `gravity-metrics` doit fournir un filet `Stop` non intrusif quand une capture active atteint la fin d'une phase de Validation sans erreur, ainsi que les agrégats de **tokens et tokens moyens par type** (`agent_type`, `phase`, `session_mode`, `model`) et les métriques liées aux audits pour comparer deux audits côte à côte.

## Décisions figées
- Ajouter `plugin/hooks/stop_auto_record.py` activé dans `plugin/hooks.json` (`Stop`, timeout `10`, `"python3 hooks/stop_auto_record.py"`) : n'agit que si `fullyIdle` est vrai, aucune erreur, une capture active existe pour `conversationId` et un marqueur de vérification/validation est présent dans le transcript (appelle `archive_conversation(..., update_sealed=True)` en silence, exit `0` garanti).
- Étendre `pricing.py::classify_agent` pour classer proprement les sous-agents natifs (`general`, `code_review`, `research`, `planner`, `builder`, `reviewer`).
- Enrichir `audits_reader.py` avec `linked_metrics` agrégés (moyenne tokens/session, tokens utiles, cache %, moyenne par type d'agent, `primary_models`) à partir des sessions liées.
- Exposer dans `scripts/dashboard_provider.py::get_metrics_view` : `analytics` (`by_agent_type`, `by_phase`, `by_session_mode`, `by_model` avec `count`, `total_tokens`, `useful_tokens`, `avg_tokens`, `avg_useful_tokens`, `cache_hit_rate_pct`, `share_pct`), préserver `milestones` dans `pending_sessions` et lier `build_audit_links_by_session`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/hooks/stop_auto_record.py` *(code — nouveau fichier)*
  - `plugin/hooks.json` *(code)*
  - `plugin/metrics/pricing.py` *(code)*
  - `plugin/metrics/audits_reader.py` *(code)*
  - `plugin/scripts/dashboard_provider.py` *(code)*
  - `tests/test_stop_auto_record_and_analytics.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `collector.py`, `history.py`, `milestone_analyzer.py` (traités en Vague 1).

## Ancres exactes
- `plugin/hooks/stop_auto_record.py (~L1-L90)` — *nouveau hook `Stop` fail-safe (0 exception, `fullyIdle=true`, phase Validation)*
- `plugin/hooks.json (~L1-L25)` — *déclarer le hook `Stop` pointant vers `python3 hooks/stop_auto_record.py`*
- `plugin/metrics/pricing.py::classify_agent (~L177-L196)` — *couvrir les sous-agents natifs Antigravity sans repli systématique sur `other`*
- `plugin/metrics/audits_reader.py::_build_audit_record (~L341-L384)` — *ajouter `linked_metrics` (moyennes tokens par session, par catégorie et `primary_models`)*
- `plugin/scripts/dashboard_provider.py::_compute_kpis (~L182-L199)` — *ajouter `avg_tokens_per_session` et `avg_useful_tokens_per_session`*
- `plugin/scripts/dashboard_provider.py::_derive_pending_states_ro (~L215-L282)` — *conserver `milestones` et `window_mode` sur les sessions pending*
- `plugin/scripts/dashboard_provider.py::get_metrics_view (~L316-L365)` — *ajouter `analytics` (`by_agent_type`, `by_phase`, `by_session_mode`, `by_model`) et liens d'audits*
- `tests/test_stop_auto_record_and_analytics.py` — *tests hook `Stop`, classification agents, moyennes tokens 4 axes (`agent_type`, `phase`, `session_mode`, `model`) et `linked_metrics` d'audits*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, zéro `git commit`/`push`/`tag` par le builder/worker.
- 100 % bibliothèque standard Python 3.10+, UTF-8 sans BOM, LF.
- `"python3"` conservé dans `plugin/hooks.json`.
- Séparation stricte : `audits_reader.py` continue de rejeter `audits/code/` ; `dashboard_provider.py` reste strictement lecture seule sous `450_000` octets.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `stop_auto_record.py` scelle automatiquement une capture active en Validation (`fullyIdle=true`) sans jamais bloquer la sortie (`exit 0`, stdout `{}`).
- [ ] `get_metrics_view` retourne `analytics.by_agent_type`, `analytics.by_phase`, `analytics.by_session_mode` et `analytics.by_model` avec `avg_tokens` et `avg_useful_tokens`.
- [ ] Chaque audit retourné inclut `linked_metrics` permettant la comparaison A vs B.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && python3 -m unittest discover -s tests -v
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
