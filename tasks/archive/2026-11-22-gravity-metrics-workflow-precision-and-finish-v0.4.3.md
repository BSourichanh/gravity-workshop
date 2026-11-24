# `gravity-metrics` : précision `run_workflow` & terminaison `finish` (`v0.4.3`)

- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev` *(sur `v0.4.2` `90e9f50` ; aucun merge `main`, tag ni `git push`)*
- **Spec source :** [`specs/archive/2026-11-22-gravity-metrics-workflow-precision-and-finish-v0.4.3.md`](../../specs/archive/2026-11-22-gravity-metrics-workflow-precision-and-finish-v0.4.3.md) *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-22` — `done` *(commit `dev` `28d56cd`, `54/54` tests OK, en attente de réinstallation locale `v0.4.3`)*

---

## Contexte & Objectif
La validation réelle de `v0.4.2` (`90e9f50`) a mis en évidence 2 faux positifs dans `plugin/metrics/collector.py` :
1. **Faux rattachement `run_workflow` par lecture de logs :** `discover_workflow_children()` accepte tout `messages/*.json` contenant `"[agent:"` (même avec `toolCall.name != "run_workflow"`) et tout `GENERIC` / `SYSTEM_MESSAGE` de `transcript.jsonl` sans vérifier l'existence d'un appel `run_workflow`. Une conversation inspectant les logs d'une autre session via `read_file`/`run_command` adopte ainsi ses agents workflow.
2. **Faux statut `INTERRUPTED` sur agents `run_workflow` :** les agents `run_workflow` terminent normalement par `PLANNER_RESPONSE` (`status="DONE"`, `tool_calls` contenant `{"name": "finish"}`) suivi d'un `GENERIC` (`status="DONE"`), mais `parse_agent_transcript()` marque `clean_termination=False` dès que `last_non_sys` n'est pas un `PLANNER_RESPONSE` sans `tool_calls`.

Ce patch minimal `v0.4.3` corrige ces deux points sans changer `SCHEMA_VERSION` (`2.1.0`) ni l'UI.

---

## Décisions figées

### 1. `plugin/metrics/collector.py` — Précision de `discover_workflow_children(parent_cid, brain_dir)`
- **Source 1 (`.system_generated/tasks/task-*.log`) :** inchangée.
- **Source 2 (`.system_generated/messages/*.json`, hors `read.json`) :** exiger **strictement** `tool_name == "run_workflow"` (rejeter `run_command`, `other_tool` ou l'absence de `toolCall.name == "run_workflow"`).
- **Source 3 (repli `transcript.jsonl`) :** parcourir les entrées du transcript dans l'ordre en maintenant `active_wf_turn = False`, `active_wf_has_other_tools = False` et `has_any_wf_call = False` :
  - Sur `USER_INPUT` : réinitialiser `active_wf_turn = False`, `active_wf_has_other_tools = False`.
  - Sur `PLANNER_RESPONSE` : extraire les noms de `tool_calls` (`tc_names = [str(tc.get("name") or "").strip() for tc in (obj.get("tool_calls") or []) if isinstance(tc, dict)]`). Poser `has_wf = "run_workflow" in tc_names`, `active_wf_turn = has_wf`, `active_wf_has_other_tools = has_wf and any(n != "run_workflow" for n in tc_names)`, et `has_any_wf_call = has_any_wf_call or has_wf`.
  - Sur `GENERIC` : n'extraire que si `active_wf_turn` est `True` et `"[agent:" in content` ; si `active_wf_has_other_tools` est `True`, ignorer les sorties shell/lecture évidentes (`"\nCommand output:"`, `"\nCommand exited "`, `"\nShowing lines "`) lorsqu'elles ne contiennent ni `"Workflow "` ni `"\nLogs:\n"`.
  - Sur `SYSTEM_MESSAGE` : n'extraire que si `"[agent:" in content` **et** (`has_any_wf_call` ou présence insensible à la casse de `f'task id "{clean_parent}/task-'` ou `f"sender={clean_parent}/task-"` dans `content`).

### 2. `plugin/metrics/collector.py` — Terminaison propre via `finish` dans `parse_agent_transcript()`
- Suivre `prev_non_sys: Optional[Dict[str, Any]] = None` avant chaque mise à jour de `last_non_sys` lorsque `step_type != "SYSTEM_MESSAGE"`.
- Ajouter le helper `_has_finish_tool_call(step_obj: Optional[Dict[str, Any]]) -> bool` : retourne `True` si `isinstance(step_obj, dict)` et `step_obj.get("type") == "PLANNER_RESPONSE"` et au moins un `tc` de `step_obj.get("tool_calls") or []` vérifie `isinstance(tc, dict) and str(tc.get("name") or "").strip() == "finish"`.
- Calculer `clean_term = True` si :
  - `(last_non_sys_type == "PLANNER_RESPONSE" and not bool(last_non_sys.get("tool_calls")))`, **ou**
  - `(last_non_sys_type == "PLANNER_RESPONSE" and last_non_sys.get("status") == "DONE" and _has_finish_tool_call(last_non_sys))`, **ou**
  - `(last_non_sys_type == "GENERIC" and last_non_sys.get("status") == "DONE" and prev_non_sys is not None and prev_non_sys.get("status") == "DONE" and _has_finish_tool_call(prev_non_sys))`.
- Préserver strictement `clean_term = False` si `GENERIC` est `RUNNING` ou `ERROR`, s'il suit un autre outil (`read_file`, `run_command`), ou si le transcript est absent.

### 3. Tests (`tests/test_workflow_and_pending_v042.py` et/ou `tests/test_workflow_precision_v043.py`)
- **Piège critique — mise à jour des 2 fixtures permissives de `tests/test_workflow_and_pending_v042.py` :**
  1. Sur `bridge_cid`, insérer un `PLANNER_RESPONSE` appelant `tool_calls=[{"name": "run_workflow"}]` avant `step=52` `GENERIC` et `step=53` `SYSTEM_MESSAGE` (pour que les cas positifs du repli transcript restent conformes au contrat `v0.4.3`).
  2. Sur `msg-51.json`, utiliser `toolCall.name == "run_workflow"` pour le cas positif `wf_b2`, et ajouter un fichier `msg-ignored.json` avec `toolCall.name == "run_command"` contenant une ligne `- [agent:builder] ...` pour prouver son rejet.
- **Nouveaux tests obligatoires `v0.4.3` :**
  1. Conversation **sans** appel `run_workflow` qui exécute `read_file` / `run_command` produisant des `GENERIC` contenant `- [agent:planner] Planner: done (<uuid>)` et un `messages/*.json` (`toolCall.name == "run_command"`) → `discover_workflow_children(...) == []` et aucun agent externe rattaché dans `collect_run_metrics()`.
  2. `PLANNER_RESPONSE` parallèle `["run_workflow", "run_command"]` suivi d'un `GENERIC` `Command output:\n- [agent:builder] Ignored Shell ...` (rejeté) et d'un `GENERIC` `Workflow "X" completed.\nLogs:\n- [agent:builder] Accepted Workflow ...` (capturé).
  3. `parse_agent_transcript()` avec `PLANNER_RESPONSE` (`status="DONE"`, `tool_calls=[{"name": "finish"}]`) → `GENERIC` (`status="DONE"`) → `clean_termination == True` ; même séquence avec `GENERIC` `status="RUNNING"` ou `status="ERROR"` ou outil `read_file` → `clean_termination == False` (`test_metrics.py:151` inchangé) ; `collect_run_metrics()` d'un arbre mixte avec enfants `finish` → `interrupted_agents.count == 0`.

### 4. Bump complet de version (`0.4.2` → `0.4.3`)
- Mettre à jour **toutes** les références `0.4.2` → `0.4.3` dans :
  - `plugin/plugin.json` (`"version": "0.4.3"`, 9 champs officiels, UTF-8 sans BOM)
  - `plugin/mcp/server.py` (`SERVER_VERSION = "0.4.3"`)
  - `plugin/mcp/ui/app_js.py` (`appInfo: { name: "gravity-metrics", version: "0.4.3" }`)
  - `tests/test_mcp_server.py` (`expected_version == "0.4.3"`)
  - `README.md`, `plugin/README.md` (si version citée), `CHANGELOG.md` (`## [0.4.3] - 2026-11-22`).
- Vérifier `plugin/rules/AGENTS.md <= 2 048` octets.

---

## Périmètre
- **Inclus :** `plugin/metrics/collector.py`, `plugin/plugin.json`, `plugin/mcp/server.py`, `plugin/mcp/ui/app_js.py`, `README.md`, `plugin/README.md`, `CHANGELOG.md`, `tests/test_mcp_server.py`, `tests/test_workflow_and_pending_v042.py`, `tests/test_workflow_precision_v043.py` (optionnel).
- **Exclu :** aucune modification dans `gravity`, `gravity-architect`, `gravity-bridge`, `gravity-workflow` ou `gravity-studio` ; aucune modification de `SCHEMA_VERSION` (`2.1.0`), `bridge_links.py`, `markdown_report.py` ou `history.jsonl` ; aucun `.html` sur disque ; aucun merge `main`, tag ou `git push`.

## Fichiers probables
- `plugin/metrics/collector.py` — *rigueur `discover_workflow_children()` + `clean_termination` sur `finish`*
- `tests/test_workflow_and_pending_v042.py` (et/ou `tests/test_workflow_precision_v043.py`) — *mise à jour fixtures + tests négatifs & `finish`*
- `plugin/plugin.json`, `plugin/mcp/server.py`, `plugin/mcp/ui/app_js.py`, `tests/test_mcp_server.py`, `README.md`, `plugin/README.md`, `CHANGELOG.md` — *bump `0.4.3`*

## Invariants & Vérifications obligatoires (`../gravity-metrics/AGENTS.md`)
- Branche **`dev`**, *Conventional Commits*, **100 % stdlib Python 3.10+** (UTF-8 sans BOM, LF), stockage centralisé `~/.gemini/gravity/metrics/`, `"python3"` conservé dans `hooks.json`/`mcp_config.json`, aucune commande `/metrics`, `plugin/rules/AGENTS.md <= 2 048` octets.
- Exécuter avec `0` erreur après la dernière édition :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

---

## Transmission & Retour attendu (`gravity` + `gravity-architect`)
- **Transmission possible via `/gravity-bridge` :** après **feu vert humain unique** avant tout `dispatch=true`.
- **Consigne d'exécution :** appliquer via `/gravity-workflow` sur `dev` et committer sur `dev` (aucun merge `main`, tag ni `git push`), puis clôturer via `reply_thread(thread_id=..., from_workspace="gravity-metrics", body=..., file_refs=[...], conversation_id=..., close=True, dispatch=False)` avec : `file_refs` complets, hash commit `dev`, sortie exacte des 3 vérifications et entrée `CHANGELOG.md` `0.4.3`.
