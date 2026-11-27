# Fiabilisation & UX de la Sélection de Sessions Dashboard (`Live` & `Historique`)

- **Spec ID :** `SPEC-UX-02`
- **Date :** 2026-11-27
- **Statut :** `archived`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`, `AC-4`, `AC-5`
- **Projets impactés :** `gravity-metrics` | `gravity`
- **Tasks :**
  - [`2026-11-27-w1-metrics-session-index-and-resolution.md`](../tasks/2026-11-27-w1-metrics-session-index-and-resolution.md)
  - [`2026-11-27-w2-gravity-live-session-selection.md`](../tasks/2026-11-27-w2-gravity-live-session-selection.md)
  - [`2026-11-27-w3-gravity-dashboard-session-ux.md`](../tasks/2026-11-27-w3-gravity-dashboard-session-ux.md)

---

## 1. Problème & Critères de succès

La sélection d'une session (en particulier d'une **ancienne session** archivée ou inactive) sur le dashboard MCP App `gravity` souffre de plusieurs défauts bloquants :

1. **Effondrement du sélecteur Live (`AC-2`) :** dès que l'utilisateur sélectionne une session dans `#g-live-session`, `live_provider.py::_discover_brain_sessions` court-circuite la découverte avec `explicit_cid` et ne retourne que `[match]` (1 seule entrée, ou `[]` si `brain/<cid>` est absent). Toutes les autres sessions disparaissent de la liste déroulante et l'utilisateur reste piégé sans retour vers la session courante.
2. **Exclusion des sessions archivées / > 6 h & coût SPI-1 (`AC-1`, `AC-2`) :** sans `explicit_cid`, `_discover_brain_sessions` ignore toutes les sessions archivées et celles > 6 h (`LIVE_RECENT_WINDOW_S`). De plus, `_load_archived_status_ro` déclenche un appel SPI-1 lourd `view="metrics"` (`limit=100`, ordre inversé) à chaque poll de 2 s, ratant les sessions au-delà de 100 et classant mal les conversations multi-fenêtres ou `archived_at`.
3. **État Live mensonger & contamination sur ancienne session (`AC-2`, `AC-3`) :** une session archivée sélectionnée en Live perd son label et `captured` (`pop_active_capture`), affiche `Non enregistrée` + `Enregistrer`, garde le point vert actif et poll toutes les 2 s, reçoit le `wf_state` du workspace courant et voit `agents[0].phase` écrasé en `"validation"`. Si `brain/<cid>` est purgé, la vue échoue au lieu de basculer en repli lecture seule.
4. **Bugs Historique & passerelle absente (`AC-1`, `AC-4`, `AC-5`) :** `openSessionDetail` ne réinitialise pas `state.sessionDetail` (tiroir latéral stale en cas d'erreur), `update-meta` recharge l'ancien `detail_slug` (404 après renommage), `_resolve_target_record` et `resolve_session_index` parcourent en sens inverse de la liste (`reversed`), `project`/`q` ignorent `pending_sessions`/`ignored_sessions`, la troncature à `limit=100` est silencieuse, le `<select>` Live se referme au refresh DOM toutes les 2 s, et il n'existe ni libellé lisible (`label · projet · date`) ni passerelle Historique → Cockpit Session.

### Critères mesurables
- **`AC-1` Index léger `live-meta` & résolution Historique (`gravity-metrics`) :** `get_live_meta_view` expose un index léger `recorded_by_cid` + `recent_archived` issu de `history.jsonl` (max timestamp en multi-fenêtres, `_stat_token(history_path)` dans la signature) ; `_resolve_target_record` / `resolve_session_index` résolvent du plus récent au plus ancien ; `update_session_metadata` renvoie un `detail_slug` à jour ; `run_action("update")` propage `label`/`detail_slug` ; `get_metrics_view` filtre aussi `pending_sessions` et `ignored_sessions` selon `project` et `q` ; `get_session_detail_view` signale `source` / `summary_only` en repli `history_fallback`.
- **`AC-2` Sélecteur Live complet & fiable (`gravity`) :** `_discover_brain_sessions` conserve la liste complète des sessions éligibles (catégories `active`, `recent`, `archived` récentes) même quand `session_id` est fourni, consomme uniquement `live-meta` (0 sous-processus `view="metrics"` au poll 2 s), isole `wf_state` hors session active courante, préserve la phase d'origine des agents sur session archivée et expose `archived`, `recorded`, `detail_slug`, `is_live`, `archive_only`, `category` sur `selected_session`.
- **`AC-3` Fallback SPI-1 sur session purgée (`gravity`) :** si `brain/<cid>` n'existe plus mais que la session est présente dans `live-meta` (ou résoluble via `session-detail`), `live_provider.py` interroge `invoke_dashboard_provider("metrics", view="session-detail", ...)` en RO et projette via `live_progress.py` une vue Live cohérente marquée `archive_only: True` (sans crash ni masquage des autres sessions).
- **`AC-4` UI Live non destructive & lisible (`gravity`) :** `#g-live-session` regroupe par `<optgroup>` (`Actives`, `Récentes`, `Archivées récentes`), affiche `<label> · <projet> · <date/relatif>`, propose un bouton « Session courante » quand une session est épinglée, ne se détruit pas si la liste ou le focus du `<select>` est actif, affiche le statut `Archivée` / `Archive seule — transcript purgé` + `live-dot idle` + action `Mettre à jour`, et met en pause le polling 2 s sur les sessions archivées/purgées.
- **`AC-5` Historique fiable, paginé & passerelle Cockpit (`gravity`) :** `openSessionDetail` vide `state.sessionDetail` avant chargement ; `dispatchMetricsCliAction` met à jour `state.sessionTarget` après `update-meta` ; cartes et tiroir Historique offrent un bouton « Ouvrir cockpit » ouvrant l'onglet Live sur la session ; l'Historique affiche `X / Y`, un bouton « Charger plus » (`limit` jusqu'à `500`) et une bannière si `truncated`, tout en maintenant le bundle HTML **strictement `< 153 600` octets (`150 KiB`)**, `0` `innerHTML`, `0` URL externe.

---

## 2. Capacités existantes vérifiées (3 contrôles)

1. **ROI / Existant :**
   - `gravity-metrics` expose déjà `SPI-1` (`dashboard_provider.py` : vues `metrics`, `session-detail`, `live-meta`), `history.py`, `store.py`, et le budget `450_000 B`.
   - `gravity` possède déjà `live_provider.py` (`725 L`), `live_progress.py` (`768 L`), `api.py` (`472 L`) et les modules UI (`148 708 B` / `153 600 B`, marge `4 892 B`, avec `views_js.py` encore indenté à `24 283 B` offrant ~5–6 KiB de marge récupérable par compaction).
2. **Veille `IMPACT.md` :** compatible `App v2.35.2` / `CLI v1.5.16` (outils `visibility: ["app"]` 0 token, panels latéraux MCP App).
3. **Standard `repo-standard.md` & fiches `tracking/projects/*.md` :** 100 % Python 3.10+ stdlib, `"python3"`, strict `< 800 L` par module provider, zéro édition directe sur `../gravity*` hors worktrees, budget HTML `< 150 KiB`, 0 `innerHTML`.

---

## 3. Options & Arbitrage

| Sujet | Option retenue | Alternatives rejetées |
|---|---|---|
| Périmètre correctif | **Complet (Live + Historique + `live-meta` SPI-1)** | Correctifs Live seuls (laisserait slide-over stale et 404 renommage) |
| UX sélection | **`<optgroup>` dans Live + anti-fermeture + passerelle « Ouvrir cockpit » + pagination `X / Y`** | Refonte header global (coût élevé sous budget `< 150 KiB`) |
| Session `brain/` purgée | **Fallback RO SPI-1 (`session-detail`) + bandeau « Archive seule — transcript purgé »** | Refus d'ouverture en Live (perte du cockpit unifié pour vieilles archives) |
| Budget HTML `< 150 KiB` | **Compaction ciblée de `views_js.py`** (~5–6 KiB récupérés) | Relèvement du plafond `150 KiB` |

---

## 4. Architecture retenue

- **Domaine pur (`gravity-metrics/plugin/metrics/history.py`, `gravity/plugin/dashboard/providers/live_progress.py`) :**
  - `history.py` fournit l'indexation légère par `conversation_id` (`build_recorded_index`, max `max(ended_at, archived_at)` en multi-fenêtres) et la résolution `resolve_session_index` alignée sur l'ordre d'affichage récent-d'abord.
  - `live_progress.py` projette une structure Live lecture seule à partir d'un payload `session-detail` (`archive_only=True`) et conserve la phase réelle des agents sur session archivée.
- **Ports & Adapteurs (`SPI-1` rétrocompatible) :**
  - `gravity-metrics/plugin/scripts/dashboard_provider.py` (`< 800 L`) enrichit `get_live_meta_view` (`recorded_by_cid`, `recent_archived`, `_stat_token(history_path)`), filtre `pending_sessions`/`ignored_sessions` dans `get_metrics_view`, expose `source`/`summary_only` dans `get_session_detail_view` et cible la bonne fenêtre sur `update`.
  - `gravity/plugin/dashboard/providers/live_provider.py` supprime l'appel `view="metrics"`, préserve la liste complète `sessions` (3 catégories) même avec `session_id`, isole `wf_state` aux sessions actives/courantes, et orchestre le repli SPI-1 `session-detail` si `brain/<cid>` manque.
  - `gravity/plugin/mcp/ui/*.py` applique la compaction `views_js.py`, la mise à jour non destructive du sélecteur Live, l'auto-pause sur archive, le nettoyage d'état slide-over et la pagination Historique sous `153 600` octets.

---

## 5. Impacts & Invariants vérifiés

- Contrôlé contre [`tracking/projects/gravity.md`](../tracking/projects/gravity.md), [`tracking/projects/gravity-metrics.md`](../tracking/projects/gravity-metrics.md) et [`templates/repo-standard.md`](../templates/repo-standard.md).
- 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, `MAX_TRAJECTORY_BYTES = 450_000`, `MCP_HTML_MAX_BYTES = 153_600`, `0` `innerHTML`, `0` URL externe, séparation RO `audits/agents/` préservée.

---

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-UX-07` | `1` | `gravity-metrics` | [`2026-11-27-w1-metrics-session-index-and-resolution.md`](../tasks/2026-11-27-w1-metrics-session-index-and-resolution.md) | Index léger `live-meta`, résolution récent-d'abord & filtres Historique |
| `TASK-UX-08` | `2` | `gravity` | [`2026-11-27-w2-gravity-live-session-selection.md`](../tasks/2026-11-27-w2-gravity-live-session-selection.md) | Sélection Live multi-catégories, isolement `wf_state` & fallback SPI-1 |
| `TASK-UX-09` | `3` | `gravity` | [`2026-11-27-w3-gravity-dashboard-session-ux.md`](../tasks/2026-11-27-w3-gravity-dashboard-session-ux.md) | UX `<optgroup>`, anti-fermeture, slide-over fiable, pagination & passerelle |
