# Task — `gravity-metrics` : Moteur Durée Active, Historique & Rapports

- **Task ID :** `TASK-MET-04`
- **Spec ID :** `SPEC-MET-07`
- **Spec source :** `specs/archive/2026-12-01-active-agent-duration.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`, `AC-3`, `AC-4`
- **Date / Statut :** `2026-12-01` — `done`
- **Vague :** `1`
- **Nom de vague :** `Moteur Durée Active (Metrics & Live)`
- **Dépôt cible :** `gravity-metrics` (../gravity-metrics)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Aligner le moteur d'extraction et d'historique `gravity-metrics` sur la notion de **durée active pure** :
1. Exclure les attentes humaines (`USER_INPUT`) et le sommeil du coordinateur (`SYSTEM_MESSAGE` hors tâches background `/task-*`) du calcul d'`active_s` dans `transcript_index.py` (cap `120.0s`).
2. Agréger la session par **union fusionnée** des intervalles actifs de tous les agents (`summary.active_s <= wall_clock_s`), calculer `parallelism_factor = round(sum_agent_active_s / active_s, 2)` (`>= 1.0`) et exposer `active_s` par bucket/projet ainsi que dans `history.jsonl` (`to_session_record`), tout en conservant `wall_clock_s` et `lifespan_s`.
3. Afficher la durée active en principal et le temps mural en secondaire dans les rapports Markdown et tableaux texte, avec repli automatique sur `wall_clock_s` pour les archives existantes.

## Décisions figées
- Décision 1 : `is_active_step_gap(step_type, content)` retourne `False` pour `USER_INPUT`, et pour `SYSTEM_MESSAGE` retourne `True` uniquement si `re.search(r"\bsender=[^\s]+/task-\d+\b", text)` ou `'Task id "' in text`, sinon `False`.
- Décision 2 : Chaque pas actif d'écart `d = (t_cur - t_prev) > 0` ajoute l'intervalle `[t_cur - min(d, active_gap_cap_s), t_cur]` fusionné incrémentalement dans `_active_intervals` (préfixe `_` filtré automatiquement par `collector.py`).
- Décision 3 : `wall_clock_s`, `lifespan_s` et `idle_gap_s` restent inchangés et persistés en JSON/`history.jsonl` pour zéro régression et rétrocompatibilité complète.
- Décision 4 : `plugin/scripts/dashboard_provider.py` reste strictement `<= 798 L`.

## Périmètre (`5` fichiers code `<= 5`)
- **Inclus :**
  - `plugin/metrics/transcript_index.py` *(code, `<= 770 L`)*
  - `plugin/metrics/collector.py` *(code)*
  - `plugin/metrics/history.py` *(code)*
  - `plugin/metrics/markdown_report.py` *(code)*
  - `plugin/scripts/dashboard_provider.py` *(code, strictement `<= 798 L`)*
  - `tests/test_metrics.py` *(test, non-code)*
  - `tests/test_dashboard_provider.py` *(test, non-code)*
  - `tests/test_session_continuity_and_phases.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** `plugin/_shared/` (aucun changement `gravity_shared/`), `gravity`.

## Ancres exactes
- `plugin/metrics/transcript_index.py::parse_agent_transcript (~L403-L712)` — *ajouter helpers purs `is_active_step_gap`, `append_active_interval`, `merge_active_intervals`, `intervals_duration_s` ; suivre les pas triés ou chronologiques pour calculer `active_s` (excluant `USER_INPUT` et `SYSTEM_MESSAGE` hors `/task-*`, cap `active_gap_cap_s = 120.0`), recalculer `idle_gap_s = max(0.0, lifespan_s - active_s)` et retourner `"_active_intervals"` (interne)*
- `plugin/metrics/collector.py::_aggregate_bucket (~L86-L133)` — *ajouter `"active_s"` par bucket (union des `_active_intervals`, arrondi `2`) en complément de `"wall_span_s"`*
- `plugin/metrics/collector.py::collect_run_metrics (~L136-L567)` — *calculer `session_active_s = intervals_duration_s(merge_active_intervals(...))`, exposer `"active_s": session_active_s` dans `summary` avec `"wall_clock_s"` et `"sum_agent_active_s"`, et calculer `parallelism_factor = round(sum_active / session_active_s, 2) if session_active_s > 0 else 1.0`*
- `plugin/metrics/history.py::to_session_record (~L34-L225)` — *ajouter `"active_s": s.get("active_s", s["wall_clock_s"])` et `"sum_agent_active_s": s.get("sum_agent_active_s", 0.0)` dans `rec_out` en gardant `"wall_clock_s"`*
- `plugin/metrics/markdown_report.py::render_metrics_markdown (~L59-L179)` — *afficher `rec.get("active_s") if rec.get("active_s") is not None else rec.get("wall_clock_s")` en durée principale*
- `plugin/metrics/markdown_report.py::render_terminal_table (~L182-L213)` — *afficher `active_s` (repli `wall_clock_s`) en principal*
- `plugin/metrics/markdown_report.py::render_inspect_text (~L285-L368)` — *afficher durée active en principal + `(mural ...)` si différent*
- `plugin/metrics/markdown_report.py::render_session_detail_markdown (~L371-L581)` — *afficher durée active en principal + mural en secondaire dans la synthèse et les tableaux catégories/phases*
- `plugin/metrics/markdown_report.py::render_chat_summary_markdown (~L588-L637)` — *afficher durée active + `(mural ...)` si écart dans la ligne Orchestration*
- `plugin/scripts/dashboard_provider.py::_aggregate_by_project (~L157-L191)` — *accumuler `active_s` (repli `wall_clock_s` sur records legacy) et l'exposer par projet tout en gardant `dashboard_provider.py <= 798 L`*
- `tests/test_metrics.py`, `tests/test_dashboard_provider.py`, `tests/test_session_continuity_and_phases.py` — *couvrir `is_active_step_gap`, union multi-agents parallèle, `parallelism_factor`, persistance `active_s` dans `history.jsonl`, agrégats projets fallback legacy et rapports Markdown*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % Python 3.10+ stdlib, UTF-8 sans BOM / LF, zéro fichier dans les workspaces cibles.
- Aucune modification dans `_shared/` ; aucun `.py >= 800 L` (`dashboard_provider.py <= 798 L`).
- Zéro champ privé `_active_intervals` laissé dans le JSON de détail sérialisé.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `active_s` agent exclut `USER_INPUT` et `SYSTEM_MESSAGE` hors `/task-*` (`AC-1`).
- [ ] `summary.active_s` = union des intervalles actifs (`<= wall_clock_s`) et `parallelism_factor = sum_agent_active_s / active_s` (`AC-2`).
- [ ] `history.jsonl`, agrégats projets et rapports Markdown exposent `active_s` en principal avec repli automatique sur `wall_clock_s` pour l'existant (`AC-3`).
- [ ] Tout `.py < 800 L`, zéro diff `_shared/` (`AC-4`).
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur (`python3` sous Linux/macOS, `python` sous Windows) :
  ```bash
  python3 plugin/scripts/validate.py --strict && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, nombre de lignes de `transcript_index.py` et `dashboard_provider.py`, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
