# Refonte Dashboard UI/UX, Suivi des Phases & Clôture Auto des Métriques

- **Spec ID :** `SPEC-UX-01`
- **Date :** 2026-11-27
- **Statut :** `archived`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`, `AC-4`, `AC-5`
- **Projets impactés :** `gravity-metrics` | `gravity-architect` | `gravity-workflow` | `gravity`
- **Tasks :**
  - [`2026-11-27-w1-metrics-session-continuity.md`](../tasks/2026-11-27-w1-metrics-session-continuity.md)
  - [`2026-11-27-w1-workflow-capture-policy.md`](../tasks/2026-11-27-w1-workflow-capture-policy.md)
  - [`2026-11-27-w1-architect-auto-close.md`](../tasks/2026-11-27-w1-architect-auto-close.md)
  - [`2026-11-27-w2-metrics-auto-close-and-analytics.md`](../tasks/2026-11-27-w2-metrics-auto-close-and-analytics.md)
  - [`2026-11-27-w2-gravity-live-phases.md`](../tasks/2026-11-27-w2-gravity-live-phases.md)
  - [`2026-11-27-w3-gravity-dashboard-ux-v2.md`](../tasks/2026-11-27-w3-gravity-dashboard-ux-v2.md)

---

## 1. Problème & Critères de succès

Quatre frictions bloquent le pilotage quotidien de l'écosystème Gravity :
1. **Scission de session (`AC-1`) :** invoquer `/gravity` (consultatif) avant `/gravity-architect` ou `/gravity-workflow` ancre `g_pos` à `step=0` dans `resolve_gravity_window`, tandis que `capture_policy` (`SPI-2`) ouvre une fenêtre à `step=K`. Une fois `pop_active_capture` exécuté à l'archivage, le scan `pending_sessions` retombe sur `step=0`, échoue au contrôle `abs(K - 0) <= 2` et crée un doublon `pending` / `history.jsonl`.
2. **Clôture manuelle fragile (`AC-2`) :** en fin de vérification (`gravity-architect` Phase 4), l'archivage `gravity-metrics` repose uniquement sur une instruction prompt.
3. **Suivi des phases absent du cockpit (`AC-3`) :** le dashboard Live et les vues Historique/Pending n'exposent pas le cycle complet en 4 phases (`Conception`, `Planification`, `Production`, `Validation`), et `verif_step` est effacé dès que des docs racine (`ECOSYSTEM.md`, `docs/`, `audits/`) sont édités en Validation.
4. **Métriques orientées coût plutôt que tokens & comparaisons d'audits (`AC-4`, `AC-5`) :** `gravity-metrics` ne calcule pas les **tokens moyens par type** (agent, phase, mode de session) ni le delta entre audits, et l'UI actuelle (`< 150 KiB`) manque de lisibilité moderne (Linear/Vercel/Langfuse) pour comparer les audits.

### Critères mesurables
- **`AC-1` Continuité 0 doublon :** `/gravity` (nu, `status`, `doctor`, `dashboard`, `modules`, `help`, `overview`) n'ancre aucune session ; `/gravity-workflow` déclare `capture_policy` (`SPI-2`) ; `_maybe_auto_start_policy_capture` réutilise la capture active (`overwrite=False`) ; `_is_window_archived` / `find_archived_session` vérifient la plage scellée `[window_start_step..root_last_step_index]`.
- **`AC-2` Clôture automatique hybride :** en fin de Validation propre (`sync_tracking.py --ack-editorial` avec WIP propre), clôture silencieuse *best-effort* de la capture root ; en filet de sécurité, un hook `Stop` dédié (`gravity-metrics/plugin/hooks/stop_auto_record.py`, `"enabled": true`) scelle si `fullyIdle=true`, 0 erreur, et marqueur Validation présent (`--update-sealed` si release suit, jamais `--force`).
- **`AC-3` Suivi 4 phases bout-en-bout :** alignement des 4 phases (`conception`, `planification`, `production`, `validation`) dans `milestone_analyzer.py`, `history.py`, `gravity-architect/scripts/dashboard_provider.py` et `gravity/plugin/dashboard/providers/live_provider.py` (`phases` + `current_phase` en Live et Historique), sans perte de `verif_step` sur docs racine.
- **`AC-4` Analytics tokens & comparateur d'audits :** calcul de `by_agent_type`, `by_phase`, `by_session_mode` et `by_model` avec `count`, `total_tokens`, `useful_tokens`, `avg_tokens`, `avg_useful_tokens`, `cache_hit_rate_pct`, `share_pct`, persistance de `tokens`/`useful_tokens`/`agents` dans `history.jsonl::models`, plus enrichissement des audits (`linked_metrics` avec `primary_models`) et diff A vs B.
- **`AC-5` Refonte UI/UX < 150 KiB :** stepper 4 phases cliquable en `Session Live`, KPIs tokens/moyennes en tête, arbre hiérarchique récursif adaptatif (`parent_id`/`depth`, cartes imbriquées `.tree-children` reliées par rails CSS continus courbes `.tree-branch` sans glyphes ASCII ni suffixes `·N1/N2`, plier/déplier avec compteur `+N` replié, préservation des ancêtres sous filtre phase/recherche) avec **badge modèle utilisé** visible directement sur chaque ligne d'agent (Live & détail Historique), sélecteur **4 axes** (`Par type d'agent`, `Par phase`, `Par type de session`, `Par modèle`), comparateur d'audits A vs B côte à côte (incluant mix modèles), raccourci `/` et alignement `tabular-nums`, en pur DOM (`0` `innerHTML`, `0` `http://`/`https://`, `< 153 600` octets).

---

## 2. Capacités existantes vérifiées (3 contrôles)

1. **ROI / Existant :**
   - `gravity-metrics` possède déjà `SPI-2` (`capture_policy`), `resolve_gravity_window`, `CATEGORY_ORDER` (`pricing.py`), `audits_reader.py` (`_extract_linked_sessions`) et `history.py` (`window_start_step`, `root_last_step_index`).
   - `gravity` possède déjà `live_provider.py`, `live_progress.py`, `metrics_views_js.py` (`_renderComparatorPanel` sessions) et `render_dashboard_html` (`141 539` o / `153 600` o max, `12 061` o de marge).
   - **Maquette validée :** [`dashboard_redesign_mockup.html`](file:///home/user/.gemini/antigravity/brain/da7d5bc8-7ff3-48b6-b646-3aa98c13e10b/dashboard_redesign_mockup.html) (prototypée via `/generative_ui`).
2. **Veille `IMPACT.md` :** compatible `App v2.35.2` / `CLI v1.5.16` (MCP Apps `visibility: ["app"]` 0 token, reprise auto des conversations, recherche HTML).
3. **Standard `repo-standard.md` & fiches `tracking/projects/*.md` :** 100 % Python 3.10+ stdlib, `"python3"` dans `hooks.json`, séparation stricte `audits/agents/` vs `audits/code/`, zéro édition directe sur `../gravity*` hors worktrees, budget HTML `< 150 KiB`, 0 `innerHTML`.

---

## 3. Options & Arbitrage

| Sujet | Option retenue | Alternatives rejetées |
|---|---|---|
| Clôture fin vérif | **Hybride :** `sync_tracking.py --ack-editorial` (WIP propre) + filet `Stop` `stop_auto_record.py` | Hook `Stop` seul (risque de sceller trop tôt) ou CLI seule |
| Continuité `/gravity` | **Exclusion consultatifs + plage scellée :** `/gravity` sans ancre + `capture_policy` sur `workflow` + overlap `[start..end]` | Fenêtre toujours depuis `step=0` (polluerait les sessions avec `/gravity`) |
| Tokens par type | **4 axes commutables + Comparateur Audits :** `agent_type` (défaut), `phase`, `session_mode`, `model` + diff A/B | 1 seul axe ou coût USD prioritaire |
| Budget HTML `< 150 KiB` | **Factorisation/compaction** dans `styles.py` & `metrics_views_js.py` sous `153 600` B | Relèvement du plafond à `200 KiB` |

---

## 4. Architecture retenue

### Flux & frontières (`SPI-1` / `SPI-2` / `SPI-3`)
- **Domaine pur (`gravity-metrics/plugin/metrics/`) :**
  - `prompt_classifier.py` : exclut les commandes `/gravity` consultatives de `is_gravity_session_prompt` ; détecte aussi les commandes de validation/clôture.
  - `transcript_index.py` : exclut les docs atelier/écosystème (`ECOSYSTEM.md`, `ROADMAP.md`, `docs/`, `audits/`, `CHANGELOG.md`) de `has_direct_edit_tool` en Phase 4 afin de préserver `verif_step`.
  - `milestone_analyzer.py` : aligne les 4 phases (`conception`, `planification`, `production`, `validation`), répartit correctement `planner`/`reviewer`/`builder` et `tokens`, et vérifie le chevauchement `[window_start_step..root_last_step_index]` dans `_is_window_archived`.
  - `pricing.py` : étend `classify_agent` pour les sous-agents natifs (`general`, `code_review`, etc.).
  - `history.py` : conserve `tokens` par phase dans `milestones`, stocke un résumé compact `category_tokens` (`{cat: {agents, tokens, useful_tokens}}`) ainsi que `agents`/`tokens`/`useful_tokens` dans `models` pour des moyennes exactes sans relire tous les `reports/*.json`, et applique le même contrôle d'intervalle dans `find_archived_session`.
  - `audits_reader.py` : enrichit chaque audit avec `linked_metrics` (moyenne tokens/session, tokens utiles, cache %, moyenne par `category`, `primary_models`).
- **Ports & Adapteurs :**
  - `gravity-workflow/plugin/config/module.json` : ajoute `capture_policy` (`SPI-2`) pour `/gravity-workflow`.
  - `gravity-metrics/plugin/hooks/pre_invocation_metrics.py` & `stop_auto_record.py` : réutilisation idempotente des captures actives + filet auto-clôture sur `Stop` (timeout court, 0 exception non capturée).
  - `gravity-architect/plugin/scripts/sync_tracking.py` : lors de `--ack-editorial` sans WIP sale dans les dépôts suivis, tente un appel *best-effort* non bloquant à `gravity-metrics` `cli.py archive` / `--update-sealed` si `ANTIGRAVITY_CONVERSATION_ID` ou capture active est présent.
  - `gravity-architect/plugin/scripts/dashboard_provider.py` : expose `cycle_phases` calculé en RO depuis `specs/`, `tasks/`, `delta.md`.
  - `gravity-metrics/plugin/scripts/dashboard_provider.py` : expose `analytics` (`by_agent_type`, `by_phase`, `by_session_mode`, `by_model` avec `avg_tokens` et `avg_useful_tokens`), `audits_comparison_ready` et préserve `milestones` dans `pending_sessions`.
  - `gravity/plugin/dashboard/providers/live_provider.py` & `live_progress.py` : exposent `phases` (4 étapes, statuts, tokens/agents par phase) et `current_phase` dans `live`.
  - `gravity/plugin/mcp/ui/*.py` : refonte UI/UX v2 compactée sous `< 150 KiB`, arbre récursif imbriqué avec rails CSS courbes (ancêtres conservés sous filtre, sans glyphes ASCII) + badge modèle sur chaque agent + 4 axes analytiques, 0 `innerHTML`, 0 URL externe.

---

## 5. Impacts & Invariants vérifiés
- Contrôlé contre [`tracking/projects/gravity.md`](../tracking/projects/gravity.md), [`tracking/projects/gravity-metrics.md`](../tracking/projects/gravity-metrics.md), [`tracking/projects/gravity-architect.md`](../tracking/projects/gravity-architect.md), [`tracking/projects/gravity-workflow.md`](../tracking/projects/gravity-workflow.md) et [`templates/repo-standard.md`](../templates/repo-standard.md).
- Séparation stricte préservée : `audits/agents/` (`gravity-metrics`) vs `audits/code/` (`gravity-architect`).
- 100 % stdlib Python 3.10+, `"python3"` dans `hooks.json`, `MCP_HTML_MAX_BYTES = 150 * 1024` inchangé.

---

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-UX-01` | `1` | `gravity-metrics` | [`2026-11-27-w1-metrics-session-continuity.md`](../tasks/2026-11-27-w1-metrics-session-continuity.md) | Continuité `/gravity`, 4 phases alignées & `history.jsonl` |
| `TASK-UX-02` | `1` | `gravity-workflow` | [`2026-11-27-w1-workflow-capture-policy.md`](../tasks/2026-11-27-w1-workflow-capture-policy.md) | Déclarer `capture_policy` (`SPI-2`) dans `module.json` |
| `TASK-UX-03` | `1` | `gravity-architect` | [`2026-11-27-w1-architect-auto-close.md`](../tasks/2026-11-27-w1-architect-auto-close.md) | Clôture auto fin Validation (`sync_tracking`) & état 4 phases RO |
| `TASK-UX-04` | `2` | `gravity-metrics` | [`2026-11-27-w2-metrics-auto-close-and-analytics.md`](../tasks/2026-11-27-w2-metrics-auto-close-and-analytics.md) | Hook `Stop` filet + moyennes tokens par type + audits comparables |
| `TASK-UX-05` | `2` | `gravity` | [`2026-11-27-w2-gravity-live-phases.md`](../tasks/2026-11-27-w2-gravity-live-phases.md) | Exposition des 4 phases et progression dans `live_provider` |
| `TASK-UX-06` | `3` | `gravity` | [`2026-11-27-w3-gravity-dashboard-ux-v2.md`](../tasks/2026-11-27-w3-gravity-dashboard-ux-v2.md) | Refonte UI/UX Cockpit (`< 150 KiB`, stepper, 3 axes, diff audits) |
