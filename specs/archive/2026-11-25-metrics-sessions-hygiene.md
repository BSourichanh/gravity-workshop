# Hygiène des sessions dans Gravity Dashboard et Gravity Metrics

- **Date :** 2026-11-25
- **Statut :** `validated`
- **Projets impactés :** `gravity-metrics` | `gravity`
- **Tasks :**
  - [`2026-11-25-w1-gravity-metrics-sessions-hygiene.md`](../tasks/2026-11-25-w1-gravity-metrics-sessions-hygiene.md)
  - [`2026-11-25-w1-gravity-live-and-metrics-sessions-hygiene.md`](../tasks/2026-11-25-w1-gravity-live-and-metrics-sessions-hygiene.md)

---

## 1. Problème & Critères de succès
L'utilisateur observe une inflation artificielle du nombre de sessions affichées dans Gravity Dashboard (`En direct` et `Métriques`) ainsi que dans les captures en attente :
1. **Sélecteur `En direct` (`live_provider`) :** `25` sessions affichées (`MAX_ROOT_SESSIONS = 25`), incluant `9` anciens jobs enfants `[GRAVITY-BRIDGE` et `3+` enfants `run_workflow` non filtrés, plus toutes les vieilles sessions déjà archivées ou purement consultatives.
2. **Auto-capture `/gravity-architect` trop large :** toute question libre (`/gravity-architect pourquoi...`) crée une entrée dans `active_captures.json` qui contourne le filtre anti-bruit de `list_pending_sessions()` et pollue immédiatement l'onglet **À enregistrer**.
3. **Accumulation worktree dans `session_meta.json` & `_is_worktree_cwd` incomplet :** des entrées worktree antérieures subsistent dans `session_meta.json`, et `gravity/plugin/dashboard/providers/metrics_provider.py::_is_worktree_cwd` ne couvre pas `/gravity-worktrees/`, `/.worktrees/` ni `/worktrees/`.
4. **Comptage « Répartition par Dossier / Workspace » ambigu :** `_aggregate_by_workspace` additionne 1 session par dossier touché (`43` « sessions » affichées cumulées pour `14` sessions uniques réelles).

### Critères de succès mesurables
- Le sélecteur `En direct` n'expose ni enfants `[GRAVITY-BRIDGE]`, ni enfants `run_workflow`, ni worktrees, tout en privilégiant les sessions actives/récentes avec repli sûr si tout est ancien/archivé.
- `_CACHE_STATS["bytes_read"]` reste strictement inchangé sur les lectures incrémentales (`test_incremental_offset_read_and_since_signature` 100 % vert).
- Une question consultative `/gravity-architect pourquoi ...` n'apparaît plus en **À enregistrer** et ne démarre pas de fausse capture, tandis que `/gravity-architect handoff ...`, `/gravity-architect spec ...` et `/gravity-metrics start` restent 100 % fonctionnels.
- `session_meta.json` purge automatiquement les worktrees historiques à la lecture/écriture.
- Le panneau **Répartition par Dossier / Workspace** clarifie le total de sessions uniques et le poids `%` par dossier.

---

## 2. Capacités existantes vérifiées
- `gravity-metrics/plugin/hooks/session_start_metrics.py::_is_subagent_worktree` filtre déjà 4 motifs worktrees, mais `lifecycle.py` ne purge pas les entrées historiques déjà écrites dans `session_meta.json`.
- `gravity-metrics/plugin/metrics/collector.py` dispose déjà de `discover_workflow_children()` et `is_bridge_child_conversation()`, mais `_architect_auto` contourne l'anti-bruit via `cap_entry is None` (`~L3515`).
- `gravity/plugin/dashboard/providers/live_provider.py` lit déjà `subagents/*.json` et `swarm/members.json` avec cache incrémental par `stat`, mais ignore `[GRAVITY-BRIDGE]`, `run_workflow` (`tasks/task-*.log`, `messages/*.json`) et `history.jsonl`.

---

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| A — Filtrage ciblé caché + marquage `source="architect_auto"` + clarification UI | Zéro régression sur captures manuelles (`/gravity-metrics start`) et `bytes_read` incrémental ; 100 % rétrocompatible | Nécessite coordination 2 dépôts (`gravity-metrics` + `gravity`) | **Retenue** |
| B — Supprimer toute auto-capture `/gravity-architect` ou re-scanner `brain/` dans `metrics_provider` | Plus simple localement | Casserait les tests `test_hook.py` et violerait l'invariant « 0 scan `brain/` » de `metrics_provider` | Rejetée |

---

## 4. Architecture retenue

### Lot 1 (`gravity-metrics`) — Hygiène capture, anti-bruit & `session_meta.json`
- **`plugin/metrics/lifecycle.py` :**
  - Ajouter un helper partagé `_is_worktree_path(cwd)` couvrant `/.gemini/antigravity/worktrees/`, `/gravity-worktrees/`, `/.worktrees/`, `/worktrees/`, `\worktrees\`.
  - Dans `load_session_meta` et `record_session_meta`, filtrer/purger toute entrée dont `cwd` est un worktree.
  - Dans `start_active_capture(..., source: str = "manual")`, stocker `"source": source` (défaut `"manual"` pour rétrocompatibilité).
- **`plugin/hooks/pre_invocation_metrics.py` :**
  - Exclure de `_ARCHITECT_RUN_RE` les questions purement consultatives (débutant par `pourquoi|comment|combien|explique(?:-moi)?|qu'est-ce|est-ce que|quel(?:le)?s?|liste(?:r)?|montre|affiche|résume` sans verbe d'action impératif ni sous-commande `spec|task`).
  - Dans `_maybe_auto_start_architect_capture`, passer `source="architect_auto"` à `start_active_capture`.
- **`plugin/metrics/collector.py` :**
  - Dans `list_pending_sessions` (`~L3511-L3518`), appliquer le filtre anti-bruit lorsqu'une capture est purement `architect_auto` (`cap_entry is None or cap_entry.get("source") == "architect_auto"`) et sans activité de travail (`not has_work_activity`, `not wf_children`, aucun sous-agent de prod actif). Les captures manuelles (`source != "architect_auto"`) restent intactes.

### Lot 2 (`gravity`) — Filtrage `En direct`, worktrees `metrics_provider` & UI
- **`plugin/dashboard/providers/live_provider.py` :**
  - Ajouter `_BRIDGE_SNIFF_CACHE` (clé `str(tpath)`, valeur `(inode, is_bridge)`) lisant au plus 20 lignes pour détecter `[GRAVITY-BRIDGE` au premier `USER_INPUT` **sans toucher `_CACHE_STATS["bytes_read"]`**.
  - Ajouter `_WF_CHILD_CACHE` (clé `str(path)`, valeur `(inode, size, mtime_ns, set_cids)`) extrayant les UUID enfants `run_workflow` sur motif `[agent:<type>] ... (<UUID>)` depuis `tasks/task-*.log` et `messages/*.json` (hors `read.json`), **sans toucher `_CACHE_STATS["bytes_read"]`**.
  - Réinitialiser ces deux caches dans `reset_live_cache()`.
  - Croiser `m_home / "data" / "history.jsonl"` (lecture légère sans toucher `_CACHE_STATS["bytes_read"]`) pour marquer `archived: bool` (`status == "archived"` sans activité postérieure `mtime > ended_at + 60s` et hors `active_captures`) et appliquer la fenêtre `LIVE_RECENT_WINDOW_S = 6 * 3600` avec **repli fail-safe** (garder au moins les 3 racines non-enfants les plus récentes + `session_id` explicitement demandé). Exposer `"archived": bool` dans `sessions_list`.
- **`plugin/dashboard/providers/metrics_provider.py` :**
  - Aligner `_is_worktree_cwd` sur `/.gemini/antigravity/worktrees/`, `/gravity-worktrees/`, `/.worktrees/`, `/worktrees/`, `\worktrees\`.
  - Exposer `"source": str((cap or {}).get("source") or "")` dans `_derive_pending_states_ro` (0 scan `brain/`, worktrees dans `active_captures` conservés).
- **`plugin/mcp/ui/charts_js.py`, `metrics_views_js.py`, `live_views_js.py` :**
  - `charts_js.py::renderWorkspaceBreakdown` : afficher `fmtTokens(val) + " (" + fmtPct(r.share_pct) + ") · " + r.sessions + " sess."` si `r.share_pct != null` (sinon format existant), afin de distinguer la part relative et les participations par dossier.
  - `metrics_views_js.py::_renderMetricsOverview` : afficher dans l'en-tête `wsPanel` un badge/mention du total de sessions uniques (`kpis.sessions_count + " session(s) unique(s) · multi-dépôts comptés par dossier"`).
  - `live_views_js.py::_renderLiveToolbar` : ajouter `[archivée]` dans le libellé `<option>` lorsque `s.archived` est vrai.

---

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/gravity-metrics.md`](../tracking/projects/gravity-metrics.md) et [`tracking/projects/gravity.md`](../tracking/projects/gravity.md) :
  - Branches `dev`, 100 % stdlib Python 3.10+, zéro dépendance codée en dur entre modules, zéro `innerHTML`, budget bundle HTML respecté, `AGENTS.md` plugin intacts.
  - Compatibilité `metrics_provider` sans scan `brain/` préservée.

---

## 6. Découpage en tasks (vagues)
1. [`2026-11-25-w1-gravity-metrics-sessions-hygiene.md`](../tasks/2026-11-25-w1-gravity-metrics-sessions-hygiene.md) — *Vague 1 — Filtrage auto-capture consultative `/gravity-architect`, anti-bruit `architect_auto` et purge worktrees `session_meta.json`.*
2. [`2026-11-25-w1-gravity-live-and-metrics-sessions-hygiene.md`](../tasks/2026-11-25-w1-gravity-live-and-metrics-sessions-hygiene.md) — *Vague 1 — Exclusion enfants Bridge/`run_workflow` + filtre fraîcheur `En direct`, alignement worktrees `metrics_provider` et clarification UI dossiers.*
