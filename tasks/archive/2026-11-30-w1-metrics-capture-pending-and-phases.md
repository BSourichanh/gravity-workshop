# Task — `gravity-metrics` : Démarrage capture, `pending` Conception & `session_meta`

- **Task ID :** `TASK-UX-11`
- **Spec ID :** `SPEC-UX-03`
- **Spec source :** `specs/2026-11-30-session-capture-and-live-phases.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`, `AC-6`
- **Date / Statut :** `2026-11-30` — `done`
- **Vague :** `1`
- **Nom de vague :** `Fiabilisation capture & phases live`
- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
En phase de Conception lecture seule, une capture auto-démarrée via `SPI-2` (`source == "architect_auto"`) reste invisible dans `list_pending_sessions` (`cli.py pending` renvoie `[]`), `session_meta.json` n'est pas renseigné au démarrage lorsque `SessionStart` est désactivé, et `transcript_index.py` / `milestone_analyzer.py` ignorent des marqueurs clés de Planification (`exit_plan_mode`, `tasks/`, `waves.py`). Cette tâche rend toute capture active visible dès le premier appel LLM, alimente `session_meta.json` dès `pre_invocation_metrics.py` et fiabilise la détection de la phase `Planification`.

## Décisions figées
- Décision 1 : Dans `list_pending_sessions`, considérer `cap_entry is not None` comme non-bruit dès `llm_calls >= 1` (`is_auto_or_uncaptured` remplacé par `cap_entry is None`).
- Décision 2 : Enregistrer la provenance workspace dans `session_meta.json` (`record_session_meta`) dans `pre_invocation_metrics.py` lors de `action == "start"` et `_maybe_auto_start_policy_capture`, en gardant `SessionStart` désactivé dans `plugin/hooks.json`.
- Décision 3 : Prioriser les ancres fortes de planification (`plan_agents`, `has_plan_signal`, `_PLAN_PROMPT_RE`) sur un `update_steps` précoce en Conception.

## Périmètre (`3` fichiers code `<= 5` hors tests/docs)
- **Inclus :**
  - `plugin/hooks/pre_invocation_metrics.py` *(code)*
  - `plugin/metrics/milestone_analyzer.py` *(code, `< 800 L`)*
  - `plugin/metrics/transcript_index.py` *(code)*
  - `tests/test_capture_start_and_pending.py` *(test, nouveau, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/hooks.json` (`SessionStart` reste `"enabled": false`), `plugin/_shared/*`, `plugin/scripts/dashboard_provider.py`, `plugin/metrics/prompt_classifier.py`.

## Ancres exactes
- `plugin/metrics/milestone_analyzer.py::list_pending_sessions (~L725-L736)` — remplacer `is_auto_or_uncaptured` par `cap_entry is None` afin que toute capture active (`architect_auto`, `workflow_auto`, `manual`) soit visible dans `pending_sessions` dès `llm_calls >= 1` même en Conception RO.
- `plugin/hooks/pre_invocation_metrics.py::_run_metrics_command (~L244-L265)` & `_maybe_auto_start_policy_capture (~L591-L631)` — appeler `record_session_meta(cid, cwd=..., project=project, store_dir=store_dir)` au démarrage de capture (en résolvant `ws_root` sans bloquer en cas d'erreur ; `record_session_meta` filtre déjà les worktrees).
- `plugin/metrics/transcript_index.py::_get_transcript_index (~L299-L355)` — calculer `has_plan_signal` (`exit_plan_mode`, `write_file`/`edit_file` sur `tasks/`, ou `run_command` contenant `waves.py`) et l'exposer dans chaque entry `PLANNER_RESPONSE`.
- `plugin/metrics/milestone_analyzer.py::_analyze_milestones_window (~L256-L273)` — intégrer `has_plan_signal` dans la détection de `first_plan_step`, en donnant priorité aux ancres fortes (`plan_agents`, `has_plan_signal`, `_PLAN_PROMPT_RE`) sur un `update_steps` précoce utilisé en Conception (avec repli sur `update_steps` si aucune ancre forte n'est présente).
- `tests/test_capture_start_and_pending.py` — couvrir `AC-4` (capture `architect_auto` RO avec 1 appel LLM visible dans `list_pending_sessions` en phase `Conception`), `AC-5` (`session_meta.json` rempli au démarrage `architect_auto` et `/gravity-metrics start`, préservant `workspace_kind == "atelier"` lors de `collect_run_metrics`), `AC-6` (`exit_plan_mode` / `tasks/*.md` / `waves.py` déclenchent `Planification` et priment sur un `update_steps` en Conception).
- `CHANGELOG.md` — entrée `[Unreleased]` en worktree.

## Invariants à respecter
- Branche `dev`, 100 % bibliothèque standard Python 3.10+, UTF-8 sans BOM, LF, `"python3"` conservé dans `hooks.json`.
- `milestone_analyzer.py < 800 L`, `SessionStart` laissé à `"enabled": false`, filtrage worktrees conservé dans `record_session_meta`.
- Git & versioning réservés au chef d'orchestre uniquement (zéro `git commit`/`push`/`tag` dans le worktree).

## Critères d'acceptation & Vérifications obligatoires
- [x] `AC-4` : Toute capture active (`architect_auto`, `workflow_auto`, `manual`) visible dans `list_pending_sessions` dès `llm_calls >= 1` en Conception RO.
- [x] `AC-5` : `session_meta.json` alimenté au démarrage (`start` et `_maybe_auto_start_policy_capture`) avec `cwd`/`project` valides (hors worktrees), préservant `workspace_kind == "atelier"`.
- [x] `AC-6` : `has_plan_signal` (`exit_plan_mode`, `tasks/`, `waves.py`) exposé dans `transcript_index.py` et prioritaire dans `milestone_analyzer.py` sur un `update_steps` en Conception.
- [x] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [x] Commandes passées avec 0 erreur (`python3` sous Linux/macOS, `python` sous Windows) :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin
  python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
