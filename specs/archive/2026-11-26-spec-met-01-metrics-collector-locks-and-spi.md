# Refonte `gravity-metrics` (`collector.py` < 750 L, verrous fail-closed, `SPI-1..3` & retrait legacy)

- **Spec ID :** `SPEC-MET-01`
- **Date :** 2026-11-26
- **Statut :** `validated`
- **Critères d'acceptation :** `AC-4`, `AC-5`
- **Projets impactés :** `gravity-metrics`
- **Tasks :** [`2026-11-26-w6-metrics-split-collector.md`](../tasks/archive/2026-11-26-w6-metrics-split-collector.md), [`2026-11-26-w7-metrics-locks-atomic-and-signals.md`](../tasks/archive/2026-11-26-w7-metrics-locks-atomic-and-signals.md), [`2026-11-26-w8-metrics-hooks-spi-and-audits.md`](../tasks/archive/2026-11-26-w8-metrics-hooks-spi-and-audits.md), [`2026-11-26-w9-metrics-install-validate-cli-resolver.md`](../tasks/archive/2026-11-26-w9-metrics-install-validate-cli-resolver.md), [`2026-11-26-w10-metrics-retire-legacy-mcp-core.md`](../tasks/archive/2026-11-26-w10-metrics-retire-legacy-mcp-core.md), [`2026-11-26-w11-metrics-retire-legacy-ui-and-bridge.md`](../tasks/archive/2026-11-26-w11-metrics-retire-legacy-ui-and-bridge.md), [`2026-11-26-w12-metrics-retire-hook-runtime.md`](../tasks/archive/2026-11-26-w12-metrics-retire-hook-runtime.md)

---

## 1. Problème & Critères de succès
- **Problème (`#24–#27`, `#29`, `SPI-1..3`, § 5.1–5.2):** `metrics/collector.py` atteint `2 975` L `[main]` / `3 588` L `[dev]` (`FAIL > 1 500` L) ; `history.py:302` écrit sans atomicité ni `newline="\n"` ; `history_lock` et `state_file_lock` continuent silencieusement sans verrou sous Windows après 100 échecs `msvcrt.locking` ; `pre_invocation_metrics.py` code en dur les regexes `_ARCHITECT_*_RE` et importe `collector._extract_label_keywords` ; `install.py` (`631`/`767` L) et `validate.py` (`845`/`776` L) manquent `_is_symlink_or_junction` / `_is_lock_oserror` ; `main` contient encore l'ancien serveur MCP (`plugin/mcp/*` 8 fichiers + `mcp_config.json`) et `bridge_links.py` (`575` L).
- **Exigences & contrats couverts :** `R3`, `R4`, `AC-4`, `AC-5`, `#24–#27`, `#29`, `EC-1`, `EC-5`, `C1–C3`, `C7`, `C10–C12`, `SPI-1..SPI-4`.
- **Résultat mesurable :**
  1. `collector.py` scindé en `5` modules `< 750` L (`prompt_classifier.py`, `transcript_index.py` via `_shared.transcript_reader`, `agent_tree.py`, `milestone_analyzer.py`, `collector.py` façade).
  2. `history.py`, `lifecycle.py` et `store.py` adoptent `_shared.atomic_io` + `_shared.file_lock` (fail-closed `TimeoutError` sous Windows/Linux) + émission `signal_v1` (`SPI-3`) + portage `technical_signals.py` & `pricing_catalog.json` (`dev`).
  3. `pre_invocation_metrics.py` lit `capture_policy` (`SPI-2`) depuis `core/modules.json` sans aucune regex `/gravity-architect` codée en dur ; `session_start_metrics.py` utilise `_shared.hook_runtime` et est séparé dans une entrée `SessionStart` dédiée (`gravity-metrics-session`) avec `"enabled": false` dans `plugin/hooks.json` (directive `2026-11-26T12:08:26Z`), en conservant `PreInvocation` actif ; `dashboard_provider.py` (`SPI-1` `< 550` L) et `audits_reader.py` (RO `audits/agents/` uniquement) actifs ; `config/module.json` (`ui.mode: "none"`, `SPI-1`/`SPI-3`).
  4. `install.py` (`~70` L) & `validate.py` (`< 300` L) sur `_shared` ; `cli.py` sans `--bridge-db` ; `workspace_resolver.py` porté (conservant uniquement le classement historique `*-studio` documenté) ; suppression complète des `8` fichiers `plugin/mcp/*`, `plugin/mcp_config.json`, `plugin/metrics/bridge_links.py` et du module dupliqué `plugin/hooks/hook_runtime.py` (`147` L).

## 2. Capacités existantes vérifiées
- Fichiers `[main]` (`773f4c6`) : `metrics/{collector,history,lifecycle,store,audits_reader,bridge_links,__init__}.py`, `hooks/{pre_invocation_metrics,session_start_metrics}.py`, `scripts/{cli,validate}.py`, `install.py`, `plugin/mcp/{__init__,server,widget_html}.py`, `plugin/mcp/ui/{__init__,app_js,charts,markdown_view,styles}.py`, `plugin/mcp_config.json`.
- Sources `[dev]` (`94bf14c`) : `metrics/{technical_signals,workspace_resolver}.py`, `pricing_catalog.json`, `cli.py`, tests `test_{closure_and_pending_hygiene,neon_errors_cold_cache,technical_and_workspace,wave2_analytics_and_validate}.py`.
- Conception M1 : [`01-cahier-des-charges.md`](../docs/conception/01-cahier-des-charges.md) (`#24–#27`, `SPI-1..3`, § 5.1–5.2).

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Scission SRP + verrous `_shared` + retrait legacy en 7 lots séquentiels (`W6..W12`, `<= 5` fichiers/lot)** | Élimine le monolithe 3 588 L, corrige le bug verrou Windows, respecte `<= 5` fichiers code/task | Exige de garder l'ordre `01a -> 01b -> 02 -> 03a -> 03b -> 03c -> 03d` pour éviter toute casse d'import pendant les retraits | **Retenue** |
| B — Merger `dev` directement | Laisse `collector.py` à 3 588 L FAIL et garde le bug Windows `msvcrt` | Viole `EC-1` et `AC-6` | Rejetée |

## 4. Architecture retenue
- `TASK-MET-01a` (`W6`) : split `collector.py` (5 modules `< 750` L).
- `TASK-MET-01b` (`W7`) : `history.py`, `lifecycle.py`, `store.py` (`_shared.atomic_io`/`file_lock`/`signal_bus`), `technical_signals.py`, `pricing_catalog.json`.
- `TASK-MET-02` (`W8`) : `pre_invocation_metrics.py` (`SPI-2`), `session_start_metrics.py`, `plugin/hooks.json` (`SessionStart` dédié `"enabled": false`, `PreInvocation` actif), `dashboard_provider.py` (`SPI-1`), `audits_reader.py` (sans `bridge_links`), `config/module.json`.
- `TASK-MET-03a` (`W9`) : `install.py` (`~70` L), `validate.py` (`< 300` L), `cli.py` (sans `--bridge-db`), `workspace_resolver.py`, `metrics/__init__.py` (retrait `bridge_links`).
- `TASK-MET-03b` (`W10`) : suppression `plugin/mcp/{__init__,server,widget_html,ui/__init__,ui/app_js}.py`.
- `TASK-MET-03c` (`W11`) : suppression `plugin/mcp/ui/{charts,markdown_view,styles}.py`, `plugin/mcp_config.json`, `plugin/metrics/bridge_links.py`.
- `TASK-MET-03d` (`W12`) : suppression `plugin/hooks/hook_runtime.py` (`147` L dupliqué, remplacé par `_shared.hook_runtime`).

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/gravity-metrics.md`](../tracking/projects/gravity-metrics.md) et [`docs/conception/00-INDEX.md`](../docs/conception/00-INDEX.md).
- Isolation RO stricte `audits/agents/` (`audits_reader.py` rejette `audits/code/`, symlinks et jonctions).
- Directive `2026-11-26T12:08:26Z` : entrée `SessionStart` séparée avec `"enabled": false` dans `plugin/hooks.json`, `PreInvocation` actif.

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-MET-01a` | `6` *(done)* | `gravity-metrics` | [`2026-11-26-w6-metrics-split-collector.md`](../tasks/archive/2026-11-26-w6-metrics-split-collector.md) | Scinder `collector.py` en 5 modules `< 750` L sur `_shared.transcript_reader` |
| `TASK-MET-01b` | `7` *(done)* | `gravity-metrics` | [`2026-11-26-w7-metrics-locks-atomic-and-signals.md`](../tasks/archive/2026-11-26-w7-metrics-locks-atomic-and-signals.md) | Corriger `history.py`/`lifecycle.py`/`store.py` (`_shared.atomic_io`/`file_lock`/`signal_bus`), `technical_signals.py`, `pricing_catalog.json` |
| `TASK-MET-02` | `8` *(done)* | `gravity-metrics` | [`2026-11-26-w8-metrics-hooks-spi-and-audits.md`](../tasks/archive/2026-11-26-w8-metrics-hooks-spi-and-audits.md) | `pre_invocation_metrics.py` (`SPI-2`), `session_start_metrics.py` (`SessionStart` `"enabled": false` / `PreInvocation` actif), `dashboard_provider.py` (`SPI-1`), `audits_reader.py`, `module.json` |
| `TASK-MET-03a` | `9` *(done)* | `gravity-metrics` | [`2026-11-26-w9-metrics-install-validate-cli-resolver.md`](../tasks/archive/2026-11-26-w9-metrics-install-validate-cli-resolver.md) | `install.py` (`~70` L), `validate.py` (`< 300` L), `cli.py`, `workspace_resolver.py`, `metrics/__init__.py` |
| `TASK-MET-03b` | `10` *(done)* | `gravity-metrics` | [`2026-11-26-w10-metrics-retire-legacy-mcp-core.md`](../tasks/archive/2026-11-26-w10-metrics-retire-legacy-mcp-core.md) | Retirer `plugin/mcp/{__init__,server,widget_html,ui/__init__,ui/app_js}.py` |
| `TASK-MET-03c` | `11` *(done)* | `gravity-metrics` | [`2026-11-26-w11-metrics-retire-legacy-ui-and-bridge.md`](../tasks/archive/2026-11-26-w11-metrics-retire-legacy-ui-and-bridge.md) | Retirer `plugin/mcp/ui/{charts,markdown_view,styles}.py`, `plugin/mcp_config.json`, `plugin/metrics/bridge_links.py` |
| `TASK-MET-03d` | `12` *(done)* | `gravity-metrics` | [`2026-11-26-w12-metrics-retire-hook-runtime.md`](../tasks/archive/2026-11-26-w12-metrics-retire-hook-runtime.md) | Retirer `plugin/hooks/hook_runtime.py` (`147` L dupliqué) |
