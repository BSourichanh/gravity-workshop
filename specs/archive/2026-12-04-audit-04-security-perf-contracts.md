# Remédiation Audit #04 — Sécurité, Performance & Contrats Écosystème

- **Spec ID :** `SPEC-AUD-02`
- **Date :** 2026-12-04
- **Statut :** `done`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`, `AC-4`, `AC-5`, `AC-6`
- **Projets impactés :** `gravity` | `gravity-workflow` | `gravity-metrics` | `gravity-architect`
- **Tasks :** [`2026-12-04-w1-workflow-security-p0-and-worktree-isolation.md`](../../tasks/archive/2026-12-04-w1-workflow-security-p0-and-worktree-isolation.md) · [`2026-12-04-w1-metrics-perf-contracts-and-confinement.md`](../../tasks/archive/2026-12-04-w1-metrics-perf-contracts-and-confinement.md) · [`2026-12-04-w1-gravity-shared-capture-reader-and-audit-hardening.md`](../../tasks/archive/2026-12-04-w1-gravity-shared-capture-reader-and-audit-hardening.md) · [`2026-12-04-w2-gravity-live-cache-and-mcp-bootstrap.md`](../../tasks/archive/2026-12-04-w2-gravity-live-cache-and-mcp-bootstrap.md) · [`2026-12-04-w2-architect-spi-reader-symlinks-and-ast.md`](../../tasks/archive/2026-12-04-w2-architect-spi-reader-symlinks-and-ast.md) · [`2026-12-04-w3-gravity-ui-unminified-and-contracts.md`](../../tasks/archive/2026-12-04-w3-gravity-ui-unminified-and-contracts.md)

---

## 1. Problème & Critères de succès

L'audit du `2026-12-04` ([`2026-12-04-audit-code-ecosystem.md`](../audits/code/2026-12-04-audit-code-ecosystem.md), verdict `FAIL`) relève **2 `P0` de sécurité** dans `gravity-workflow`, **10 `P1`** (régression ×5,1 de latence sur `get_metrics_state`, ruptures de contrats CLI/UI, failles symlinks/confinement, fuite worktree et lecture inter-modules hors SPI) et **1 dérive documentaire critique** (`CODE-04-19`).

- **`AC-1` (`P0` Sécurité `gravity-workflow` + isolation worktree) :**
  - `evaluator.py` refuse inconditionnellement `inner_head == "printenv"` sous `xargs` ; `shell_parser.py` déballe `exec`, `nice`, `timeout` et `stdbuf` dans `_extract_command_head_args_rich` (`< 750 L` préservé sur `evaluator.py`).
  - `paths.py` résout le plus long préfixe parent sans glob (`*`, `?`) contre `active_root` et `active_hooks_dir` avant de retourner `None`.
  - `pre_tool_guard.py` / `state_writer.py` court-circuitent `record_live_event` et `update_live_state` lorsque `is_worktree_path(ws_root)` est vrai.
- **`AC-2` (`P1` Perf, contrats & confinement `gravity-metrics`) :**
  - `history.py` persiste un résumé compact (sans corps) `diaulos` dans `to_session_record` ; `dashboard_provider.py` ajoute `include_pending: bool = True` (défaut conservé pour compatibilité Python/tests, lu depuis `params` SPI dans `main()`), court-circuitant le scan `brain/` `list_pending_sessions` et limitant `_brain_stat_tokens` aux `active_captures` quand `include_pending=False`.
  - `dashboard_provider.py` émet `cache_hit_rate_pct` aux côtés de `avg_cache_hit_rate_pct` dans `_aggregate_by_project` ; `cli.py` utilise `choices=PURGE_SCOPES` + `--workspace` et propage `session_mode` dans `_cmd_add`.
  - `store.py` confine `reports/{slug}.{json,md}` (`_SAFE_SLUG_RE` + anti-symlink + `is_within_root`), propage `session_mode` à `collect_run_metrics` et expose `keep_active: bool = False` atomique ; `stop_auto_record.py` vérifie `is_symlink_or_junction(tpath)` et utilise `keep_active=True`.
- **`AC-3` (`P1` Socle `_shared` & fiabilité scripts `gravity`) :**
  - Création de `shared/gravity_shared/metrics_captures.py` (lecteur RO borné/anti-symlink pour `active_captures.json` et lookup CID dans `history.jsonl`, projeté vers `_shared/` via `sync_shared.py`).
  - `audit_ecosystem.py:629` évalue `FAIL` avant `WARN` en `--verify-parallel` ; `installer_core.py`, `ecosystem_install.py` et `validate.py` bornent/gèrent `subprocess.TimeoutExpired`.
- **`AC-4` (`P1` Caches Live & Bootstrap MCP `gravity`) :**
  - `live_sessions.py::transcript_has_gravity_cmd_after` utilise un cache LRU indexé par `(ino, size, mtime_ns, after_step, after_epoch)` ; `live_provider.py` protège tous ses caches et `_CACHE_STATS` sous `_CACHE_LOCK` tout en restant strictement `< 800 L`.
  - `api.py::get_metrics_state` passe `"include_pending": False` (paramétrable `include_pending: bool = False`) via SPI (`get_metrics_state() < 250 ms`).
  - `server.py` / `tools_schema.py` acceptent `workspace`/`repo` optionnels sur `open_gravity_dashboard`, émettent `initial_workspace`/`initial_repo` et nettoient `VALID_METRICS_SUBS`.
- **`AC-5` (`P1` Architect SPI, symlinks & AST) :**
  - `pre_invocation_architect.py` et `sync_tracking.py` consomment `_shared.metrics_captures` ; `sync_tracking.py` isole `env` (`GRAVITY_METRICS_HOME`/`GRAVITY_HOME`) ; `pre_invocation_architect.py` passe `cwd=hook_cwd` à `collect_atelier_status` et contrôle les symlinks avant `.resolve()` (idem `waves.py`).
  - `code_graph.py` restreint le blast radius symbolique aux fichiers importeurs, lit `ast.parse` via `read_bytes()` (UTF-8 BOM) et supporte `exclude_tests: bool = False` ; `dashboard_provider.py` inclut `.git/worktrees` dans `sig_parts`.
- **`AC-6` (`P1` Dashboard HTML sans minifieur & contrats UI `gravity`) :**
  - `widget_html.py` supprime intégralement le minifieur JS/CSS maison et le raccourcissement `--g-*`, servant HTML/CSS/JS bruts (`< 512 Ko`, `node --check` RC=0).
  - `metrics_views_js.py` lit `p.cache_hit_rate_pct ?? p.avg_cache_hit_rate_pct`, émet `data-workspace={curWs}` sur `confirm-metrics-purge` et supprime les listeners `document` + `_clearMetricsSlideState` dupliqués ; `app_js.py` lit `btn.dataset.workspace || state.metricsWorkspace` et consomme `initial_workspace`/`initial_repo` sans 2e RPC inutile.
  - Documentation Warm (`CODE-04-19`) mise à jour en Validation sous budgets.

---

## 2. Capacités existantes vérifiées
- Le bus `SPI-1..4` (`gravity_shared`, `spi.py`, `dashboard_provider.py`), `sync_shared.py`, `audit_ecosystem.py --verify-parallel --strict` et `waves.py` sont en place et 100 % stdlib Python 3.10+.
- La marge HTML MCP est passée à `512 Ko` (`MCP_HTML_WARN_BYTES = 512 * 1024`), rendant inutile le minifieur JS maison (`194 Ko` brut = `37 %` du plafond).

---

## 3. Options & Arbitrage

| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Remédiation 2 P0 + 10 P1 + docs en 3 vagues, sans minifieur JS, SPI `include_pending=False` et lecteur `_shared`** | Résout 100 % P0/P1, ramène `get_metrics_state` `< 250 ms` sans casser les tests existants, élimine les risques du minifieur et respecte l'isolation SPI | 6 tasks séquencées sur 3 vagues (`W1 -> sync _shared -> W2 -> W3`) | **Retenue** |
| **B — P0 seuls + minifieur conservé** | Plus court | Laisse la régression perf ×5,1, les bugs UI (`0,0 %` / purge) et la dette minifieur | Rejetée |

---

## 4. Architecture retenue
- **Vague 1 (`W1`, parallèle sur 3 dépôts) :** `TASK-AUD-07` (`gravity-workflow` P0 + worktrees), `TASK-AUD-08` (`gravity-metrics` perf/contrats/confinement), `TASK-AUD-09` (`gravity` `_shared/metrics_captures.py` + `audit_ecosystem`/`installer_core`/`validate`).
- **Synchronisation `_shared` inter-vagues :** projection `sync_shared.py --apply` vers `gravity-workflow` et `gravity-metrics` après `W1`, et dans le worktree `W2` de `gravity-architect`.
- **Vague 2 (`W2`, dépend de `TASK-AUD-09`) :** `TASK-AUD-10` (`gravity` caches Live + `api.py` `include_pending=False` + `server.py` bootstrap), `TASK-AUD-11` (`gravity-architect` `_shared.metrics_captures`, symlinks pré-resolve, AST blast radius, `sig_parts` worktrees).
- **Vague 3 (`W3`, dépend de `TASK-AUD-08` et `TASK-AUD-10`) :** `TASK-AUD-12` (`gravity` suppression minifieur `widget_html.py`, `metrics_views_js.py`, `app_js.py`).

---

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/gravity.md`](../tracking/projects/gravity.md), [`tracking/projects/gravity-workflow.md`](../tracking/projects/gravity-workflow.md), [`tracking/projects/gravity-metrics.md`](../tracking/projects/gravity-metrics.md), [`tracking/projects/gravity-architect.md`](../tracking/projects/gravity-architect.md) et [`docs/contracts/hooks-and-safety.md`](../docs/contracts/hooks-and-safety.md).
- Invariants : branche `dev`, worktrees isolés, 100 % stdlib Python 3.10+, `< 800 L` par `.py` (`< 750 L` sur `evaluator.py`), UTF-8 sans BOM, LF, parité SHA-256 `_shared`.

---

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-AUD-07` | `1` | `gravity-workflow` | [`2026-12-04-w1-workflow-security-p0-and-worktree-isolation.md`](../../tasks/archive/2026-12-04-w1-workflow-security-p0-and-worktree-isolation.md) | P0 `xargs printenv`/wrappers, glob `paths.py` & garde worktree `state_writer` |
| `TASK-AUD-08` | `1` | `gravity-metrics` | [`2026-12-04-w1-metrics-perf-contracts-and-confinement.md`](../../tasks/archive/2026-12-04-w1-metrics-perf-contracts-and-confinement.md) | Perf `include_pending`, `diaulos` history, `cache_hit_rate_pct`, purge CLI, confinement `store.py` & `keep_active` |
| `TASK-AUD-09` | `1` | `gravity` | [`2026-12-04-w1-gravity-shared-capture-reader-and-audit-hardening.md`](../../tasks/archive/2026-12-04-w1-gravity-shared-capture-reader-and-audit-hardening.md) | `_shared/metrics_captures.py`, `audit_ecosystem.py:629` FAIL>WARN & timeouts |
| `TASK-AUD-10` | `2` | `gravity` | [`2026-12-04-w2-gravity-live-cache-and-mcp-bootstrap.md`](../../tasks/archive/2026-12-04-w2-gravity-live-cache-and-mcp-bootstrap.md) | Cache `live_sessions`, `_CACHE_LOCK` complet, SPI `include_pending=False` & `open_gravity_dashboard` |
| `TASK-AUD-11` | `2` | `gravity-architect` | [`2026-12-04-w2-architect-spi-reader-symlinks-and-ast.md`](../../tasks/archive/2026-12-04-w2-architect-spi-reader-symlinks-and-ast.md) | Consommation `_shared.metrics_captures`, symlinks pré-resolve, blast radius importeurs & `sig_parts` worktrees |
| `TASK-AUD-12` | `3` | `gravity` | [`2026-12-04-w3-gravity-ui-unminified-and-contracts.md`](../../tasks/archive/2026-12-04-w3-gravity-ui-unminified-and-contracts.md) | Suppression minifieur `widget_html.py` (< 512 Ko) & contrats UI `metrics_views_js.py`/`app_js.py` |
