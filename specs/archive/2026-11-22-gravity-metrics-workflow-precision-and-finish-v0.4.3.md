# Précision découverte `run_workflow` & terminaison `finish` (`gravity-metrics v0.4.3`)

- **Date :** 2026-11-22
- **Statut :** `done`
- **Projets impactés :** `gravity-metrics` (`v0.4.3`)
- **Compatibilité Antigravity :** App `v2.34.0+` / CLI `agy v1.5.12+` *(local `1.5.14`, cf. [`IMPACT.md`](../../tracking/antigravity/IMPACT.md))*
- **Handoffs :** [`2026-11-22-gravity-metrics-workflow-precision-and-finish-v0.4.3.md`](../../handoffs/archive/2026-11-22-gravity-metrics-workflow-precision-and-finish-v0.4.3.md)

---

## 1. Problème & Critères de succès

### Problème constaté (2 faux positifs mesurés sur `v0.4.2`)
Lors de la validation en conditions réelles de `v0.4.2` (`90e9f50`) sur `0b7a05fc` et `f80dab92`, deux faux positifs résiduels ont été relevés dans `plugin/metrics/collector.py` :
1. **Faux rattachement `run_workflow` par lecture de logs (`0b7a05fc`) :** `discover_workflow_children()` accepte tout fichier `.system_generated/messages/*.json` contenant `"[agent:"` même si `toolCall.name != "run_workflow"`, ainsi que tout `GENERIC` / `SYSTEM_MESSAGE` de `transcript.jsonl` sans vérifier que la conversation a effectivement appelé `run_workflow`. Une conversation inspectant les logs d'une autre session via `run_command`/`read_file` (`0b7a05fc` `steps 47, 51, 81, 83, 85, 180`) adopte donc à tort les 7 agents `run_workflow` de `f80dab92`.
2. **Faux statut `INTERRUPTED` sur agents `run_workflow` (`$4.3871` sur `f80dab92`) :** les agents `run_workflow` (`e4e4888c`, `ff7ca4a6`, `6b1da493`, `330f9f4a`, `f5bbc6a7`) terminent normalement par `PLANNER_RESPONSE` (`status="DONE"`, `tool_calls` contenant `{"name": "finish"}`) suivi d'un `GENERIC` (`status="DONE"`). Or `parse_agent_transcript()` exige `last_non_sys.type == "PLANNER_RESPONSE"` sans `tool_calls`, marquant tous les agents `run_workflow` comme interrompus (`8` sur `f80dab92` alors que seul le crash `becd0e0e` l'était).

### Critères de succès
- Une conversation sans appel `run_workflow` qui lit ou affiche des logs d'une autre session (`run_command`, `read_file`, `messages/*.json` hors `run_workflow`) obtient `discover_workflow_children() == []`.
- Les agents `run_workflow` terminant par `finish` (`PLANNER_RESPONSE DONE ['finish']` → `GENERIC DONE`) obtiennent `clean_termination == True` (`interrupted_agents.count == 0` hors crash réel).

---

## 2. Capacités natives Antigravity vérifiées
- `run_workflow` trace systématiquement `tool_calls` contenant `{"name": "run_workflow"}` dans le `PLANNER_RESPONSE` appelant et `sourceMetadata.tool.toolCall.name == "run_workflow"` dans `messages/*.json`. Les agents exécutés dans `run_workflow` concluent leur trajectoire via l'outil `finish` (`PLANNER_RESPONSE DONE ['finish']` suivi de `GENERIC DONE`).

---

## 3. Options & Arbitrage

| Sujet | Option retenue | Alternatives écartées | Verdict |
|---|---|---|---|
| **Portée du correctif** | **Option A (KISS/YAGNI) :** Patch minimal `v0.4.3` dans `plugin/metrics/collector.py` (+ tests & bump) sans toucher à `SCHEMA_VERSION` (`2.1.0`) ni à l'UI | Ajouter des exclusions heuristiques par préfixe d'outils ou une liste blanche UI | **Retenue** |

---

## 4. Architecture retenue (`plugin/metrics/collector.py`)

### A. Précision de `discover_workflow_children(parent_cid, brain_dir)`
1. **Source 1 (`.system_generated/tasks/task-*.log`) :** inchangée.
2. **Source 2 (`.system_generated/messages/*.json`, hors `read.json`) :** exiger strictement `tool_name == "run_workflow"` (rejeter `run_command`, `other_tool` ou l'absence de `toolCall.name == "run_workflow"`).
3. **Source 3 (repli `transcript.jsonl`) :** parcourir les entrées dans l'ordre en suivant `active_wf_turn`, `active_wf_has_other_tools` et `has_any_wf_call` :
   - `USER_INPUT` : réinitialise `active_wf_turn = False`, `active_wf_has_other_tools = False`.
   - `PLANNER_RESPONSE` : `has_wf = "run_workflow" in tc_names` ; met à jour `active_wf_turn = has_wf`, `active_wf_has_other_tools = has_wf and any(n != "run_workflow" for n in tc_names)` et `has_any_wf_call |= has_wf`.
   - `GENERIC` : n'extraire que si `active_wf_turn` est `True` et `"[agent:" in content` ; si `active_wf_has_other_tools` est `True`, ignorer les sorties shell/lecture évidentes (`"\nCommand output:"`, `"\nCommand exited "`, `"\nShowing lines "`) lorsqu'elles ne contiennent ni `"Workflow "` ni `"\nLogs:\n"`.
   - `SYSTEM_MESSAGE` : n'extraire que si `"[agent:" in content` **et** (`has_any_wf_call` ou présence insensible à la casse de `task id "{clean_parent}/task-` ou `sender={clean_parent}/task-` dans `content`).

### B. Terminaison propre via `finish` dans `parse_agent_transcript()`
- Suivre `prev_non_sys` en plus de `last_non_sys` sur les étapes `step_type != "SYSTEM_MESSAGE"`.
- Ajouter le helper `_has_finish_tool_call(step_obj) -> bool` vérifiant `step_obj.get("type") == "PLANNER_RESPONSE"` et la présence d'un `tool_call` de `name == "finish"`.
- Considérer `clean_term = True` si :
  - `last_non_sys_type == "PLANNER_RESPONSE"` et `not bool(last_non_sys.get("tool_calls"))`, **ou**
  - `last_non_sys_type == "PLANNER_RESPONSE"` et `last_non_sys.get("status") == "DONE"` et `_has_finish_tool_call(last_non_sys)`, **ou**
  - `last_non_sys_type == "GENERIC"` et `last_non_sys.get("status") == "DONE"` et `prev_non_sys is not None` et `prev_non_sys.get("status") == "DONE"` et `_has_finish_tool_call(prev_non_sys)`.
- Préserver `clean_term = False` si `GENERIC` est `RUNNING`/`ERROR`, suit un autre outil (`read_file`, `run_command`), ou si le transcript est absent (`becd0e0e`).

---

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`templates/repo-standard.md`](../../templates/repo-standard.md) et [`tracking/projects/gravity-metrics.md`](../../tracking/projects/gravity-metrics.md) :
  - 100 % stdlib Python 3.10+ (UTF-8 sans BOM, LF), zéro changement de `SCHEMA_VERSION` (`2.1.0`) ni de `history.jsonl`, `"python3"` conservé, `plugin/rules/AGENTS.md <= 2 048` octets, bump complet `0.4.3` (manifeste, MCP, UI, docs, tests).

---

## 6. Découpage en handoffs
1. [`2026-11-22-gravity-metrics-workflow-precision-and-finish-v0.4.3.md`](../../handoffs/archive/2026-11-22-gravity-metrics-workflow-precision-and-finish-v0.4.3.md) — *Précision découverte `run_workflow` et terminaison `finish` (`gravity-metrics v0.4.3`).*
