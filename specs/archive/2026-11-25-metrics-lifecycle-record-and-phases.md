# Lifecycle capture, détection 4 phases & terminologie `Enregistrer` (`gravity-metrics`)

- **Date :** 2026-11-25
- **Statut :** `validated`
- **Projets impactés :** `gravity-metrics`
- **Tasks :** [`w1-capture-phases-core`](../tasks/2026-11-25-w1-gravity-metrics-capture-phases-core.md), [`w2-cli-and-reports-wording`](../tasks/2026-11-25-w2-gravity-metrics-cli-and-reports-wording.md), [`w3-mcp-update-and-ui`](../tasks/2026-11-25-w3-gravity-metrics-mcp-update-and-ui.md)

---

## 1. Problème & Critères de succès

### Constats avérés (sessions `b5f1b011`, `7af3744d`, `ed3bd5fd`)
1. **R1 — Off-by-one `start_step` à l'auto-start `/gravity-architect` :** `PreInvocation` lit `next_step_index_in_transcript()` (`max(step_index) + 1`) alors que le `USER_INPUT` `/gravity-architect` (et parfois `SYSTEM_MESSAGE`) est déjà écrit (`step=72` → `73` sur `b5f1b011`, `step=0` → `2` sur `7af3744d`). L'ancre est exclue, basculant en `custom` + `2_phases`.
2. **R2 — Fantôme dans `pending` & échec `--update-sealed` :** après clôture (`window_start_step=73`) et purge d'`active_captures.json`, `list_pending_sessions()` ré-ancre à `72` ; `(cid, 72) ≠ (cid, 73)` fait réapparaître la session dans « À enregistrer » et casse `find_archived_session` / `upsert_session` (risque de doublon).
3. **R3 — Détection 4 phases bloquée en `Conception` :** depuis le retrait de Bridge, `_compute_pending_milestones` et `_compute_session_milestones` ne suivent que `bridge`/`run_workflow`, ignorant `/swarm` natif (`"swarm"` + `subagents/*.json`) et les éditions directes hors docs atelier (`ed3bd5fd` : 100 % coût en `Conception`).
4. **R4 — Phase 4 non détectée :** `has_push_or_verif` rate `audit_ecosystem.py`, `ecosystem_install.py`, `git -C ... push` et les `CommandLine` JSON doublement quotés ; `Clôture` ignore `cli.py record|archive|add`.
5. **R5 — Fraîcheur & mise à jour post-enregistrement :** `_compute_pending_source_sig` ignore `subagents/`/`tasks/` ; ni `/gravity-metrics` ni le widget MCP ne proposent `--update` / bouton « Mettre à jour » ni indicateur d'activité post-clôture.
6. **Collision terminologique `archive` :** collision directe avec `/gravity-architect archive <slug>` (`specs/archive/`, `tasks/archive/`).

### Critères de succès
- Auto-start `/gravity-architect` capture le `USER_INPUT` courant (`start_step == 0` sur nouvelle session, `72` sur reprise).
- Une session enregistrée ne réapparaît jamais en fantôme dans « À enregistrer », même avec `±2` steps d'écart sur l'ancien historique, et se met à jour sans doublon via `--update` (`--update-sealed`) ou le bouton UI « Mettre à jour ».
- Les sessions `/swarm` natives, `run_workflow` et éditions directes progressent fidèlement sur les 4 phases (`Conception`, `Production`, `Vérification & Push`, `Clôture / Enregistrée`).
- Interface, CLI/slash (`record`, alias `archive`), badge (`enregistrée`) et rapports utilisent « Enregistrer » tout en préservant `status: "archived"` et `archived_at` sur disque.

---

## 2. Capacités existantes vérifiées
- `lifecycle.py::next_step_index_in_transcript` reste valide pour `/gravity-metrics start` manuel (démarrage après la commande utilisateur).
- `collector.py::_get_transcript_index` est déjà mis en cache RAM par `(mtime_ns, size)` : réutilisable en O(1) fast-path pour la fraîcheur R5.
- `history.jsonl` stocke déjà `ended_at` et `archived_at` sur 100 % des records historiques.
- `validate.py --strict` + `agy plugin validate ./plugin` + `unittest` couvrent déjà hooks, MCP App, budgets Markdown (`AGENTS.md <= 600 o`) et interdictions HTML (`window.confirm`, `http(s)://`).

---

## 3. Options & Arbitrage

| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — `record` / `Enregistrer` + alias `archive` + `status: "archived"` disque** | Lève la collision avec `/gravity-architect archive`, 0 casse sur `gravity-workflow`/`gravity` (`metrics_signals.py`, `metrics_provider.py`), 0 migration destructive | Nécessite alias CLI/slash/MCP `archive` et adaptation tests UI/reports | **Retenue** |
| **B — Renommer aussi `status: "recorded"` dans `history.jsonl`** | Cohérence interne totale | Casse `gravity-workflow::metrics_signals.py` (`status != "archived"`) et `gravity::metrics_provider.py` hors périmètre | Rejetée |
| **C — Conserver « archiver » partout** | 0 changement de libellés | Confusion persistante avec `specs/archive/` et impression d'effacement | Rejetée |

---

## 4. Architecture retenue

### Contrats R1–R5
- **R1 (`lifecycle.py` + `pre_invocation_metrics.py`) :** ajouter `current_turn_start_step_in_transcript(tpath)` qui remonte depuis la fin du transcript en ignorant les `SYSTEM_MESSAGE` finaux et retourne le `step_index` du dernier `USER_INPUT` si aucun `PLANNER_RESPONSE` ne le suit (repli `next_step_index_in_transcript`). Conserver `next_step_index_in_transcript` pour `start` manuel.
- **R2 (`collector.py`, `history.py`, `store.py`) :** déduplication tolérante `abs(rec_wstep - win_wstep) <= 2` (couvrant `[USER_INPUT, SYSTEM_MESSAGE]`) dans `_load_archived_keys` / `list_pending_sessions`, `find_archived_session` et `upsert_session`. Lors d'un `archive_conversation(..., update_sealed=True)` sans `active_capture`, réutiliser la fenêtre de l'enregistrement existant (ou ré-ancrer à `<= 2` steps) tout en préservant `label`/`project`/`note`.
- **R3 (`collector.py`) :** dans `_compute_session_milestones` et `_compute_pending_milestones`, inclure les appels `"swarm"`, `subagents/*.json` hors rôles d'exploration (`research`/`planner`/`discovery`), `run_workflow` et éditions directes hors docs atelier (`specs/`, `tasks/`, `tracking/`) pour activer/ventiler `Production`, sans basculer `Production` sur `research` seul.
- **R4 (`collector.py`) :** `_extract_shell_command_str` désencapsule les `CommandLine` JSON doublement quotées ; `_get_transcript_index` étend `has_push_or_verif` (`audit_ecosystem.py`, `ecosystem_install.py`, regex `git\b.*\bpush\b`) et ajoute `has_cli_record_or_archive` (`cli.py record|archive|add`) ; `_segment_is_cli_self_archive` accepte `record`.
- **R5 (`history.py`, `server.py`, `app_js.py`) :**
  - `_compute_pending_source_sig` inclut `subagents/*.json` et `tasks/task-*.log`.
  - Helper pur mémoire `_compute_recorded_freshness(rec, brain_dir)` (fast-path `stat()` vs `archived_at`/`ended_at`, puis `_get_transcript_index` RAM ; champs optionnels non-cassants `root_last_step_index`/`root_llm_calls` dans `to_session_record`) exposant `has_new_activity` et `new_llm_calls_delta` dans `records` et `metrics_get_session`.
  - Bouton **« Mettre à jour »** disponible sur toute session enregistrée dans la fiche détail + indicateur discret `+N appels` / `MAJ` ; `--update` (alias `--update-sealed`) propagé en CLI, slash et MCP (`metrics_archive_session` + alias `metrics_record_session`).

### Hors périmètre explicite
- Modifications dans `../gravity`, `../gravity-architect`, `../gravity-workflow`.
- Correction des faux positifs `SUBAGENT_STATE_KILLED` (`interrupted_agents`) sur workers `/swarm`.
- Recalcul rétroactif des rapports historiques (`b5f1b011`, `d9f30c96`, `ed3bd5fd`).

### Plan de tests
- Unitaires `unittest` (`test_hook.py`, `test_closure_and_pending_hygiene.py`, `test_lifecycle_and_ux_v050.py`, `test_workflow_precision_v043.py`, `test_metrics.py`, `test_mcp_server.py`, `test_validate.py`, `test_wave2_analytics_and_validate.py`).
- Validation stricte : `python3 plugin/scripts/validate.py --strict` et `agy plugin validate ./plugin`.

---

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/gravity-metrics.md`](../tracking/projects/gravity-metrics.md) et [`tracking/antigravity/IMPACT.md`](../tracking/antigravity/IMPACT.md) :
  - 100 % stdlib Python 3, branche `dev`, UTF-8 sans BOM, LF strict.
  - `plugin/rules/AGENTS.md <= 600` octets (`validate.py --strict`), `SKILL.md <= 6 000` octets, 3 `suggestedPrompts <= 100` chars.
  - Zéro `window.confirm`, `http://`, `https://` dans `mcp/ui/*`.
  - Zéro régression sur `gravity-workflow/observability/metrics_signals.py` ni `gravity/dashboard/providers/metrics_provider.py` (`status: "archived"` conservé sur disque).

---

## 6. Découpage en tasks (vagues)
1. [`2026-11-25-w1-gravity-metrics-capture-phases-core.md`](../tasks/2026-11-25-w1-gravity-metrics-capture-phases-core.md) — *Vague 1 — Correctifs noyau R1–R4 (`lifecycle`, `pre_invocation_metrics`, `collector`, `history`, `store`) + jalon `Clôture / Enregistrée`.*
2. [`2026-11-25-w2-gravity-metrics-cli-and-reports-wording.md`](../tasks/2026-11-25-w2-gravity-metrics-cli-and-reports-wording.md) — *Vague 2 — Exports `__init__.py`, CLI `record` (alias `archive`) + `--update`/`--self-recording`, `formatters`, `markdown_report`.*
3. [`2026-11-25-w3-gravity-metrics-mcp-update-and-ui.md`](../tasks/2026-11-25-w3-gravity-metrics-mcp-update-and-ui.md) — *Vague 3 — Fraîcheur R5 & mise à jour MCP (`server.py`), UI `Enregistrer`/`Mettre à jour` (`app_js.py`, `charts.py`), `plugin.json`, `AGENTS.md`, `SKILL.md`, docs & `CHANGELOG.md`.*
