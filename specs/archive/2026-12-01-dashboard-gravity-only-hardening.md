# Dashboard Live & Écosystème : Durcissement 100 % Gravity-only

- **Spec ID :** `SPEC-UX-06`
- **Date :** 2026-12-01
- **Statut :** `done`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`, `AC-4`, `AC-5`, `AC-6`
- **Projets impactés :** `gravity` | `gravity-metrics` | `gravity-workflow`
- **Tasks :**
  - [`2026-12-01-w1-gravity-live-sessions-hardening.md`](../../tasks/archive/2026-12-01-w1-gravity-live-sessions-hardening.md) (`TASK-UX-16`)
  - [`2026-12-01-w1-metrics-gravity-filter-and-archive-guard.md`](../../tasks/archive/2026-12-01-w1-metrics-gravity-filter-and-archive-guard.md) (`TASK-MET-07`)
  - [`2026-12-01-w1-workflow-stop-and-worktree-isolation.md`](../../tasks/archive/2026-12-01-w1-workflow-stop-and-worktree-isolation.md) (`TASK-WF-06`)

---

## 1. Problème & Critères de succès

Malgré `SPEC-UX-05` (`TASK-UX-15`), des sessions non-Gravity et sous-agents remontent encore dans le dashboard Gravity sur `3` axes :
1. **Live (`Session`) & `Historique` :** un sous-agent (`748c2efd`, `0 USER_INPUT`) contourne `child_cids` via `archived_roots` (`live_sessions.py~L245-265`), un chat non-Gravity archivé (`9b5b9844`, `window_mode="full_conversation"`, sans `"gravity"` dans `features_used`) remonte sans vérification dans `recent_arch_entries`, et les parents non-Gravity court-circuitent la collecte des enfants (`~L225-226`). De plus, une conversation Gravity archivée réutilisée par un tour non-Gravity re-bascule en `Récentes` (`~L71-75`).
2. **Classifieur & Archivage (`gravity-metrics`) :** `is_gravity_session_prompt` n'exclut pas les commandes consultatives `/gravity-architect` (`status|init|sync|...`) et `/gravity-workflow` (`status|evals|init|help`), et `archive_conversation` (`store.py`) n'empêche pas l'archivage d'un sous-agent (y compris `swarm/members.json`) ou d'un transcript sans `USER_INPUT`.
3. **Workflow (`live_workspaces.json`) :** `stop_session_logger.py` et `state_writer._register_active_workspace` journalisent tout workspace/worktree non-Gravity (ex. `artichaos`), et `live_provider.py` (`~L589`) appelle le SPI `workflow` avec `ws=""` quand `selected is None`, tirant `workspaces[0]` en repli.

### Critères d'acceptation vérifiables (`AC-1`..`AC-6`)
- **`AC-1` (Commandes consultatives alignées `SPI-2`) :** `is_gravity_session_prompt` dans `gravity` (`live_sessions.py`) et `gravity-metrics` (`prompt_classifier.py`) exclut `/gravity-architect` nu et sous-commandes `{"init", "add", "sync", "status", "archive", "audit", "help"}`, ainsi que `/gravity-workflow` nu et sous-commandes `{"status", "evals", "init", "help"}` (même précédées des préfixes `{"evo", "quick", "standard", "deep", "--no-verify", "unsafe", "slow", "fast"}`), tout en préservant `True` pour `/gravity-workflow quick|standard|deep|evo` sans autre token, `/gravity-bridge*` et `/gravity init`.
- **`AC-2` (`child_cids`, `archived_roots` & métadonnées d'archive) :** dans `live_sessions.py::discover_brain_sessions`, collecter `strong_ids` (`subagents/` + `swarm/members.json`) avant les skips `within_48h`/`is_gravity`, construire `candidates_by_cid` depuis `roots` (non `candidates`), ignorer `rcid in child_cids` dans `recent_arch_entries`, et filtrer les entrées `recent_archived`/`recorded_by_cid` via `is_archived_record_gravity(rec)` (`False` si `user_inputs == 0` ou si `features_used` est une liste explicite sans `"gravity"` et `window_mode != "gravity_session"`, tout en restant rétro-compatible `True` si ces clés manquent dans un mock). `history.py::build_recorded_index` expose `window_mode`, `features_used`, `user_inputs`, `root_last_step_index` (`0` ligne ajoutée dans `gravity-metrics/plugin/scripts/dashboard_provider.py`).
- **`AC-3` (Conversation archivée réutilisée avec tour non-Gravity) :** `live_sessions.py` ajoute `transcript_has_gravity_cmd_after(path, *, after_epoch=None, after_step=None)`. Lorsqu'une racine archivée hors `active_captures` a `mtime_ns / 1e9 > archived_at + 60.0`, elle ne redevient `archived=False` (`Récentes`) que si un `USER_INPUT` Gravity existe après `root_last_step_index` (ou `archived_at` en repli), sans altérer le tuple ni le court-circuit de `_GRAVITY_SESSION_CACHE` dans `live_provider.py`.
- **`AC-4` (Garde-fou archivage sous-agent / 0 `USER_INPUT`) :** `agent_tree.py::load_known_child_conversation_ids` scanne aussi `swarm/members.json` (hors `role == "coordinator"` et `member_cid == parent_cid`) ; `store.py::archive_conversation` lève `ValueError` si `not force` et (`cid` est un enfant connu/bridge ou `tx["first_prompt_raw"] is None` hors `update_sealed`). `cli.py add` sur prompts non-slash reste intact.
- **`AC-5` (Isolation `live_workspaces.json` & repli `live.workflow`) :** `state_writer.py::_register_active_workspace` ignore `is_worktree_path(ws_root)` ; `gravity-workflow/plugin/scripts/dashboard_provider.py` (`_load_registered_workspaces_ro`, `_scan_workspaces_dir_ro`) filtre `is_worktree_path` en RO ; `stop_session_logger.py::main` quitte en no-op sur worktree ou lorsque le transcript présent sur disque n'a aucune commande Gravity/`/caveman` (repli préservé si aucun transcript n'existe sur disque). Dans `gravity/plugin/dashboard/providers/live_provider.py` (`~L589`), lorsque `selected is None`, `allow_wf_state = bool(ws.strip())` (sans casser `selected is not None` avec `effective_ws == ""`).
- **`AC-6` (Invariants, budgets & non-régression) :** 100 % stdlib Python 3.10+, UTF-8 sans BOM / LF, `< 800 L`/fichier `.py`, `0` modification de `gravity_shared/`, `live_progress.py` (`796 L`), `gravity-metrics/plugin/scripts/dashboard_provider.py` (`794 L`) et `plugin/mcp/ui/*` (`134 281 B`), `validate.py --strict`, `agy plugin validate`, `unittest` et `audit_ecosystem.py --verify-parallel --strict` 100 % PASS.

---

## 2. Capacités existantes vérifiées

- `gravity/shared/gravity_shared/transcript_reader.py` fournit déjà `is_worktree_path` et `normalize_user_prompt` dans les `_shared/` des 3 dépôts.
- `gravity-metrics/plugin/metrics/history.py::to_session_record` persiste déjà `window_mode`, `features_used`, `user_inputs` et `root_last_step_index` dans `history.jsonl`.
- `gravity-architect/plugin/config/module.json` et `gravity-workflow/plugin/config/module.json` définissent déjà les `exclude_subcommands` `SPI-2` de référence.

---

## 3. Options & Arbitrage

| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Durcissement ciblé parallèle Vague 1 (`gravity`, `gravity-metrics`, `gravity-workflow`)** | 3 tasks parallèles indépendantes, 0 churn `_shared/` ni `gravity-architect`, respect strict des budgets `794 L` / `796 L` / `134 281 B` | Légère duplication de `is_gravity_session_prompt` entre `gravity` et `gravity-metrics` (testée des deux côtés) | **Retenue** |
| B — Centraliser `is_gravity_session_prompt` dans `gravity_shared/` | SSOT strict sur le classifieur | Touche 4 dépôts (incl. `gravity-architect`), impose `sync_shared.py` et 2 vagues séquentielles | Rejetée |

*Note opérationnelle (hors mutation silencieuse) :* les 3 entrées historiques déjà écrites dans `~/.gemini/gravity/metrics/data/history.jsonl` (`9b5b9844`, `748c2efd`, `22377d72`) seront filtrées à l'affichage Live par `AC-2`, et pourront être purgées de `Historique` sur confirmation humaine via `cli.py remove` après déploiement.

---

## 4. Architecture retenue

1. **Domaine Live (`gravity/plugin/dashboard/providers/live_sessions.py` + `live_provider.py`) :**
   - Passe de collecte des enfants (`subagents/` + `swarm/members.json`) découplée des filtres d'éligibilité `is_gravity`/`within_48h`.
   - Construction de `candidates_by_cid` depuis `roots` uniquement, garde `rcid not in child_cids` et `is_archived_record_gravity` sur `archived_roots`, et validation post-archive `transcript_has_gravity_cmd_after` sur réouverture de conversation archivée.
   - `live_provider.py` garde `_GRAVITY_SESSION_CACHE` intact et coupe le repli SPI `workflow` lorsque `selected is None` et `ws == ""`.
2. **Collecte & Indexation (`gravity-metrics/plugin/metrics/`) :**
   - `prompt_classifier.py` aligne `is_gravity_session_prompt` sur `AC-1` ; `history.py::build_recorded_index` enrichit les résumés `live-meta` (`4` champs déjà stockés dans `history.jsonl`) ; `agent_tree.py` complète les enfants via `swarm/members.json` ; `store.py::archive_conversation` bloque l'archivage accidentel d'enfants ou de transcripts à `0 USER_INPUT`.
3. **Hooks & Registre Workspaces (`gravity-workflow/plugin/`) :**
   - `state_writer.py::_register_active_workspace` (frontière d'écriture) et `dashboard_provider.py` (lecture RO) filtrent `is_worktree_path` ; `stop_session_logger.py` ignore les worktrees et les sessions avec transcript sans commande Gravity/`/caveman`.

---

## 5. Impacts & Invariants vérifiés

- Contrôle effectué contre [`gravity.md`](../tracking/projects/gravity.md), [`gravity-metrics.md`](../tracking/projects/gravity-metrics.md), [`gravity-workflow.md`](../tracking/projects/gravity-workflow.md), [`IMPACT.md`](../tracking/antigravity/IMPACT.md) et [`hooks-and-safety.md`](../docs/contracts/hooks-and-safety.md).
- Invariants préservés : 100 % stdlib Python 3.10+, RO strict sur `brain/`, `$GRAVITY_HOME` isolé, `PreToolUse` (`pre_tool_guard.py`) maintenu fail-closed globalement, tous fichiers `.py < 800 L`, bundle HTML `<= 135 000 B`.

---

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-UX-16` | `1` | `gravity` | [`2026-12-01-w1-gravity-live-sessions-hardening.md`](../tasks/2026-12-01-w1-gravity-live-sessions-hardening.md) | `child_cids`, `archived_roots`, `is_archived_record_gravity`, post-archive & repli `workflow` |
| `TASK-MET-07` | `1` | `gravity-metrics` | [`2026-12-01-w1-metrics-gravity-filter-and-archive-guard.md`](../tasks/2026-12-01-w1-metrics-gravity-filter-and-archive-guard.md) | Filtre consultatif `SPI-2`, champs `build_recorded_index`, `swarm` children & garde `archive_conversation` |
| `TASK-WF-06` | `1` | `gravity-workflow` | [`2026-12-01-w1-workflow-stop-and-worktree-isolation.md`](../tasks/2026-12-01-w1-workflow-stop-and-worktree-isolation.md) | Isolation worktree `state_writer`/`dashboard_provider` & garde transcript `stop_session_logger` |
