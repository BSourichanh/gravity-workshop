# Dashboard Live : Détection stricte des sessions Gravity

- **Spec ID :** `SPEC-UX-05`
- **Date :** 2026-12-01
- **Statut :** `done`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`, `AC-4`
- **Projets impactés :** `gravity`
- **Tasks :** [`2026-12-01-w1-gravity-live-gravity-only-sessions.md`](../../tasks/archive/2026-12-01-w1-gravity-live-gravity-only-sessions.md)

---

## 1. Problème & Critères de succès
Dans `../gravity`, `discover_brain_sessions` retient toute conversation `brain/<cid>` modifiée sous `6h` (`within_6h`) ou `48h` avec subagents/swarm (`has_multi_agent`). En réel, `6` chats ordinaires (dont `1` avec subagent natif) polluent les `15` sessions Live alors que `gravity-metrics::list_pending_sessions` n'en remonte que `2`.

- **`AC-1` (Filtrage Gravity-only) :** racine `brain/<cid>` éligible ssi `cid` dans `active_captures`/`recent_arch_cids`/`archived_map`/`recorded_by_cid` ou un `USER_INPUT` satisfait `is_gravity_session_prompt` (`/gravity-workflow`, `/gravity-architect`, `/gravity-bridge`, `/gravity <non-consultatif>`). Exclusions : `/gravity` nu, `/gravity status|doctor|dashboard|modules|help|overview`, `/gravity-metrics`, `/caveman`, `/swarm` seul, chats `<6h`, multi-agents non-Gravity `<48h`, `session_meta`-only. Override `session_id=` et fenêtres `6h`/`48h` préservés.
- **`AC-2` (Cache incrémental O(1)) :** `_GRAVITY_SESSION_CACHE` dans `live_provider.py` (`path -> (inode, size, mtime_ns, found, offset, partial)`), purgé dans `reset_live_cache()`, court-circuit `True`, pré-filtre bytes `b"gravity"` insensible à la casse + `b"USER_INPUT"`, sans modifier `_CACHE_STATS["bytes_read"]`.
- **`AC-3` (Tests) :** `is_gravity_session_prompt`, exclusions (`<6h`, multi-agent `<48h`, consultatifs, `session_meta`-only), cache `False -> True`, et MAJ des fixtures existantes sans commande Gravity.
- **`AC-4` (Invariants & budgets) :** `../gravity` seul (`2` fichiers code `<= 5`), `live_progress.py` (`796 L`), `gravity_shared/`, `mcp/ui/*` (`134 281 B`) et `gravity-metrics` intacts, stdlib Python 3.10+, RO strict, `validate.py --strict`, `agy plugin validate ./plugin --strict`, `unittest` PASS.

## 2. Capacités existantes vérifiées
- `gravity-metrics::prompt_classifier.py::is_gravity_session_prompt` et `milestone_analyzer.py::list_pending_sessions` filtrent déjà côté Metrics.
- `gravity/plugin/_shared/transcript_reader.py::normalize_user_prompt` extrait les prompts `USER_INPUT`.

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| A : Helpers `live_sessions.py` + cache `live_provider.py` | 1 dépôt, 0 churn `_shared/`, `dashboard_provider.py` (`794 L`) intact | Duplication minime (~15 L) | **Retenue** |
| B : Porter dans `gravity_shared/` | SSOT strict | `sync_shared` + 4 commits | Rejetée |
| C : Ajouter `ignored.json` via `live-meta` | Filtre ignorées | Hors périmètre, `794/800 L` | Rejetée |

## 4. Architecture retenue
1. `live_sessions.py` : `is_gravity_session_prompt(raw)` + `transcript_has_gravity_cmd(path)` (symlink-safe, pré-filtre bytes) ; `discover_brain_sessions(..., has_gravity_cmd_fn=None)` retient `is_gravity or explicit_hit`.
2. `live_provider.py` : `_GRAVITY_SESSION_CACHE` (LRU borné, purgé par `reset_live_cache()`) + `_has_gravity_cmd_cached` passé à `_discover_brain_sessions`.

## 5. Impacts & Invariants vérifiés
Contrôle contre [`tracking/projects/gravity.md`](../tracking/projects/gravity.md), [`IMPACT.md`](../tracking/antigravity/IMPACT.md) et [`docs/INDEX.md`](../docs/INDEX.md) : 0 impact HTML (`134 281 B`), 0 impact `live_progress.py` (`796 L`).

## 6. Découpage en tasks (vagues)
| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-UX-15` | `1` | `gravity` | [`2026-12-01-w1-gravity-live-gravity-only-sessions.md`](../../tasks/archive/2026-12-01-w1-gravity-live-gravity-only-sessions.md) | Filtrage Gravity-only + cache + tests |
