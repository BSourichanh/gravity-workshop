# Task — `gravity` : Suivi complet sous-agents backend (Live & Metrics)

- **Vague :** `1`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-25-dashboard-complete-subagent-tracking.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Corriger le moteur Python de suivi Live et de détail Métriques dans `../gravity` afin que :
1. L'onglet **En direct** cible uniquement la session en cours (plus de sessions archivées/anciennes en repli), découvre récursivement **100 %** des agents (`root`, `swarm/members.json`, `subagents/*.json`, enfants `run_workflow` à toute profondeur `depth >= 1`) et dérive les vrais statuts (`active`, `waiting`, `error`, `done`) via détection autonome de fin propre (`clean_termination`) et d'erreur terminale — résolvant les sous-agents `invoke_subagent` bloqués en `SUBAGENT_STATE_ALIVE` et le `coordinator` bloqué en `waiting`.
2. L'onglet **Métriques** (`get_session_detail`) préserve tous les agents (jusqu'à `MAX_AGENTS_IN_DETAIL = 200`) sous le budget `450_000` o en allégeant d'abord les champs verbeux par agent avant toute troncature.

## Décisions figées
- **Zéro import vers `gravity-metrics` :** toute la détection (`clean_termination`, `error`, `run_workflow`) est implémentée en stdlib pure dans un nouveau module SRP `plugin/dashboard/providers/live_tree.py` (maintient chaque fichier `< 800 L`).
- **Session en cours uniquement (`_discover_brain_sessions`) :**
  - Si `explicit_cid` non vide : retourne uniquement `[explicit_cid]` (si dossier présent).
  - Sinon, sélectionne au plus `1` racine : la racine non archivée la plus récente présente dans `active_captures`, sinon la racine non archivée fraîche (`<= LIVE_RECENT_WINDOW_S`) la plus récente, sinon `[]` (`available=False` / aucune session en cours).
  - Les descendants (`subagents/*.json`, `swarm/members.json`, `run_workflow` `tasks/task-*.log` + `messages/*.json` + `transcript.jsonl`) sont exclus récursivement des candidats racines.
- **Terminaison propre & erreurs (`live_tree.py`) :**
  - Parser incrémental enrichi (`last_non_sys_type`, `last_non_sys_status`, `last_non_sys_shell_nonzero` hors corps `Command output:`/`Showing lines `, `last_planner_status`, `last_planner_terminal_tool` in `{"finish","post_message","swarm_wait","send_message"}`, `trailing_after_planner_all_clean_generic`, `wf_child_refs` collectées incrémentalement sur `[agent:...]`).
  - `SUBAGENT_STATE_ALIVE` + `clean_termination` (sans `RUNNING` ni enfant actif) → `done`.
  - `coordinator` `/swarm` → `done` si session archivée ou tous workers terminés/tués et `clean_termination` vrai.
  - Erreur terminale (`ERROR`/`FAIL` dans `sub_state`, `last_non_sys_status` in `{"ERROR","INVALID","FAILED"}`, ou `GENERIC` avec `shell_nonzero`) → `error`.
  - Session archivée sans erreur → `done`.
- **Arbre BFS récursif & Signature :**
  - Parcours `depth >= 1` anti-cycle (`seen_cids`), exposant `parent_id`, `parent_name`, `depth`, `source` (`root`|`swarm`|`subagent`|`workflow`), `spawn_step`, `clean_termination`, `error_steps`, `children_count`.
  - `sig_parts` inclut `messages/*.json` et les transcripts de tous les descendants BFS sans relecture superflue (`_CACHE_STATS["bytes_read"]` préservé).
- **Budget `get_session_detail` (`metrics_provider.py`) :** si payload `>= 450_000` o, retirer d'abord `tool_calls_by_name`, `cost_usd_projection`, `error_reasons`, `transcript_path`, `step_latencies_ms` des entrées `agents` avant de recourir à une coupe `agents[:N]`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/dashboard/providers/live_tree.py` *(nouveau, code)*
  - `plugin/dashboard/providers/live_provider.py` *(code)*
  - `plugin/dashboard/providers/metrics_provider.py` *(code)*
  - `tests/test_live_and_metrics_actions.py` *(test, non-code)*
- **Exclu :** `plugin/mcp/ui/*` et `CHANGELOG.md` (Vague 2), `../gravity-metrics/*`.

## Ancres exactes
- `plugin/dashboard/providers/live_tree.py::discover_live_tree (~L1-L260)` — *nouveau module SRP : regex `run_workflow` `[agent:type] role: state (uuid)`, détection `clean_termination` / `error`, dérivation statut Live, collecte BFS récursive `discover_live_tree`.*
- `plugin/dashboard/providers/live_provider.py::_new_transcript_acc (~L181-L188)` — *étendre l'accumulateur incrémental avec les champs de terminaison et références `[agent:...]`.*
- `plugin/dashboard/providers/live_provider.py::_apply_transcript_obj (~L213-L248)` — *mettre à jour les champs de terminaison propre, `shell_nonzero` et `wf_child_refs` à chaque ligne incrémentale.*
- `plugin/dashboard/providers/live_provider.py::_derive_agent_status (~L290-L311)` — *déléguer au calcul `live_tree` (`clean_termination`, `error`, `coordinator` clos, session archivée).*
- `plugin/dashboard/providers/live_provider.py::_build_agent_entry (~L314-L330)` — *exposer `parent_id`, `parent_name`, `depth`, `source`, `spawn_step`, `clean_termination`, `error_steps`, `children_count`.*
- `plugin/dashboard/providers/live_provider.py::_discover_brain_sessions (~L441-L541)` — *exclusion récursive des descendants et sélection stricte de la session en cours uniquement (`<= 1` sans `explicit_cid`).*
- `plugin/dashboard/providers/live_provider.py::get_live_session_state (~L543-L658)` — *signature complète (`messages/*.json` + descendants BFS) et assemblage arbre complet via `live_tree`.*
- `plugin/dashboard/providers/metrics_provider.py::get_session_detail (~L635-L701)` — *allégement progressif des champs lourds par agent sous budget `450_000` o avant toute troncature.*
- `tests/test_live_and_metrics_actions.py::TestLiveProvider (~L44-L491)` — *adapter `test_excludes_bridge_and_run_workflow_children_without_bytes_read_drift` (`~L341`) et `test_freshness_filtering_archived_and_fallback` (`~L427`) au contrat session courante, et tester `SUBAGENT_STATE_ALIVE` terminé, `coordinator` clos, `run_workflow` récursif `depth >= 2`, `error`, `sig_parts` et conservation `agents > 30` dans `get_session_detail`.*

## Invariants à respecter
- Branche **`dev`**, 100 % stdlib Python 3.10+, UTF-8 sans BOM + LF.
- Zéro dépendance codée en dur vers les modules compagnons (`gravity-metrics`).
- Tous les fichiers Python `< 800` lignes (`audit_ecosystem.py`).
- Préserver la lecture incrémentale de `transcript.jsonl` (`_CACHE_STATS["bytes_read"]`).

## Critères d'acceptation & Vérifications obligatoires
- [ ] Un sous-agent `invoke_subagent` terminé proprement (`PLANNER_RESPONSE/DONE` sans `tool_calls`, `SUBAGENT_STATE_ALIVE`) passe en `done` et un `coordinator` après clôture du swarm passe en `done`.
- [ ] Les enfants `run_workflow` (`tasks/task-*.log`, `messages/*.json`, `transcript.jsonl`) et descendants `depth >= 2` apparaissent avec `parent_id`, `depth`, `source`, et déclenchent la mise à jour de signature.
- [ ] Sans `session_id` explicite, `_discover_brain_sessions` ne retourne que la session en cours (`len <= 1`).
- [ ] `get_session_detail` conserve `> 30` agents sous budget `450_000` o en allégeant les champs lourds avant troncature.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Fournir la liste exacte des fichiers modifiés/créés, le nombre de lignes des fichiers Python touchés, les tests ajoutés/adaptés et le résultat exact des vérifications.
