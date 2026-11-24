# `gravity-metrics` : arbre `run_workflow`, fix callback `bridge.db v0.2.0` & hygiène `pending` (`v0.4.2`)

- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev` *(sur `v0.4.1` `68c445f` ; aucun merge `main`, tag ni `git push`)*
- **Spec source :** [`specs/archive/2026-11-22-gravity-metrics-workflow-tree-and-pending-hygiene.md`](../../specs/archive/2026-11-22-gravity-metrics-workflow-tree-and-pending-hygiene.md) *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-22` — `done` *(commit `dev` `90e9f50`, `50/50` tests OK, en attente de réinstallation locale `v0.4.2`)*

---

## Contexte & Objectif
Trois défauts avérés sur données réelles empêchent la mesure complète des sessions et polluent la vue `pending` de `gravity-metrics v0.4.1` :
1. **Angle mort `run_workflow` :** `discover_agent_tree()` ignore les agents enfants (`planner`, `builder`, `reviewer`) exécutés via `run_workflow` (`tasks/task-*.log` et `messages/*.json`), omettant leurs coûts/appels de l'arbre parent tout en les laissant apparaître en orphelins dans `pending`.
2. **Bug P0 callback `gravity-bridge v0.2.0` :** `load_bridge_target_conversation_ids()` lit `jobs.target_conversation_id` sans filtrer les jobs `direction='callback'` / `action='send_message'`, qui ciblent la conversation **appelante racine** (`f80dab92`). La racine se retrouve classée à tort comme enfant Bridge et disparaît de `list_gravity_conversations()` / `list_pending_sessions()`. De plus, `discover_bridge_links()` ne doit jamais utiliser un job `callback` comme repli de `to_workspace` ou `target_conversation_id`.
3. **Faux positifs dans `pending` :** l'heuristique `"gravity" in first_prompt_raw.lower()` et `_has_gravity_workspace_uri()` remonte des conversations ordinaires mentionnant simplement le mot `"gravity"` (en plus des orphelins `run_workflow`).

Ce lot `v0.4.2` corrige ces 3 défauts sans modifier `SCHEMA_VERSION` (`2.1.0`) ni `history.jsonl`.

---

## Décisions figées

### 1. `plugin/metrics/bridge_links.py` (Bug P0 callback `v0.2.0`)
- **`load_bridge_target_conversation_ids()` :** lire `threads.target_conversation_id` normalement ; sur `jobs`, exclure dynamiquement `direction = 'callback'` (si colonne `direction` présente) et `action = 'send_message'` (si colonne `action` présente).
- **`load_bridge_caller_conversation_ids(bridge_db=None) -> Set[str]` :** retourner les `caller_conversation_id` distincts non vides de `threads` (lecture seule `?mode=ro`, tolérant si table/colonne absente).
- **`_query_bridge_db_for_threads()` & `discover_bridge_links()` :** séparer le dernier job `outbound` (non-callback : `direction != 'callback'` et `action != 'send_message'`, **seul** autorisé pour les replis `to_workspace` et `target_conversation_id`) des jobs `callback`, tout en calculant `has_active_job = True` si au moins un job (`outbound` **ou** `callback`) du thread est dans `ACTIVE_BRIDGE_JOB_STATUSES` (`queued`, `claimed`, `dispatched`).
- **Piège critique `bridge.db` callback (`gravity-bridge v0.2.0`) :** ne jamais classer la cible d'un job `direction='callback'` ou `action='send_message'` comme enfant Bridge et ne jamais utiliser un job `callback` comme repli `to_workspace`/`target_conversation_id`, tout en gardant `has_active_job=True` si un job `outbound` OU `callback` est actif.

### 2. `plugin/metrics/collector.py` (`run_workflow` & filtrage strict)
- **Découverte `run_workflow` :**
  - Expressions `_WORKFLOW_AGENT_LINE_RE = re.compile(r"^\s*-\s+\[agent:([^\]]+)\]\s+([^:]+?):\s*([^(]+?)\s*\(([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12})\)")` et `_TASK_STEP_RE = re.compile(r"^task-(\d+)\.log$", re.IGNORECASE)`.
  - **`discover_workflow_children(parent_cid, brain_dir)`** lit en lecture seule :
    1. `.system_generated/tasks/task-*.log` (`spawn_step_index = int(N)` si `task-<N>.log`) ;
    2. `.system_generated/messages/*.json` (hors `read.json`, si `sourceMetadata.tool.toolCall.name == "run_workflow"` ou `"[agent:"` dans `content`, `spawn_step_index = sourceMetadata.tool.stepIndex`) ;
    3. repli `transcript.jsonl` (`GENERIC` / `SYSTEM_MESSAGE` contenant `"[agent:"` pour les exécutions synchrones).
  - Dédupliquer par `conversation_id` en conservant le premier `spawn_step_index` valide, et exclure strictement `parent_cid` (anti-boucle).
- **Arbre unifié `discover_agent_tree()` :** enfiler les enfants `discover_workflow_children(cid, base)` avec `source="workflow"`, `depth=depth+1`, `type_name=w["type_name"]`, `role=w["role"]`, `state=w["state"]`, `spawn_step=w["spawn_step_index"]` et héritage de `bridge_workspace=cur_bridge_ws` (pour imputer les sous-agents de workflows lancés sous un Bridge dans `by_workspace[cur_bridge_ws]` et `by_phase["bridge:<ws>"]`). Note : `pricing.py:TYPE_TO_CATEGORY` classe déjà `planner -> orchestration`, `builder -> build`, `reviewer -> verification`.
- **Enfants connus & critère strict `is_gravity` :**
  - **`load_known_child_conversation_ids(brain_dir, bridge_db_path=None)`** agrège `load_bridge_target_conversation_ids(bridge_db_path)`, les `conversationId` de `*/.system_generated/subagents/*.json` et les enfants de `discover_workflow_children()`.
  - **Piège critique cycle `test_metrics.py:191` :** dans `load_known_child_conversation_ids()`, ignorer impérativement toute référence dont `subagentDescriptor.typeName` (ou `type_name`) vaut `"root"` (insensible à la casse) ou qui pointe vers le répertoire parent lui-même (`scid == cdir.name`).
  - Dans `list_gravity_conversations()` et `list_pending_sessions()` :
    - Supprimer `_has_gravity_workspace_uri()` ainsi que les heuristiques `"gravity" in first_prompt_raw.lower()` / `"gravity" in title.lower()`.
    - Exclure `cdir.name in known_child_ids` et `is_bridge_child_conversation(...)` (quand `not include_all`, et toujours dans `list_pending_sessions()`).
    - Appliquer `is_gravity = (not is_child) and (has_gravity_cmd or cdir.name in known_session_ids or cdir.name in bridge_caller_ids)`.

### 3. `plugin/metrics/markdown_report.py` & `plugin/metrics/__init__.py`
- Dans `render_inspect_text()` et `render_session_detail_markdown()`, afficher `[workflow]` / `[workflow · d.<depth>]` pour `source == "workflow"` (à l'image de `[bridge]`).
- Exporter `load_bridge_caller_conversation_ids`, `discover_workflow_children` et `load_known_child_conversation_ids` dans `plugin/metrics/__init__.py`.

### 4. Bump complet de version (`0.4.2`)
- **Piège critique :** mettre à jour **toutes** les références `0.4.1` → `0.4.2` dans :
  - `plugin/plugin.json` (`"version": "0.4.2"`, strictement 9 champs officiels, UTF-8 sans BOM)
  - `plugin/mcp/server.py` (`SERVER_VERSION = "0.4.2"`)
  - `plugin/mcp/ui/app_js.py` (`appInfo: { name: "gravity-metrics", version: "0.4.2" }`)
  - `tests/test_mcp_server.py` (assertion `expected_version == "0.4.2"`)
  - `README.md`, `plugin/README.md` (si version citée), `CHANGELOG.md` (`## [0.4.2] - 2026-11-22`).
- Vérifier que `plugin/rules/AGENTS.md` reste `<= 2 048` octets.

### 5. Tests unitaires obligatoires (`tests/test_workflow_and_pending_v042.py` ou `tests/test_bridge_v030.py`)
1. **Arbre mixte `root → bridge → run_workflow` :** `tasks/task-49.log`, `messages/*.json` (`run_workflow`) et repli transcript synchrone avec `planner`, `builder`, `reviewer` ×2 (`total_agents`, `max_tree_depth=2`, `source="workflow"`, héritage `by_workspace["gravity-metrics"]`, `by_category`, déduplication/anti-cycle, tags `[workflow]` dans `render_inspect_text` et `render_session_detail_markdown`).
2. **Compatibilité `bridge.db v0.2.0` callback :** job `direction="callback"`, `action="send_message"`, `target_conversation_id=root_id` → `root_id` absent de `load_bridge_target_conversation_ids()`, visible dans `list_gravity_conversations()` et `list_pending_sessions()`, `discover_bridge_links()` conserve `to_workspace` et `target_conversation_id` de l'enfant `outbound`, et `has_active_job=True` quand le job callback est `queued`/`dispatched`.
3. **Filtrage strict `pending` & anti-régression cycle :** conversation mentionnant `"install moi gravity-metrics"` ou ayant un subagent avec workspace `gravity-*` sans `/gravity*` **exclue** ; enfants `run_workflow` ayant un `USER_INPUT` **exclus** de `pending` ; conversations présentes comme `caller_conversation_id` dans `bridge.db`, dans `runs.jsonl` ou avec `/gravity*` **incluses** ; non-régression de `test_metrics.py` (`grav-slash` avec cycle `sub-1 -> grav-slash` de type `root`).

---

## Périmètre
- **Inclus :** `plugin/metrics/bridge_links.py`, `plugin/metrics/collector.py`, `plugin/metrics/markdown_report.py`, `plugin/metrics/__init__.py`, `plugin/mcp/server.py`, `plugin/mcp/ui/app_js.py`, `plugin/plugin.json`, `README.md`, `plugin/README.md`, `CHANGELOG.md`, `tests/test_mcp_server.py`, `tests/test_workflow_and_pending_v042.py` (ou `tests/test_bridge_v030.py`).
- **Exclu :** aucune modification dans `gravity`, `gravity-architect`, `gravity-bridge`, `gravity-workflow` ou `gravity-studio` ; aucune modification de `SCHEMA_VERSION` (`2.1.0`) ni de `history.jsonl` ; aucune fusion multi-racines ; aucun `.html` sur disque ; aucun merge `main`, tag ou `git push`.

## Fichiers probables
- `plugin/metrics/bridge_links.py` — *exclusion `direction='callback'` / `action='send_message'`, `load_bridge_caller_conversation_ids`, séparation jobs `outbound`/`callback`*
- `plugin/metrics/collector.py` — *`discover_workflow_children`, `load_known_child_conversation_ids`, intégration `discover_agent_tree`, filtrage strict `list_gravity_conversations`/`list_pending_sessions`*
- `plugin/metrics/markdown_report.py` — *tags `[workflow]` / `[workflow · d.<depth>]`*
- `plugin/metrics/__init__.py` — *exports publics*
- `plugin/mcp/server.py`, `plugin/mcp/ui/app_js.py`, `plugin/plugin.json`, `README.md`, `plugin/README.md`, `CHANGELOG.md` — *bump `0.4.2`*
- `tests/test_mcp_server.py`, `tests/test_workflow_and_pending_v042.py` — *bump assertion + tests unitaires*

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
- **Consigne d'exécution :** appliquer via `/gravity-workflow` sur `dev` et committer sur `dev` (aucun merge `main`, tag ni `git push`), puis clôturer via `reply_thread(thread_id=..., from_workspace="gravity-metrics", body=..., file_refs=[...], conversation_id=..., close=True, dispatch=False)` avec : `file_refs` complets, hash commit `dev`, sortie exacte des 3 vérifications et entrée `CHANGELOG.md` `0.4.2`.
