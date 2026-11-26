# Suivi complet des sous-agents dans le dashboard Gravity

- **Date :** 2026-11-25
- **Statut :** `done`
- **Projets impactés :** `gravity`
- **Tasks :**
  - [`2026-11-25-w1-gravity-live-subagents-backend.md`](../../tasks/archive/2026-11-25-w1-gravity-live-subagents-backend.md)
  - [`2026-11-25-w2-gravity-ui-subagents-complete.md`](../../tasks/archive/2026-11-25-w2-gravity-ui-subagents-complete.md)

---

## 1. Problème & Critères de succès
Dans le suivi récent (`metrics-sessions-hygiene` et sessions antérieures), le dashboard `open_gravity_dashboard` affiche un suivi incomplet et trompeur des sous-agents :
1. **Faux statuts Live (`En direct`) :** seuls les workers `/swarm` tués par `swarm kill` (`SUBAGENT_STATE_KILLED`) passent en `Terminés` (ex. 3 sur 5 dans `metrics-sessions-hygiene`). Les sous-agents natifs `invoke_subagent` restent figés en `Actifs` car Antigravity conserve `SUBAGENT_STATE_ALIVE` après fin propre (`PLANNER_RESPONSE/DONE` sans `tool_calls`), et le `coordinator` reste en `En attente` après clôture du swarm ou archivage.
2. **Sous-agents invisibles (`En direct`) :** les enfants `run_workflow` sont exclus des sessions racines mais jamais rattachés aux agents Live ; aucun parcours récursif (`depth >= 2`) n'est effectué ; les signatures incrémentales ignorent `messages/*.json` et les descendants ; les agents en erreur sont mélangés dans `Actifs`.
3. **Sélecteur de session trop large (`En direct`) :** affiche plusieurs sessions anciennes/archivées au lieu de cibler uniquement la session en cours.
4. **Troncature & décalage schéma (`Métriques` → Détail Session) :** `metrics_views_js.py` coupe les agents à `agents.slice(0, 30)`, lit `ag.model` (absent, au lieu de `by_model`) et `ag.tool_calls` (absent, au lieu de `tool_calls_total`, affichant toujours `Outils : 0`), et ne mappe pas `orchestration`/`discovery`/`build`/`verification`.

**Critères de succès mesurables :**
- `En direct` cible uniquement la session en cours (`len(sessions) <= 1` hors sélection explicite `session_id`).
- 100 % des agents (`root`, `swarm`, `subagent`, `workflow`, `depth >= 1`) sont découverts récursivement, classés avec précision dans 4 groupes distincts (`Actifs`, `En attente`, `Erreurs`, `Terminés`), sans troncature des `Terminés`.
- Chaque carte agent expose source, filiation (`parent -> enfant`, profondeur `N<depth>`), appels `LLM`/`Outils`, durée et erreurs.
- Le tiroir Détail Session (`Métriques`) affiche jusqu'à `200` agents sans troncature à `30`, avec modèle réel (`by_model`), total d'outils (`tool_calls_total`), rôle traduit, source, filiation, durée, coût et anomalies.
- 0 régression `validate.py --strict`, `agy plugin validate ./plugin --strict`, tests unitaires/JS DOM verts, bundle HTML `< 150 KiB` (plafond strict `200 KiB`), 0 dépendance vers `gravity-metrics`.

---

## 2. Capacités existantes vérifiées
- `../gravity/plugin/dashboard/providers/live_provider.py` implémente déjà la lecture incrémentale de `transcript.jsonl` (suivi `_CACHE_STATS["bytes_read"]`), `subagents/*.json` et `swarm/members.json`.
- `../gravity/plugin/dashboard/providers/metrics_provider.py` lit déjà `reports/<slug>.json` avec `MAX_AGENTS_IN_DETAIL = 200` et protège le budget MCP `450_000` o.
- `../gravity/plugin/mcp/ui/charts_js.py`, `live_views_js.py`, `metrics_views_js.py` utilisent déjà un rendu 100 % DOM pur (`el()`, `clearNode()`, zéro `innerHTML`).

---

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A. Extraction helper SRP `live_tree.py` + correction `live_provider.py`, `metrics_provider.py` et UI Live/Métriques (`charts_js.py` partagé)** | 0 import `gravity-metrics`, respecte seuil SRP `< 800 L`, corrige Live + Détail Métriques en 2 vagues propres, factorise les badges UI | Nécessite mise à jour des tests d'anciennes hypothèses (`MAX_FALLBACK_ROOTS`, seuil HTML test `130 -> 150 KiB`) | **Retenue** |
| B. Importer `collector.py` depuis `gravity-metrics` | Réutilise directement `discover_agent_tree` | Viole l'invariant Core (`0` dépendance codée en dur vers les modules compagnons) | Rejetée |
| C. Limiter au seul onglet `En direct` | Lot plus petit | Laisse `agents.slice(0, 30)` et `Outils : 0` cassés dans le dernier suivi `Métriques` | Rejetée |

---

## 4. Architecture retenue
1. **Arbre & Terminaison autonomes (`plugin/dashboard/providers/live_tree.py`, stdlib pur) :**
   - **Terminaison & erreur :** suivi de `last_non_sys_type`, `last_non_sys_status`, `last_non_sys_shell_nonzero` (`^Command exited with code (-?\d+)\b` hors corps `Command output:`/`Showing lines `), `last_planner_status`, `last_planner_terminal_tool` (`finish`, `post_message`, `swarm_wait`, `send_message`), `trailing_after_planner_all_clean_generic`.
   - **Statut dérivé :**
     - `SUBAGENT_STATE_ALIVE` n'implique plus `active` si `clean_termination` est vrai (sans `RUNNING` ni enfant actif) → `done`.
     - `coordinator` `/swarm` → `done` si session archivée ou tous workers terminés/tués et `clean_termination` vrai.
     - Erreur terminale → `error` (distinct de `active`).
     - Session archivée hors erreur → `done`.
   - **Découverte BFS récursive (`depth >= 2`, anti-cycle `seen_cids`) :** fusionne `swarm/members.json`, `subagents/*.json` et `run_workflow` (`tasks/task-*.log`, `messages/*.json` hors `read.json`, lignes `[agent:...]` collectées incrémentalement depuis `transcript.jsonl` sans relecture disque). Expose `parent_id`, `parent_name`, `depth`, `source` (`root`|`swarm`|`subagent`|`workflow`), `spawn_step`, `clean_termination`, `error_steps`, `children_count`.
2. **Sélecteur session en cours & Signature (`plugin/dashboard/providers/live_provider.py`) :**
   - `_discover_brain_sessions` : si `explicit_cid` fourni, retourne `[explicit_cid]` ; sinon retourne au plus `1` session : la racine non archivée la plus récente dans `active_captures`, sinon la racine non archivée fraîche `< 6 h` la plus récente, sinon `[]` (suppression du repli multi-sessions archivées).
   - Exclusion récursive des descendants (`run_workflow` + `subagents` `depth >= 1`) des sessions racines ; `sig_parts` inclut `messages/*.json` et les transcripts de tous les descendants BFS.
3. **Budget Détail Session (`plugin/dashboard/providers/metrics_provider.py`) :**
   - Avant de couper `agents[:20]` si payload `>= 450_000` o, alléger d'abord les champs verbeux par agent (`tool_calls_by_name`, `cost_usd_projection`, `error_reasons`, `transcript_path`, `step_latencies_ms`) pour préserver l'intégralité des agents (jusqu'à `200`).
4. **UI Live & Détail Métriques (`charts_js.py`, `live_views_js.py`, `metrics_views_js.py`, `styles.py`) :**
   - `charts_js.py` : helpers partagés pour badges `source` (`Racine`/`Swarm`/`Subagent`/`Workflow`), badge statut (`Actif`/`En attente`/`Erreur`/`Terminé`/`Interrompu`), libellé filiation (`↳ parent · N<depth>`) et résolution modèle/outils (`ag.model || primaryByModel(ag.by_model)`, `ag.tool_calls_total ?? ag.tool_calls`).
   - `live_views_js.py` : 4 groupes (`Actifs`, `En attente`, `Erreurs`, `Terminés`) ; liste complète des `Terminés` sans coupe (repliable si > 6 items, dépliable en 1 clic), cartes avec source, filiation, LLM/Outils, durée, erreurs.
   - `metrics_views_js.py` : supprimer `agents.slice(0, 30)`, compléter `ROLE_LABELS_FR`, afficher source, filiation, durée, anomalies et coût secondaire.
   - `tests/test_ui_live_and_charts.py` : ajuster le seuil souple HTML de `130 * 1024` à `150 * 1024` (plafond strict `validate.py` inchangé à `200 * 1024`).

---

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/gravity.md`](../../tracking/projects/gravity.md) :
  - Branche **`dev`**, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF.
  - Zéro dépendance codée en dur vers `gravity-metrics`.
  - Respect seuils `audit_ecosystem.py` (`< 800 L` par fichier Python grâce à `live_tree.py`).
  - `validate.py --strict` : `MCP_HTML_MAX_BYTES = 200 * 1024`, `MCP_TRAJECTORY_MAX_BYTES = 450_000`, 0 `innerHTML`/`http(s)://`/`window.confirm|alert|prompt`.

---

## 6. Découpage en tasks (vagues)
1. [`2026-11-25-w1-gravity-live-subagents-backend.md`](../../tasks/archive/2026-11-25-w1-gravity-live-subagents-backend.md) — *Vague 1 (`gravity`) — Arbre récursif, statuts de terminaison, session courante uniquement et allègement budget détail Métriques.*
2. [`2026-11-25-w2-gravity-ui-subagents-complete.md`](../../tasks/archive/2026-11-25-w2-gravity-ui-subagents-complete.md) — *Vague 2 (`gravity`) — Groupes/cartes complets Live (`En direct`) et correction schéma/troncature Détail Session (`Métriques`).*
