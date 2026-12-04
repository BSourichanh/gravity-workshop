# Task — `gravity` : Verrouillage Cas B `Conception`, `/gravity-workflow` en Production & filtre `ag.phases`

- **Task ID :** `TASK-UX-17`
- **Spec ID :** `SPEC-UX-07`
- **Spec source :** `specs/archive/2026-12-02-gravity-workflow-production-phase.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`, `AC-3`, `AC-5`, `AC-6`, `AC-7`
- **Date / Statut :** `2026-12-02` — `done`
- **Vague :** `1`
- **Nom de vague :** `W1 — Alignement 4 phases /gravity-workflow`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Dans `plugin/dashboard/providers/`, `/gravity-workflow` est encore classé en `conception` via `_CONCEPTION_PROMPT_RE`, `conception` se déclenche hors `/gravity-architect <sujet>`, les phases `Planification`/`Production`/`Validation` peuvent démarrer même sans `Conception` préalable (ce qui fausse les benchmarks), `_record_phase_signal` n'empêche pas la régression vers une phase antérieure, et `charts_js.py::filterAgentHierarchy` n'affiche pas la Session racine lorsqu'on filtre sur `Conception` sans sous-agent `research`.

## Décisions figées
- Décision 1 (`AC-1`) : Aligner la détection `/gravity-workflow` sur `live_sessions.py::is_gravity_session_prompt` (préfixes `evo|quick|standard|deep|--no-verify|unsafe|slow|fast`, exclus `status|evals|init|help`, commande nue exclue) pour retourner `"production"`, sans positionner `acc["has_swarm_activity"] = True` (réservé à `_SWARM_PROMPT_RE` et aux outils Swarm).
- Décision 2 (`AC-2`) : Étendre `_PLAN_PROMPT_RE` à `(?:handoff|tasks?|plan)`, restreindre `_CONCEPTION_PROMPT_RE` strictement à `/gravity-architect <sujet>` (retirer `gravity-workflow` et `grill-me`, exclure nu et `init|add|sync|status|archive|audit|help`), et rendre `specs/` (`classify_write_phase`) et `ask_question` (`classify_tool_phase`) neutres (`""`).
- Décision 3 (`AC-3`, Cas B) : Passer `is_root=True` depuis `live_provider.py::_read_windowed_transcript` vers `_apply_transcript_obj` puis `require_conception=is_root` à `update_root_phase_acc` (enfants gardent `is_root=False`). Tant que `ps["conception"]` est `False`, `_record_phase_signal` bloque toute autre phase et `update_root_phase_acc` n'accumule aucun token/durée dans `pm`. Dans `live_progress.py::build_live_phases` (`<= 798 L`), si `signals.get("has_session") and not signals.get("conception") and not is_archived`, retourner les 4 phases à `pending` (`0` token / `0` agent / `0.0s`). Une fois `conception` ouverte, bloquer toute régression sauf `validation -> production`.
- Décision 4 (`AC-6`) : Dans `live_phases.py::apply_phase_buckets`, renseigner `ag["phases"]` sur l'agent racine pour les phases touchées (`u or t or c`), et étendre `charts_js.py::filterAgentHierarchy` pour matcher `ag.phases.includes(pf)` (`bundle HTML <= 135 000 B`).
- Décision 5 (`AC-7`) : Dans `live_progress.py::classify_agent_phase`, classer `"production"` un worker Swarm (`source == "swarm"`) contenant `"reviewer"` sans `verifier|validation|validate|audit|auditor` afin d'éviter un saut prématuré vers `Validation` pendant la revue à froid en Phase 3 (`verifier-*`, `code_review`, `auditor` restent `"validation"`, `live_progress.py < 800 L`).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/dashboard/providers/live_phases.py` *(code)*
  - `plugin/dashboard/providers/live_provider.py` *(code)*
  - `plugin/dashboard/providers/live_progress.py` *(code — impérativement `< 800 L`, actuellement `796 L`, ajout borné à `+2` lignes)*
  - `plugin/mcp/ui/charts_js.py` *(code)*
  - `tests/test_live_phases.py` *(test, non-code)*
  - `tests/test_ui_live_and_charts.py` *(test, non-code)*
  - `tests/test_live_and_metrics_actions.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/dashboard/providers/live_sessions.py`, `plugin/_shared/`.

## Ancres exactes
- `plugin/dashboard/providers/live_phases.py::_PLAN_PROMPT_RE (~L31-L36)` — *étendre `_PLAN_PROMPT_RE` à `(?:handoff|tasks?|plan)`, restreindre `_CONCEPTION_PROMPT_RE` strictement à `/gravity-architect` avec argument (retirer `gravity-workflow` et `grill-me`, exclure nu et `init|add|sync|status|archive|audit|help`), et ajouter le matcher `/gravity-workflow` aligné sur `live_sessions.py` (`_GRAVITY_WF_ONLY_RE`, préfixes `evo|quick|standard|deep|--no-verify|unsafe|slow|fast`, exclus `status|evals|init|help`)*
- `plugin/dashboard/providers/live_phases.py::classify_write_phase (~L62-L75)` — *retourner `""` pour `/specs/` afin de ne pas lancer `conception` sans `/gravity-architect <sujet>`*
- `plugin/dashboard/providers/live_phases.py::classify_tool_phase (~L77-L95)` — *retirer `if lname == "ask_question": return "conception"` (retourne `""`)*
- `plugin/dashboard/providers/live_phases.py::classify_user_input_phase (~L97-L111)` — *`"planification"` sur `_PLAN_PROMPT_RE`, `"production"` sur `/swarm` ou `/gravity-workflow` non consultatif, `"conception"` strictement sur `/gravity-architect <sujet>` non consultatif, `""` sur `/grill-me`, nu ou consultatif*
- `plugin/dashboard/providers/live_phases.py::_record_phase_signal (~L117-L120)` — *ajouter `require_conception: bool = False` : bloquer toute phase `!= "conception"` tant que `not ps.get("conception")`, conserver le garde-fou `validation`, et bloquer toute régression `PHASE_INDEX[phase] < PHASE_INDEX[cur]` sauf remédiation `cur == "validation" and phase == "production"`*
- `plugin/dashboard/providers/live_phases.py::update_root_phase_acc (~L164-L196)` — *ajouter `require_conception: bool = False` (propagé à `_record_phase_signal`), limiter `acc["has_swarm_activity"] = True` à `_SWARM_PROMPT_RE` (après extraction `<USER_REQUEST>` si présent) ou outils Swarm, et si `require_conception and not ps.get("conception")`, ne pas accumuler de tokens/appels/durée dans `pm`*
- `plugin/dashboard/providers/live_phases.py::apply_phase_buckets (~L206-L234)` — *renseigner `ag["phases"]` sur l'agent racine avec la liste ordonnée des phases touchées (`u or t or c`)*
- `plugin/dashboard/providers/live_provider.py::_apply_transcript_obj (~L165-L176)` — *ajouter `is_root: bool = False` et transmettre `require_conception=is_root` à `update_root_phase_acc`*
- `plugin/dashboard/providers/live_provider.py::_read_windowed_transcript (~L210-L238)` — *passer `is_root=True` lors des appels à `_apply_transcript_obj` (les agents enfants dans `read_transcript_fn` ~L666 gardent `is_root=False`)*
- `plugin/dashboard/providers/live_progress.py::build_live_phases (~L578-L590)` — *ajouter un retour anticipé de 2 lignes (`< 800 L`) : si `isinstance(signals, dict) and signals.get("has_session") and not signals.get("conception") and not is_archived`, retourner les 4 phases à `status: "pending"` (`0` token, `0` agent, `0.0s`, `current_phase: "conception"`)*
- `plugin/dashboard/providers/live_progress.py::classify_agent_phase (~L495-L515)` — *compacter `raw_fields` sur 1 ligne et retourner `"production"` pour `source == "swarm"` avec `"reviewer"` hors `verifier|validation|validate|audit|auditor`, en conservant `live_progress.py < 800 L` (`<= 796 L`)*
- `plugin/mcp/ui/charts_js.py::filterAgentHierarchy (~L147-L157)` — *étendre `pOk` à `!pf||ph===pf||(Array.isArray(ag.phases)&&ag.phases.includes(pf))` (`bundle HTML <= 135 000 B`)*
- `tests/test_live_phases.py::test_get_live_session_state_phases_signature_and_budget (~L310-L331)` — *ajouter un step initial `/gravity-architect "heavy"` sur `big_cid` afin de refléter le verrouillage Cas B sur le test budget payload*
- `tests/test_live_phases.py::test_diagnostic_validation_guard_and_four_phase_ventilation (~L430-L488)` — *mettre à jour L432 (`/gravity-workflow "lancer cycle"` -> `"production"`), L433 (`/grill-me` -> `""`), L437 (`ask_question` -> `""`), L461 (`/gravity-architect "editorial"`), vérifier `classify_write_phase("/tmp/ws/specs/spec.md") == ""`, ajouter un test dédié **Cas B** (session Live sans `/gravity-architect <sujet>` avec `/gravity-workflow`, `edit_file`, `update_steps`, `validate.py`, `wf_state` -> 4 phases `pending` à `0` token), et vérifier `ag["phases"]`, `has_swarm_activity`, `/gravity-architect task`, anti-régression et remédiation `validation -> production`*
- `tests/test_ui_live_and_charts.py` — *vérifier `filterAgentHierarchy` sur un agent racine avec `phase="planification"` et `phases=["conception", "planification"]` filtré par `"conception"`, et confirmer `html_bytes <= 135 000`*
- `tests/test_live_and_metrics_actions.py::test_multi_category_selection_archive_only_wf_isolation_and_zero_metrics_calls (~L538-L548)` — *préfixer les mocks de transcript avec un step `/gravity-architect spec {cid}` avant `/gravity-workflow {cid}` afin de préserver la vérification L680 `st_arch["agents"][0]["phase"] == "production"` sous Cas B*
- `CHANGELOG.md` — *entrée `Fixed` sous `## [Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM / LF, `plugin/**/*.py < 800 L` (`live_progress.py <= 798 L`, `live_phases.py < 800 L`, `live_provider.py < 800 L`), bundle HTML UI `<= 135 000 B`, 0 modification hors périmètre (`live_sessions.py`, `_shared/`), `git` réservé au chef d'orchestre.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `AC-1` : `/gravity-workflow` non consultatif classé `"production"` sans positionner `has_swarm_activity=True` ; nu/consultatif exclu.
- [ ] `AC-2` : Seul `/gravity-architect <sujet>` (non nu, non consultatif, non planification) ouvre `"conception"` ; `/grill-me`, `ask_question` et `specs/` neutres (`""`) ; `/gravity-architect task` classé `"planification"`.
- [ ] `AC-3` : Verrouillage Cas B strict (sans `conception` préalable, aucune phase `planification`/`production`/`validation` ne se déclenche en Live) + progression monotone sauf `validation -> production`.
- [ ] `AC-6` : `ag["phases"]` exposé sur l'agent racine et reconnu dans `filterAgentHierarchy` (`bundle HTML <= 135 000 B`).
- [ ] `AC-7` : Worker Swarm `reviewer-*` (`source == "swarm"`, hors `verifier|validation|validate|audit|auditor`) classé `"production"` dans `classify_agent_phase` (`verifier-*` et `code_review` préservés en `"validation"`).
- [ ] `AC-5` : `live_progress.py < 800 L`, `live_phases.py < 800 L`, `live_provider.py < 800 L` et tous les tests unitaires verts.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur (`python3` sous Linux/macOS, `python` sous Windows) :
  ```bash
  python3 scripts/sync_shared.py --check
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, nombre de lignes de `live_progress.py`/`live_phases.py`/`live_provider.py`, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
