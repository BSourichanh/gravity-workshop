# Fiabilisation de la capture de session & suivi 4 phases Live

- **Spec ID :** `SPEC-UX-03`
- **Date :** 2026-11-30
- **Statut :** `done`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`, `AC-4`, `AC-5`, `AC-6`, `AC-7`
- **Projets impactés :** `gravity` | `gravity-metrics` | `gravity-architect`
- **Tasks :**
  - [`2026-11-30-w1-gravity-live-window-and-phases.md`](../../tasks/archive/2026-11-30-w1-gravity-live-window-and-phases.md) (`TASK-UX-10`)
  - [`2026-11-30-w1-metrics-capture-pending-and-phases.md`](../../tasks/archive/2026-11-30-w1-metrics-capture-pending-and-phases.md) (`TASK-UX-11`)
  - [`2026-11-30-w1-architect-safe-auto-close.md`](../../tasks/archive/2026-11-30-w1-architect-safe-auto-close.md) (`TASK-UX-12`)

---

## 1. Problème & Critères de succès

Lors d'une session `/gravity-architect` lancée dans une conversation existante ou démarrant en Conception lecture seule, le suivi dashboard et la capture `gravity-metrics` présentent 4 défauts conjugués :
1. **Fenêtre `start_step` ignorée en Live (`gravity`) :** `live_provider.py` lit le transcript racine depuis le début (`step 0`) et inclut les anciens workers Swarm dans `discover_live_tree`, si bien qu'une nouvelle capture démarre visuellement en `Validation` avec d'anciens agents et un `detail_slug` archivé antérieur.
2. **Détection & ventilation 4 phases imprécises (`gravity`) :** `/gravity-architect <instruction libre>` et `exit_plan_mode` ne sont pas reconnus comme Conception/Planification, un diagnostic (`validate.py`, `unittest`) fait basculer directement en `validation`, et `resolve_session_phases` attribue 100 % des tokens et durées du coordinateur (`root`) à la seule `current_phase` (laissant Conception et Planification à `0`).
3. **Capture `architect_auto` invisible en Conception RO & provenance absente (`gravity-metrics`) :** `list_pending_sessions` filtre `source == "architect_auto"` comme bruit tant qu'il n'y a ni subagent ni écriture, `pre_invocation_metrics.py` n'alimente pas `session_meta.json` (`SessionStart` étant désactivé), et `first_plan_step` ignore `tasks/`, `waves.py` et `exit_plan_mode`.
4. **Auto-clôture cross-projet destructrice lors des tests (`gravity-architect`) :** `sync_tracking.py::_resolve_metrics_cid` utilise un repli singleton cross-projet (`len(valid) == 1`) permettant à un run `sync_tracking.run_sync(..., ack_editorial=True)` sur un répertoire temporaire (`tmp70h9mjpb`) de clôturer prématurément la vraie session active, tandis que `_is_cid_sealed` cherche `history.jsonl` à la racine au lieu de `data/history.jsonl`.

### Critères d'acceptation vérifiables (`AC-1`..`AC-7`)
- **`AC-1` (`gravity`) :** Respect strict de `start_step` (`active_captures.json`) dans `live_provider.py`, filtrage des enfants antérieurs (`spawnStepIndex` / timestamp) dans `discover_live_tree`, invalidation de signature sur `start_step`, et isolement complet de `detail_slug`, `recorded`, `swarm_title` et `goal_title` vis-à-vis d'une session archivée précédente sur la même conversation.
- **`AC-2` (`gravity`) :** Détection fiable de Conception (`/gravity-architect <instruction libre>`, `/gravity-workflow <instruction>`, `/grill-me`, `ask_question`, `specs/`) et Planification (`exit_plan_mode`, `update_steps`, `tasks/`, `waves.py`, `/plan`), avec garde-fou anti-saut Validation (`validate.py`/`unittest`/éditions docs ne basculent en `validation` qu'après `production` atteinte, sauf `--ack-editorial`).
- **`AC-3` (`gravity`) :** Ventilation incrémentale par step des `tokens`, `useful_tokens`, `duration_s` et `agents` du coordinateur (`root`) sur les 4 phases via un module pur `plugin/dashboard/providers/live_phases.py` (`< 220 L`, gardant `live_provider.py` et `live_progress.py` `< 800 L`), préservant l'invariant `sum(useful_tokens) == summary.useful_tokens` et la rétrocompatibilité des appels sans `root_phase_metrics`.
- **`AC-4` (`gravity-metrics`) :** Visibilité immédiate dans `list_pending_sessions` de toute capture active (`cap_entry is not None`, dont `architect_auto` et `workflow_auto`) dès `llm_calls >= 1`, y compris en Conception lecture seule.
- **`AC-5` (`gravity-metrics`) :** Alimentation de `session_meta.json` (`record_session_meta`) dès le démarrage de capture dans `pre_invocation_metrics.py` (`_maybe_auto_start_policy_capture` et `action == "start"`), préservant `cwd`/`project` et la classification `workspace_kind == "atelier"` même avec `SessionStart` désactivé.
- **`AC-6` (`gravity-metrics`) :** Enrichissement des signaux `Planification` dans `transcript_index.py` (`has_plan_signal` sur `exit_plan_mode`, `tasks/`, `waves.py`) et `milestone_analyzer.py` (priorité aux ancres fortes sur un `update_steps` précoce en Conception).
- **`AC-7` (`gravity-architect`) :** Suppression du repli cross-projet `len(valid) == 1` dans `sync_tracking.py::_resolve_metrics_cid` quand `project` diffère de `workspace_name`, garde-fou anti-`tempfile.gettempdir()` sur le store global, lecture canonique `data/history.jsonl` (avec repli rétrocompatible `history.jsonl`) dans `_is_cid_sealed`, et isolation `gemini_home` dans `tests/test_sync_tracking.py`.

---

## 2. Capacités existantes vérifiées

- **ROI & briques déjà en place :** `SPI-1` (`live-meta`, `architect`, `workflow`), `SPI-2` (`capture_policy` dans `module.json` de `gravity-architect` et `gravity-workflow`), `active_captures.json` (`start_step`, `started_at`, `project`), hook `Stop` (`stop_auto_record.py`), `core/waves.py --check-waves` et `record_session_meta` (filtrant déjà les worktrees).
- **Contrôles pré-spec :** aligné avec [`IMPACT.md`](../tracking/antigravity/IMPACT.md) (`SessionStart` conservé à `"enabled": false`, découverte via `PreInvocation` + `SPI-2`) et [`repo-standard.md`](../templates/repo-standard.md) (Python 3.10+ stdlib pur, 0 nouvelle dépendance, budgets de taille respectés).

---

## 3. Options & Arbitrage

| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Complet 3 dépôts + ventilation par step du root** | Corrige le démarrage, la fenêtre Live, la visibilité Conception, l'isolation tests/clôture et rend les compteurs des 4 phases fidèles sur le coordinateur | 3 lots parallèles (`gravity`, `gravity-metrics`, `gravity-architect`), respectant `< 800 L` via `live_phases.py` pur | **Retenue** |
| **B — Ciblé 2 dépôts (`gravity` + `gravity-metrics`) sans fix Architect** | Moins de fichiers | Laisse le risque d'auto-clôture cross-projet par les tests `sync_tracking.py` sur `$GRAVITY_HOME` réel | Rejetée |
| **C — `gravity` Live seul sans ventilation du root** | Lot minimal | Conception/Planification restent à `0` token en Production et les sessions `architect_auto` restent masquées en Conception RO | Rejetée |

**Hors-périmètre explicite (YAGNI) :** support des prompts composés (`/compact /gravity-architect ...`, `/gravity-architect /grill-me ...`) et correction rétroactive manuelle dans `history.jsonl` pour l'entrée `tmp70h9mjpb` de `architect-optimisation-token-quote-est-parti`.

---

## 4. Architecture retenue

### 4.1 Frontière Domaine / Adapteurs (`gravity` Live)
- **Domaine pur (`plugin/dashboard/providers/live_phases.py`, `< 220 L`) :** classification des écritures/outils/prompts utilisateur (`classify_write_phase`, `classify_tool_phase`, `classify_user_input_phase`), machine à états par step du coordinateur (`update_root_phase_acc`, mémorisant la phase courante et appliquant le garde-fou `production` avant `validation` sauf `--ack-editorial`), et projection finale (`apply_phase_buckets`) conservant `sum(useful_tokens)`.
- **Adapteurs (`live_provider.py`, `live_progress.py`) :**
  - `live_provider.py` lit `start_step` / `started_at` depuis `active_captures.json` pour `sel_cid_str`, ignore les lignes du transcript racine dont `step_index < window_start_step` (sans recalcul complet quand `window_start_step == 0`), isole `detail_slug`/`recorded`/`swarm_title`/`goal_title` lorsqu'une nouvelle capture active dépasse la session archivée, et inclut `window_start_step` dans la signature.
  - `live_progress.py` filtre les descendants directs dont `spawnStepIndex < window_start_step` (ou timestamp antérieur à `window_started_at` sans `spawnStepIndex`), et `build_live_phases`/`resolve_session_phases` ventilent le coordinateur via `root_phase_metrics` tout en gardant un repli identique lorsqu'absent.

### 4.2 Lifecycle Metrics & Garde-fou Architect (`gravity-metrics`, `gravity-architect`)
- `gravity-metrics` : `list_pending_sessions` conserve toute entrée ayant `cap_entry is not None` dès `llm_calls >= 1` ; `pre_invocation_metrics.py` persiste `record_session_meta` au démarrage (`start` et `_maybe_auto_start_policy_capture`) ; `transcript_index.py` et `milestone_analyzer.py` distinguent `update_steps` précoce et signaux forts de Planification (`exit_plan_mode`, `tasks/`, `waves.py`).
- `gravity-architect` : `sync_tracking.py` n'accepte plus de capture active d'un autre projet (`project != workspace_name`), refuse d'écrire dans le store global quand `concept_root` est sous `tempfile.gettempdir()` sans override explicite, et lit `data/history.jsonl` en priorité.

---

## 5. Impacts & Invariants vérifiés

- Contrôle effectué contre [`gravity.md`](../tracking/projects/gravity.md), [`gravity-metrics.md`](../tracking/projects/gravity-metrics.md), [`gravity-architect.md`](../tracking/projects/gravity-architect.md) et [`storage-and-signals.md`](../docs/contracts/storage-and-signals.md).
- **Invariants préservés :** 100 % stdlib Python 3.10+, UTF-8 sans BOM / LF, fichiers `< 800 L`, payload MCP `<= 450 KB`, `SessionStart` laissé à `"enabled": false`, zéro édition de `_shared/` et `hooks.json`.

---

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-UX-10` | `1` | `gravity` | [`2026-11-30-w1-gravity-live-window-and-phases.md`](../tasks/2026-11-30-w1-gravity-live-window-and-phases.md) | Fenêtrage `start_step`, détection 4 phases & ventilation par step (`live_phases.py`) |
| `TASK-UX-11` | `1` | `gravity-metrics` | [`2026-11-30-w1-metrics-capture-pending-and-phases.md`](../tasks/2026-11-30-w1-metrics-capture-pending-and-phases.md) | Visibilité `pending` Conception, `session_meta` au démarrage & ancres `Planification` |
| `TASK-UX-12` | `1` | `gravity-architect` | [`2026-11-30-w1-architect-safe-auto-close.md`](../tasks/2026-11-30-w1-architect-safe-auto-close.md) | Isolation projet/`tempdir` auto-clôture `sync_tracking.py`, `data/history.jsonl` & tests |
