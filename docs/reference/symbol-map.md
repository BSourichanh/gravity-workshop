---
id: symbol-map
layer: warm
domain: reference
scope: [gravity, gravity-architect, gravity-workflow, gravity-metrics]
ssot: false
depends_on: [module-registry-and-ui, wave-execution-contract]
files:
  - docs/conception/00-INDEX.md
  - ../gravity/plugin/core/registry.py
  - ../gravity/plugin/mcp/server.py
  - ../gravity/plugin/dashboard/api.py
  - ../gravity/plugin/scripts/init_env.py
  - ../gravity/scripts/ecosystem_install.py
  - ../gravity/scripts/audit_ecosystem.py
  - ../gravity-architect/plugin/core/delta.py
  - ../gravity-architect/plugin/core/watches.py
  - ../gravity-architect/plugin/scripts/sync_tracking.py
  - ../gravity-metrics/plugin/metrics/collector.py
  - ../gravity-metrics/plugin/metrics/pricing.py
  - ../gravity-metrics/plugin/scripts/cli.py
  - ../gravity-workflow/plugin/hooks/pre_tool_guard.py
  - ../gravity-workflow/plugin/hooks/policy/evaluator.py
  - ../gravity-workflow/plugin/observability/profile_engine.py
  - ../gravity-workflow/plugin/workflows/review_pipeline.py
---

# Carte des Symboles & Points d'Entrée (`main` + Cible M3–M5)

Index direct des fonctions critiques pour cibler `read_file` et les ancres `tasks/`.
*(Les symboles marqués `[dev]` ou `[M3/M4/M5]` résident sur `archive/pre-refonte-dev` ou sont créés lors de la refonte sur `refonte/socle`.)*

## `../gravity` (Core & SSOT `gravity_shared`)
- `shared/gravity_shared/` `[M3]` : `atomic_io.py`, `file_lock.py`, `path_safety.py`, `hook_runtime.py`, `transcript_reader.py`, `installer_core.py`, `validator_core.py`, `signal_bus.py` -> projetés dans `*/plugin/_shared/`.
- `plugin/core/` : `registry.py` (`resolve_gravity_home`, `resolve_module_home`, `validate_module_contract`, `discover_modules`, `write_modules_registry`), `bundle.py` `[dev/M4]`, `updater.py` `[dev/M4]`, `doctor.py` / `overview.py` `[M4]`.
- `plugin/mcp/server.py` : `_handle_open_gravity_dashboard`, `handle_jsonrpc_message`, `main` ; `plugin/mcp/ui/` : `widget_html.py`, `app_js.py`, `views_js.py`, `live_views_js.py` `[dev/M4]`.
- `plugin/dashboard/` : `api.py::build_initial_summary`, `providers/__init__.py` (`unchanged_response ~L56`, `enforce_payload_budget ~L300`), `providers/spi.py` `[M4]`, `core_provider.py`, `generic_provider.py`, `live_provider.py` + `live_progress.py` `[M4]`.
- `scripts/` : `sync_shared.py` `[M3]`, `ecosystem_install.py::orchestrate`, `audit_ecosystem.py`, `audit_checks.py` `[dev/M4]`.

## `../gravity-architect`
- `plugin/core/` : `io_utils.py::parse_artifact_file`, `waves.py` `[dev/M2]` (`is_non_code_file`, `validate_waves`, `export_wave`, `main`), `delta.py` (`compute_delta_with_state`, `evaluate_hot_budgets`), `watches.py` (`parse_antigravity_changelog`, `collect_watches`), `git_collector.py`, `renderers.py`.
- `plugin/scripts/` : `sync_tracking.py::run_sync`, `init_workspace.py::init_workspace`, `atelier_status.py` `[dev/M2]`, `dashboard_provider.py` `[M4 SPI-1]`.

## `../gravity-metrics`
- `plugin/metrics/` : `collector.py` *(split M5 -> `prompt_classifier`, `transcript_index`, `agent_tree`, `milestone_analyzer`)*, `pricing.py`, `history.py`, `lifecycle.py`, `store.py`, `audits_reader.py`, `workspace_resolver.py` `[dev/M5]`.
- `plugin/hooks/` : `session_start_metrics.py`, `pre_invocation_metrics.py` (`SPI-2` `capture_policy`).
- `plugin/scripts/` : `cli.py` (`build_parser`, `main`), `dashboard_provider.py` `[M5 SPI-1]`.

## `../gravity-workflow`
- `plugin/hooks/` : `pre_tool_guard.py::main`, `policy/evaluator.py::evaluate_tool_call`, `python_ast*.py` `[M5]`, `inline_scripts.py` + `js_eval.py`/`stdin_inspect.py` `[M5]`.
- `plugin/observability/` : `profile_engine.py` + `evo_engine.py` `[M5]`, `state_writer.py`, `metrics_signals.py` (`SPI-3`).
- `plugin/workflows/` : `swarm_wave.py` `[dev/M5]`, `wave_runner.py`, `review_pipeline.py`, `worktree_ops.py` + `patch_apply.py` `[dev/M5]`.
- `plugin/scripts/` : `dashboard_provider.py` `[M5 SPI-1]`.
