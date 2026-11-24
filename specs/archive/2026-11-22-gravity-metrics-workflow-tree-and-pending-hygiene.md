# Arbre `run_workflow`, compatibilité callback Bridge `v0.2.0` & hygiène `pending` (`gravity-metrics v0.4.2`)

- **Date :** 2026-11-22
- **Statut :** `done`
- **Projets impactés :** `gravity-metrics` (`v0.4.2`)
- **Compatibilité Antigravity :** App `v2.34.0+` / CLI `agy v1.5.12+` *(local `1.5.14`, cf. [`IMPACT.md`](../../tracking/antigravity/IMPACT.md))*
- **Handoffs :** [`2026-11-22-gravity-metrics-workflow-tree-and-pending-v0.4.2.md`](../../handoffs/archive/2026-11-22-gravity-metrics-workflow-tree-and-pending-v0.4.2.md)

---

## 1. Problème & Critères de succès

### Problème constaté (3 défauts avérés sur données réelles)
Lors de l'audit des conversations `f80dab92`, `f0576204`, `b678ec3f`, `4bee343b` et de `bridge.db`, trois défauts ont été mesurés dans `gravity-metrics v0.4.1` :
1. **Angle mort `run_workflow` :** `discover_agent_tree()` ne parcourt que `.system_generated/subagents/*.json` et les liens Gravity Bridge. Les 7 agents (`planner`, `builder`, `reviewer`) lancés via `run_workflow` (`review_pipeline.py`) sous les Bridges `b678ec3f` (`×4`) et `4bee343b` (`×3`) sont absents de l'arbre (`112` appels LLM, `342` outils, `$4.3871` omis) et remontent en faux orphelins dans `pending`.
2. **Bug P0 compatibilité callback `gravity-bridge v0.2.0` :** `load_bridge_target_conversation_ids()` exécute `SELECT DISTINCT target_conversation_id FROM jobs` sans exclure `direction = 'callback'` ni `action = 'send_message'`. Comme les jobs callback *one-shot* `v0.2.0` portent le `target_conversation_id` de la **conversation appelante racine** (`f80dab92`), toute session ayant reçu un callback est classée à tort comme enfant Bridge et disparaît de `list_gravity_conversations()` / `list_pending_sessions()`. De plus, dans `_query_bridge_db_for_threads()` et `discover_bridge_links()`, les replis `to_workspace` et `target_conversation_id` depuis `jobs` ne doivent jamais provenir d'un job `callback`.
3. **Faux positifs massifs dans `pending` (`34` → `7` sessions réelles) :** `list_gravity_conversations()` et `list_pending_sessions()` retiennent toute conversation contenant le simple mot `"gravity"` ou un `workspaceUris` `gravity*` (`_has_gravity_workspace_uri`), incluant 25 discussions ordinaires + les 7 orphelins `run_workflow`.

### Critères de succès
- `discover_agent_tree()` rattache récursivement les enfants `run_workflow` (`source="workflow"`, `depth=depth+1`, héritage `bridge_workspace`), sans doublon ni cycle.
- Une session racine ayant reçu un callback `gravity-bridge v0.2.0` (`direction='callback'`, `action='send_message'`) n'est **jamais** considérée comme enfant Bridge et conserve ses liens/statuts actifs dans `discover_bridge_links()`.
- `list_gravity_conversations()` et `list_pending_sessions()` excluent tous les enfants connus (Bridge + subagents + `run_workflow`) et ne retiennent en `pending` que les vraies racines Gravity (`has_gravity_cmd`, `runs.jsonl`, ou `caller_conversation_id` dans `bridge.db`).

---

## 2. Capacités natives Antigravity vérifiées
- `run_workflow` (App `v2.32+` / CLI `v1.5.9+`, vérifié dans [`IMPACT.md`](../../tracking/antigravity/IMPACT.md)) journalise les agents exécutés dans `.system_generated/tasks/task-<N>.log` et `.system_generated/messages/*.json` (`sourceMetadata.tool.toolCall.name == "run_workflow"` + `stepIndex`, ainsi qu'en sortie synchrone du transcript) au format `- [agent:<type>] <Role>: <state> (<uuid>)`, sans créer de fichier dans `.system_generated/subagents/`. Un lecteur dédié lecture seule côté `gravity-metrics` est donc indispensable.

---

## 3. Options & Arbitrage

| Sujet | Option retenue | Alternatives écartées | Verdict |
|---|---|---|---|
| **Découverte `run_workflow` & hygiène** | **Option A :** Patch ciblé `v0.4.2` (`bridge_links.py`, `collector.py`, `markdown_report.py`) en 100 % stdlib | Attendre une hypothétique API native unifiée `subagents/` pour `run_workflow` | **Retenue** |
| **Audits couvrant 2 conversations racines** | **Option A (KISS/YAGNI) :** Aucune fusion multi-racines dans `history.jsonl` ; `audits_reader.py` relie déjà nativement plusieurs UUIDs archivés au même Audit Agent | Fusionner plusieurs racines dans `history.jsonl` (casse la clé d'immutabilité `(conversation_id, window_start_step)` et le fenêtrage) | **Retenue** |

---

## 4. Architecture retenue

### A. `plugin/metrics/bridge_links.py` (Bug P0 callback `v0.2.0`)
- **`load_bridge_target_conversation_ids()` :** lire `threads.target_conversation_id` tel quel ; sur `jobs`, exclure dynamiquement `direction = 'callback'` (si colonne `direction` présente) et `action = 'send_message'` (si colonne `action` présente).
- **`load_bridge_caller_conversation_ids(bridge_db=None) -> Set[str]` :** retourner les `caller_conversation_id` distincts de `threads` (si colonne présente, lecture seule `?mode=ro`).
- **`_query_bridge_db_for_threads()` & `discover_bridge_links()` :** séparer le dernier job `outbound` (non-callback, seul autorisé pour les replis `to_workspace` et `target_conversation_id`) des jobs `callback`, tout en évaluant `has_active_job = True` si au moins un job (`outbound` **ou** `callback`) a un statut dans `ACTIVE_BRIDGE_JOB_STATUSES`.

### B. `plugin/metrics/collector.py` (`run_workflow` & filtrage strict)
- **Extraction `run_workflow` :**
  - Expressions `_WORKFLOW_AGENT_LINE_RE = re.compile(r"^\s*-\s+\[agent:([^\]]+)\]\s+([^:]+?):\s*([^(]+?)\s*\(([0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12})\)")` et `_TASK_STEP_RE = re.compile(r"^task-(\d+)\.log$", re.IGNORECASE)`.
  - **`discover_workflow_children(parent_cid, brain_dir)`** lit en lecture seule dans cet ordre avec déduplication par `conversation_id` (et exclusion stricte de `parent_cid`) :
    1. `.system_generated/tasks/task-*.log` (`spawn_step_index = int(N)` si `task-<N>.log`) ;
    2. `.system_generated/messages/*.json` (hors `read.json`, si `sourceMetadata.tool.toolCall.name == "run_workflow"` ou `"[agent:"` dans `content`, `spawn_step_index = sourceMetadata.tool.stepIndex`) ;
    3. repli `transcript.jsonl` (`GENERIC` / `SYSTEM_MESSAGE` contenant `"[agent:"` pour exécutions synchrones).
- **Arbre unifié `discover_agent_tree()` :** enfiler chaque enfant retourné par `discover_workflow_children(cid, base)` avec `source="workflow"`, `depth=depth+1`, `type_name`, `role`, `state`, `spawn_step` et héritage de `bridge_workspace=cur_bridge_ws` (afin d'imputer les coûts des workflows exécutés sous un Bridge dans `by_workspace[cur_bridge_ws]` et `by_phase["bridge:<ws>"]`). `pricing.py:TYPE_TO_CATEGORY` classe déjà `planner` → `orchestration`, `builder` → `build`, `reviewer` → `verification`.
- **Enfants connus & racines strictes :**
  - **`load_known_child_conversation_ids(brain_dir, bridge_db_path=None)` :** agrège `load_bridge_target_conversation_ids(bridge_db_path)`, les `conversationId` de `*/.system_generated/subagents/*.json` (**en excluant tout pointeur `scid == cdir.name` ou `subagentDescriptor.typeName.lower() == "root"`** afin de préserver la détection de cycles parent), et les `conversation_id` de `discover_workflow_children()` (en excluant `wcid == cdir.name` et `type_name.lower() == "root"`).
  - **`list_gravity_conversations()` & `list_pending_sessions()` :** supprimer `_has_gravity_workspace_uri()` ainsi que les heuristiques `"gravity" in first_prompt_raw.lower()` / `"gravity" in title.lower()`. Exclure `cdir.name in known_child_ids` et `is_bridge_child_conversation(...)`. Retenir uniquement `is_gravity = (not is_child) and (has_gravity_cmd or cdir.name in known_session_ids or cdir.name in bridge_caller_ids)`.

### C. `plugin/metrics/markdown_report.py` & `plugin/metrics/__init__.py`
- Dans `render_inspect_text()` et `render_session_detail_markdown()`, afficher le tag `[workflow]` / `[workflow · d.<depth>]` pour `source == "workflow"` (symétrique à `[bridge]`).
- Exporter `load_bridge_caller_conversation_ids`, `discover_workflow_children` et `load_known_child_conversation_ids` dans `plugin/metrics/__init__.py`.

---

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`templates/repo-standard.md`](../../templates/repo-standard.md) et [`tracking/projects/gravity-metrics.md`](../../tracking/projects/gravity-metrics.md) :
  - 100 % stdlib Python 3.10+ (UTF-8 sans BOM, LF), lecture seule stricte sur `brain/` et `bridge.db`, aucun changement de `SCHEMA_VERSION` (`2.1.0`) ni de `history.jsonl`, zéro fichier dans les workspaces cibles, `"python3"` conservé, `plugin/rules/AGENTS.md <= 2 048` octets, bump complet `0.4.2` sur manifeste/MCP/UI/tests/docs.

---

## 6. Découpage en handoffs
1. [`2026-11-22-gravity-metrics-workflow-tree-and-pending-v0.4.2.md`](../../handoffs/archive/2026-11-22-gravity-metrics-workflow-tree-and-pending-v0.4.2.md) — *Rattachement `run_workflow`, correctif P0 callback `bridge.db v0.2.0` et filtrage strict `pending` (`gravity-metrics v0.4.2`).*
