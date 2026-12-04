# Alignement des 4 phases sur `/gravity-workflow` en Production

- **Spec ID :** `SPEC-UX-07`
- **Date :** 2026-12-02
- **Statut :** `done`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`, `AC-4`, `AC-5`, `AC-6`, `AC-7`
- **Projets impactés :** `gravity` | `gravity-metrics`
- **Tasks :** [`2026-12-02-w1-gravity-live-workflow-production-phase.md`](../../tasks/archive/2026-12-02-w1-gravity-live-workflow-production-phase.md) · [`2026-12-02-w1-metrics-workflow-production-phase.md`](../../tasks/archive/2026-12-02-w1-metrics-workflow-production-phase.md)

---

## 1. Problème & Critères de succès
Dans le cockpit Live (`gravity/plugin/dashboard/providers/`) et l'indexation Metrics (`gravity-metrics/plugin/metrics/`), le cycle en 4 phases présente 5 écarts nuisant à la fiabilité des benchmarks :
1. `_CONCEPTION_PROMPT_RE` dans `live_phases.py` classe `/gravity-workflow` en `conception` et fait reculer `last_phase` vers `conception` même après `Planification`.
2. La phase `Conception` se déclenche encore hors `/gravity-architect <sujet>` (sur `/grill-me`, `ask_question`, écriture dans `specs/` ou `/gravity-architect` nu/consultatif), et `/gravity-architect task` (singulier) n'est pas reconnu dans `_PLAN_PROMPT_RE` (`live_phases.py` et `milestone_analyzer.py`).
3. Sans phase `Conception` ouverte par `/gravity-architect <sujet>`, les phases `Planification`, `Production` et `Validation` peuvent tout de même se déclencher (en Live comme en Metrics 4 phases), et `_record_phase_signal` autorise une régression vers une phase antérieure.
4. Côté `gravity-metrics`, un `USER_INPUT` `/gravity-workflow` non consultatif en session 4 phases n'ancre pas `first_prod_step` tant qu'un `edit_file`/`swarm`/`run_workflow` n'a pas été exécuté, et `is_architect` ne filtre pas les commandes consultatives.
5. Dans le cockpit Live, lorsqu'une session a traversé `Conception` uniquement via l'agent racine (sans sous-agent `research`), cliquer sur `Conception` dans le stepper filtre sur `ag.phase === "conception"` et affiche `0` agent malgré le compteur `1 agent` du stepper.

**Critères de succès :**
- **`AC-1` :** Dans `gravity/plugin/dashboard/providers/live_phases.py`, `/gravity-workflow` non consultatif (aligné sur `live_sessions.py::is_gravity_session_prompt` : profils `quick|standard|deep|evo` seuls ou prompts non exclus, hors nu et hors `status|evals|init|help` même précédés de préfixes) est classé `"production"`, sans jamais positionner `acc["has_swarm_activity"] = True` (réservé à `/swarm` et aux outils Swarm).
- **`AC-2` :** Dans `live_phases.py`, **seul `/gravity-architect <sujet>`** (avec argument, hors sous-commandes consultatives `init|add|sync|status|archive|audit|help` et hors sous-commandes de planification `handoff|task|tasks|plan`) déclenche `"conception"`. Retirer `gravity-workflow` et `grill-me` de `_CONCEPTION_PROMPT_RE`, retirer `ask_question -> "conception"` dans `classify_tool_phase`, et retourner `""` (neutre, non `"production"` et non déclencheur `"conception"`) pour `specs/` dans `classify_write_phase`. Étendre `_PLAN_PROMPT_RE` à `(?:handoff|tasks?|plan)`.
- **`AC-3` :** Verrouillage strict **Cas B** + anti-régression :
  - Sur la session racine (`require_conception=True` passé depuis `live_provider.py::_read_windowed_transcript` via `_apply_transcript_obj(..., is_root=True)` — les agents enfants conservant `is_root=False` pour leur propre classification par outils), tant que `ps["conception"]` est `False`, `_record_phase_signal` bloque **toute** phase `planification`, `production` ou `validation` (y compris `/gravity-workflow`, `edit_file`, `update_steps`, `/plan`, `validate.py`, `--ack-editorial`) et `update_root_phase_acc` n'accumule aucun token/durée dans `phase_metrics`.
  - Dans `live_progress.py::build_live_phases` (`<= 798 L < 800 L`), si `isinstance(signals, dict) and signals.get("has_session") and not signals.get("conception") and not is_archived`, retourner immédiatement les 4 phases à `status: "pending"` avec `0` token / `0` agent / `0.0s` (ni `wf_state`, ni `architect_state`, ni `has_session` fallback ne peuvent allumer une phase sans `Conception`).
  - Une fois `Conception` ouverte, progression monotone stricte (`PHASE_INDEX[phase] < PHASE_INDEX[cur]` ignoré) sauf remédiation `validation -> production`, et garde-fou `validation` (`allow_validation or ps.get("production")`) préservé.
- **`AC-4` :** Verrouillage **Cas B** côté `gravity-metrics` (`plugin/metrics/transcript_index.py` et `plugin/metrics/milestone_analyzer.py`) :
  - `transcript_index.py::_get_transcript_index` : `is_architect = is_gravity and clean_prompt.lower().startswith("/gravity-architect")` (exclut `/gravity-architect` nu/consultatif) et `is_workflow = is_gravity and clean_prompt.lower().startswith("/gravity-workflow")`.
  - `milestone_analyzer.py::_analyze_milestones_window` (`< 800 L`) : `_PLAN_PROMPT_RE` couvre `tasks?` (singulier inclus), **`is_4_phases = has_architect`** (sans `/gravity-architect <sujet>` non consultatif, le mode `4_phases` ne se déclenche jamais — garantit la pureté des benchmarks 4 phases et préserve le repli `2_phases` des sessions `/gravity-workflow` autonomes), `tool_prod_steps` inclut `e.get("is_workflow")`, et les ancres `Planification`/`Production` ignorent tout step antérieur au premier `is_architect` (`step_index >= first_arch_step`).
- **`AC-5` :** Couverture unitaire complète sur `gravity` (`tests/test_live_phases.py`, `tests/test_ui_live_and_charts.py`) et `gravity-metrics` (`tests/test_session_continuity_and_phases.py`), respect strict `< 800 L` sur chaque fichier `plugin/**/*.py` modifié, 100 % stdlib Python 3.10+, et zéro régression sur `validate.py --strict`, `agy plugin validate ./plugin --strict` et `unittest`.
- **`AC-6` :** Cohérence du filtre de phase Live : dans `live_phases.py::apply_phase_buckets`, renseigner `ag["phases"]` (liste ordonnée des phases ayant des appels/tokens racine) sur l'agent racine lorsque `root_phase_metrics` est présent, et dans `plugin/mcp/ui/charts_js.py::filterAgentHierarchy` (`~L147-L157`), matcher un agent si `ph === pf || (Array.isArray(ag.phases) && ag.phases.includes(pf))`, en maintenant strictement le bundle HTML `<= 135 000 B`.
- **`AC-7` :** Maintien des reviewers Swarm de vague en `Production` : dans `gravity/plugin/dashboard/providers/live_progress.py::classify_agent_phase`, un worker Swarm de revue de vague (`source == "swarm"` et `"reviewer"` dans les tokens, sans `verifier|validation|validate|audit|auditor`) est classé `"production"` afin que la revue à froid en Phase 3 ne déclenche pas prématurément `Validation` (préservant `verifier-*`, `code_review`, `auditor` en `"validation"` et `live_progress.py < 800 L`).

## 2. Capacités existantes vérifiées
- `gravity/plugin/dashboard/providers/live_sessions.py::is_gravity_session_prompt` implémente déjà le filtrage exact des préfixes et sous-commandes consultatives de `/gravity-architect` et `/gravity-workflow`.
- `gravity-metrics/plugin/metrics/prompt_classifier.py::is_gravity_session_prompt` distingue déjà les commandes `/gravity-workflow` et `/gravity-architect` consultatives vs actives.
- `gravity-metrics/plugin/metrics/milestone_analyzer.py::_analyze_milestones_window` sépare déjà le déclenchement du mode `is_4_phases` de l'ancrage `tool_prod_steps`.

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A. Verrouillage total Cas B sur `Conception` + `/gravity-workflow` en `Production`** | Seul `/gravity-architect <sujet>` lance `Conception`; sans `Conception`, aucune autre phase ne se déclenche (Live & `4_phases` Metrics); benchmarks fiables; filtre UI cohérent | Nécessite `is_root=True` sur le transcript racine et garde `<= 798 L` sur `live_progress.py` | **Retenue** |
| B. Autoriser `Production` directe sans `Conception` préalable | Permet suivi partiel hors Architect | Pollue les benchmarks 4 phases et déclenche des phases `done` fictives | Rejetée |

## 4. Architecture retenue
1. **Live (`gravity/plugin/dashboard/providers/{live_phases,live_provider,live_progress}.py` & `plugin/mcp/ui/charts_js.py`) :**
   - `_PLAN_PROMPT_RE` couvre `/plan`, `/gravity-architect (?:handoff|tasks?|plan)`.
   - `_CONCEPTION_PROMPT_RE` est restreint strictement à `/gravity-architect <sujet>` (avec argument, hors nu et hors consultatifs `init|add|sync|status|archive|audit|help` ; retrait de `gravity-workflow` et `grill-me`).
   - `classify_write_phase` retourne `""` pour `/specs/` et `classify_tool_phase` retourne `""` pour `ask_question`.
   - Matcher `/gravity-workflow` aligné sur `live_sessions.py` → `"production"` ; `has_swarm_activity` réservé à `_SWARM_PROMPT_RE` et outils Swarm.
   - `live_provider.py::_read_windowed_transcript` passe `is_root=True` à `_apply_transcript_obj`, qui transmet `require_conception=is_root` à `update_root_phase_acc` (enfants gardent `is_root=False`).
   - `_record_phase_signal` applique `require_conception` (`phase != "conception"` bloqué si `not ps.get("conception")`), le garde-fou `validation`, et l'anti-régression monotone (sauf remédiation `validation -> production`). Sans `conception` quand `require_conception=True`, `update_root_phase_acc` n'accumule pas `pm`.
   - `live_progress.py::build_live_phases` (`<= 798 L`) retourne immédiatement les 4 phases à `pending` (`0` token/`0` agent/`0.0s`) si `signals.get("has_session") and not signals.get("conception") and not is_archived` ; `live_progress.py::classify_agent_phase` classe en `"production"` les workers Swarm de revue (`source == "swarm"` et `"reviewer"` sans `verifier|validation|validate|audit|auditor`), tout en préservant `live_progress.py < 800 L`.
   - `apply_phase_buckets` renseigne `ag["phases"]` sur l'agent racine pour les phases touchées (`u or t or c`), consommé par `charts_js.py::filterAgentHierarchy` (`bundle HTML <= 135 000 B`).
2. **Metrics (`gravity-metrics/plugin/metrics/{transcript_index,milestone_analyzer}.py`) :**
   - `transcript_index.py` durcit `is_architect = is_gravity and clean_prompt.lower().startswith("/gravity-architect")` et expose `is_workflow = is_gravity and clean_prompt.lower().startswith("/gravity-workflow")` (`< 800 L`).
   - `milestone_analyzer.py` étend `_PLAN_PROMPT_RE` à `tasks?`, verrouille `is_4_phases = has_architect` (Cas B : zéro bascule `4_phases` sans `/gravity-architect <sujet>`), ajoute `e.get("is_workflow")` dans `tool_prod_steps`, et borne `Planification`/`Production` à `step_index >= first_arch_step` (`< 800 L`).

## 5. Impacts & Invariants vérifiés
- **Contrôle 1 (ROI / existant) :** réutilise les grammaires existantes de `live_sessions.py` et `prompt_classifier.py` sans duplication lourde ni dépendance hors stdlib.
- **Contrôle 2 (`IMPACT.md`) :** compatible avec le suivi 4 phases, `update_steps` (`CLI v1.5.16`) et le cockpit MCP `open_gravity_dashboard` (`App v2.36.0`).
- **Contrôle 3 (`repo-standard.md` & `tracking/projects/`) :** 100 % stdlib Python 3.10+, `< 800 L` impératif sur `live_progress.py` (`<= 798 L`), `milestone_analyzer.py` (`< 800 L`), `transcript_index.py` (`< 800 L`), bundle HTML UI `<= 135 000 B`, UTF-8 sans BOM / LF, `CHANGELOG.md` mis à jour en worktree.

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-UX-17` | `1` | `gravity` | [`2026-12-02-w1-gravity-live-workflow-production-phase.md`](../../tasks/archive/2026-12-02-w1-gravity-live-workflow-production-phase.md) | Verrouillage Cas B `Conception`, `/gravity-workflow` en `Production`, `task`, anti-régression & filtre UI `ag.phases` |
| `TASK-UX-18` | `1` | `gravity-metrics` | [`2026-12-02-w1-metrics-workflow-production-phase.md`](../../tasks/archive/2026-12-02-w1-metrics-workflow-production-phase.md) | Verrouillage Cas B `is_4_phases = has_architect`, indexation `is_workflow`, `tasks?` & borne `first_arch_step` (`< 800 L`) |
