# Task — `gravity-metrics` : Continuité session `/gravity` & alignement 4 phases

- **Task ID :** `TASK-UX-01`
- **Spec ID :** `SPEC-UX-01`
- **Spec source :** `specs/2026-11-27-dashboard-ux-phases-auto-metrics.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-3`
- **Date / Statut :** `2026-11-27` — `done`
- **Vague :** `1`
- **Nom de vague :** `Fondations continuité session & capture`
- **Dépôt cible :** `gravity-metrics` (../gravity-metrics)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Résoudre la scission de session quand `/gravity` (nu ou consultatif) précède `/gravity-architect` ou `/gravity-workflow`, empêcher les doublons `pending` / `history.jsonl` après archivage, préserver `verif_step` lors d'éditions docs en Validation et aligner les 4 phases (`conception`, `planification`, `production`, `validation`) avec conservation des `tokens` par phase et par catégorie dans `history.jsonl`.

## Décisions figées
- Exclure `/gravity` nu et ses sous-commandes consultatives (`status`, `doctor`, `dashboard`, `modules`, `help`, `overview`) de `is_gravity_session_prompt` afin qu'aucune session fantôme ne démarre à `step=0`.
- Préserver la capture active existante (`overwrite=False`) lors d'enchaînements `/gravity-architect` / `/gravity-workflow` dans une même conversation.
- Vérifier le chevauchement de fenêtre scellée `[window_start_step..root_last_step_index]` dans `_is_window_archived` et `find_archived_session` au lieu du seul écart `±2`.
- Exclure les fichiers docs écosystème (`ECOSYSTEM.md`, `ROADMAP.md`, `CHANGELOG.md`, `docs/`, `audits/`) de `has_direct_edit_tool` pour ne pas écraser `verif_step`.
- Aligner les 4 phases sur `conception`, `planification`, `production`, `validation` et persister `tokens` par phase + `category_tokens` et `models` enrichis (`agents`, `tokens`, `useful_tokens`) dans `history.jsonl`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/metrics/prompt_classifier.py` *(code)*
  - `plugin/metrics/transcript_index.py` *(code)*
  - `plugin/metrics/milestone_analyzer.py` *(code)*
  - `plugin/hooks/pre_invocation_metrics.py` *(code)*
  - `plugin/metrics/history.py` *(code)*
  - `tests/test_session_continuity_and_phases.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `pricing.py`, `audits_reader.py`, `dashboard_provider.py`, nouveaux hooks `Stop` (traités en Vague 2).

## Ancres exactes
- `plugin/metrics/prompt_classifier.py::_GRAVITY_CMD_RE (~L76-L80)` — *exclure `/gravity` consultatif de l'ancre session*
- `plugin/metrics/prompt_classifier.py::is_gravity_session_prompt (~L327-L331)` — *ignorer `/gravity` nu/`status`/`doctor`/`dashboard`/`modules`/`help`/`overview`*
- `plugin/metrics/transcript_index.py::_get_transcript_index (~L270-L315)` — *ne pas marquer les docs écosystème (`ECOSYSTEM.md`, `docs/`, `audits/`, `CHANGELOG.md`) comme `has_direct_edit_tool`*
- `plugin/metrics/milestone_analyzer.py::resolve_gravity_window (~L157-L173)` — *ancrage unifié sans doublon après capture*
- `plugin/metrics/milestone_analyzer.py::_analyze_milestones_window (~L216-L287)` — *détection 4 phases (`conception`, `planification`, `production`, `validation`)*
- `plugin/metrics/milestone_analyzer.py::_compute_session_milestones (~L290-L421)` — *ventilation `planner`/`reviewer`/`builder` et `tokens` par phase*
- `plugin/metrics/milestone_analyzer.py::_is_window_archived (~L437-L458)` — *contrôle plage `[window_start_step..root_last_step_index]`*
- `plugin/hooks/pre_invocation_metrics.py::_maybe_auto_start_policy_capture (~L591-L629)` — *réutilisation idempotente sans réinitialiser la fenêtre*
- `plugin/metrics/history.py::to_session_record (~L56-L118)` — *persister `tokens` par phase, `category_tokens` (`agents`, `tokens`, `useful_tokens`) et étendre `models` (`models_compact`) avec `agents`, `tokens`, `useful_tokens`*
- `plugin/metrics/history.py::find_archived_session (~L222-L264)` — *aligner le contrôle d'intervalle scellé*
- `tests/test_session_continuity_and_phases.py` — *tests scénario `/gravity` -> `/gravity-architect`, 0 doublon pending/history, 4 phases & `verif_step`*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, zéro `git commit`/`push`/`tag` par le builder/worker.
- 100 % bibliothèque standard Python 3.10+, UTF-8 sans BOM, LF.
- Rétrocompatibilité totale avec les anciens enregistrements `history.jsonl` (champs optionnels lus avec `.get()`).
- Aucune lecture directe de `audits/code/` ni écriture dans le workspace cible hors `$GRAVITY_METRICS_HOME`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] Un scénario `/gravity` (step 0) suivi de `/gravity-architect "<instruction>"` (step >= 3) puis archivage ne génère aucun doublon dans `pending_sessions` ni `history.jsonl`.
- [ ] `milestones.phases` contient `conception`, `planification`, `production`, `validation` avec `tokens` conservés dans `history.jsonl`.
- [ ] `verif_step` reste intact après édition de docs racine (`ECOSYSTEM.md`, `docs/`, `audits/`).
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && python3 -m unittest discover -s tests -v
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
