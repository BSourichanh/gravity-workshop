# Capture de durée active des agents et sessions

- **Spec ID :** `SPEC-MET-07`
- **Date :** 2026-12-01
- **Statut :** `done`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`, `AC-4`
- **Projets impactés :** `gravity-metrics` | `gravity`
- **Tasks :**
  - [`2026-12-01-w1-metrics-active-agent-duration.md`](../../tasks/archive/2026-12-01-w1-metrics-active-agent-duration.md) (`TASK-MET-04`, Vague 1)
  - [`2026-12-01-w1-gravity-live-active-duration.md`](../../tasks/archive/2026-12-01-w1-gravity-live-active-duration.md) (`TASK-MET-05`, Vague 1)
  - [`2026-12-01-w2-gravity-ui-active-duration.md`](../../tasks/archive/2026-12-01-w2-gravity-ui-active-duration.md) (`TASK-MET-06`, Vague 2)

---

## 1. Problème & Critères de succès

Mesuré sur une session réelle (`ba97a7b3`, 350 steps), le temps mural brut (`t1 - t0` = `231,8 min`) inclut les pauses humaines (`59 min`, `23 min`) et le sommeil du coordinateur en attente de sous-agents (`builder-ux13` `827s`, `builder-ux14` `299s`). Par ailleurs, les différentes surfaces sont incohérentes : Live calcule `t1 - t0` mural par agent, les phases racine plafonnent déjà à `120s`, la projection archive priorise `lifespan_s` avant `active_s`, et l'inspecteur Metrics priorise `active_s`.

- **AC-1 (`active_s` agent pur) :** Chaque agent calcule une durée active (`active_s`, cap `120.0s` par écart actif) en excluant l'écart précédant un `USER_INPUT` (attente humaine) et un `SYSTEM_MESSAGE` hors tâche propre (`sender=system` ou réveil sous-agent `sender=<uuid>`), tout en conservant les fins de tâches background propres (`sender=.../task-*` ou `Task id "..."`). `lifespan_s` et `idle_gap_s` restent exposés en JSON. La même règle s'applique aux phases racine (`live_phases.py`).
- **AC-2 (`active_s` session & parallélisme) :** La durée active de session est calculée par **union fusionnée** des intervalles actifs de tous les agents (`active_s <= wall_clock_s`, zéro double-comptage en parallèle). `sum_agent_active_s` reste exposé et `parallelism_factor = round(sum_agent_active_s / active_s, 2)` (`>= 1.0` si `active_s > 0`, sinon `1.0`). `wall_clock_s` est conservé en JSON et dans `history.jsonl`.
- **AC-3 (Rétrocompatibilité & UX) :** Les archives existantes sans `active_s` basculent automatiquement sur `wall_clock_s` / `lifespan_s` (zéro migration destructive). L'UI et les rapports Markdown affichent la durée active en principal et le temps mural en secondaire discret (tooltip mini-Gantt, inspecteurs agent Live/Metrics, rapports Markdown) lorsque l'écart est significatif (`>= 5s`).
- **AC-4 (Invariants & budgets) :** Zéro modification de `gravity_shared/`, 100 % Python 3.10+ stdlib, tout fichier `.py < 800 L` (`dashboard_provider.py <= 798 L` et `live_progress.py <= 798 L`), bundle HTML `gravity <= 135 000 B`, `validate.py --strict`, `agy plugin validate ./plugin` et `unittest` 100 % PASS.

---

## 2. Capacités existantes vérifiées

- `gravity-metrics/plugin/metrics/transcript_index.py` : calcule déjà `active_s`, `idle_gap_s` et `max_gap_s` avec un plafond `active_gap_cap_s = 120.0`, mais inclut encore les écarts avant `USER_INPUT` et `SYSTEM_MESSAGE` (`56,5 min` vs `27,6 min` pur sur `ba97a7b3`).
- `gravity-metrics/plugin/metrics/collector.py` : calcule déjà `sum_agent_active_s`, mais calcule `parallelism_factor` et les durées principales sur `wall_clock_s` / `sum_lifespans`, tandis que `history.py` n'enregistre que `wall_clock_s`.
- `gravity/plugin/dashboard/providers/live_phases.py` : plafonne déjà `duration_s` des phases racine à `MAX_PHASE_STEP_DELTA_S = 120.0`, mais sans filtrer les `USER_INPUT` / `SYSTEM_MESSAGE`.
- `gravity/plugin/mcp/ui/metrics_views_js.py` : lit déjà `_pick(ag.active_s, ag.lifespan_s, ag.duration_s)` dans l'inspecteur session, alors que `charts_js.py` et `live_views_js.py` lisent `duration_s` en premier.
- Veille Antigravity ([`IMPACT.md`](../tracking/antigravity/IMPACT.md)) : `CLI v1.5.16` attribue les réveils `/swarm` à `sender="system"` et sépare déjà temps de réflexion et temps outil.

---

## 3. Options & Arbitrage

| Axe | Option retenue | Option rejetée | Raison |
|---|---|---|---|
| **Périmètre** | **`gravity` + `gravity-metrics`** (sans `gravity_shared/`) | Live seul / SSOT partagé | Cohérence Live + Archives + `history.jsonl` sans churn sur `gravity-architect` / `gravity-workflow`. |
| **Règle active** | **Actif pur agent** (exclut `USER_INPUT` + `SYSTEM_MESSAGE` hors `/task-*`, cap `120s`) | Cap `120s` uniforme | Évite de compter l'attente humaine ou le sommeil du coordinateur pendant le travail des sous-agents. |
| **Session multi-agents** | **Union d'intervalles actifs** (`session_active_s <= wall_clock_s`) | Somme cumulée ou `max(active_s)` | Mesure le vrai temps actif mural sans double-comptage ni sous-estimation quand les subagents travaillent seuls. |
| **UI & Rétrocompat** | **Actif principal + mural secondaire discret** + repli legacy | Actif seul ou double libellé KPI | Préserve le budget HTML (`<= 135 000 B`) et évite toute perte de contexte ou migration de `history.jsonl`. |

---

## 4. Architecture retenue

### Contrat `is_active_step_gap(step_type: str, content: Any) -> bool`
- Retourne `False` si `step_type == "USER_INPUT"` (écart = attente humaine).
- Si `step_type == "SYSTEM_MESSAGE"` : retourne `True` uniquement si le contenu identifie une tâche background propre de l'agent (`re.search(r"\bsender=[^\s]+/task-\d+\b", text)` ou `'Task id "' in text`), sinon `False` (exclut `sender=system` et les messages de réveil `sender=<uuid>`).
- Retourne `True` pour tout autre type (`PLANNER_RESPONSE`, `GENERIC`, `CHECKPOINT`, etc.).

### Intervalles actifs & union multi-agents (`O(1)` par ligne)
- À chaque transition temporelle valide `(t_prev, t_cur)` avec `d = (t_cur - t_prev) > 0` où `is_active_step_gap(...)` est vrai : `eff = min(d, 120.0)` et l'intervalle actif est ancré en fin d'étape `[t_cur - eff, t_cur]` (pour ne pas placer une activité plafonnée au début d'une longue veille).
- Fusion incrémentale en place (`append_active_interval(intervals, start_ep, end_ep)`): la liste reste triée et fusionnée en `O(pauses)` mémoire.
- Session : `merge_active_intervals(lists)` + `intervals_duration_s(merged)` produit `active_s` (`<= wall_clock_s`).
- Frontières :
  - `collector.py` filtre déjà tout attribut préfixé `_` avant sérialisation (`ag_out = {k: v for k, v in ag.items() if not k.startswith("_")}`), permettant de transporter `_active_intervals` depuis `transcript_index.py` sans polluer les rapports JSON.
  - `live_provider.py` collecte les `acc["active_intervals"]` via closure autour de `build_entry_fn` sans modifier la signature de `discover_live_tree` dans `live_progress.py` (`792 L`).

---

## 5. Impacts & Invariants vérifiés

- Contrôle effectué contre [`gravity.md`](../tracking/projects/gravity.md), [`gravity-metrics.md`](../tracking/projects/gravity-metrics.md), [`IMPACT.md`](../tracking/antigravity/IMPACT.md) et [`repo-standard.md`](../templates/repo-standard.md).
- **Budgets critiques :** `gravity-metrics/plugin/scripts/dashboard_provider.py` (`792 L -> <= 798 L`), `gravity/plugin/dashboard/providers/live_progress.py` (`792 L -> <= 798 L`), `render_dashboard_html()` (`134 788 B -> <= 135 000 B`).
- **Zéro impact :** `gravity/shared/gravity_shared/`, `gravity-architect`, `gravity-workflow`.

---

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-MET-04` | `1` | `gravity-metrics` | [`2026-12-01-w1-metrics-active-agent-duration.md`](../../tasks/archive/2026-12-01-w1-metrics-active-agent-duration.md) | Actif pur, union d'intervalles session, `history.jsonl`, rapports MD & agrégats projets |
| `TASK-MET-05` | `1` | `gravity` | [`2026-12-01-w1-gravity-live-active-duration.md`](../../tasks/archive/2026-12-01-w1-gravity-live-active-duration.md) | Actif pur Live & phases racine, union d'intervalles session et projection archive |
| `TASK-MET-06` | `2` | `gravity` | [`2026-12-01-w2-gravity-ui-active-duration.md`](../../tasks/archive/2026-12-01-w2-gravity-ui-active-duration.md) | UI Live/Metrics (actif principal, mural discret, fallback legacy, budget HTML `<= 135 ko`) |
