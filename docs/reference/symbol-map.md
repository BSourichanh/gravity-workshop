---
id: symbol-map
layer: warm
domain: reference
scope: [gravity, gravity-architect, gravity-workflow, gravity-metrics, gravity-ui]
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
  - ../gravity-ui/plugin/mcp/server.py
  - ../gravity-ui/plugin/proxy/loopback_proxy.py
---

# Carte des Symboles & Points d'Entrée (`main` & `dev`)

Index direct des symboles pour cibler `read_file` et `tasks/`.

## `../gravity` (Core & SSOT `gravity_shared`)
- `shared/gravity_shared/` : `{atomic_io,file_lock,path_safety,hook_runtime,transcript_reader,installer_core,validator_core,signal_bus,diaulos_reader,token_efficiency,metrics_captures}.py` -> `*/plugin/_shared/`.
- `plugin/core/` : `registry.py` (`discover_modules`, `validate_module_contract`, `write_modules_registry`), `{bundle,updater,doctor,overview}.py`.
- `plugin/mcp/` : `server.py` (`handle_jsonrpc_message`, `main`), `tools_schema.py`, `widget_html.py`, `ui/{app,views,live_views,metrics_views,charts}_js.py`, `ui/styles.py`.
- `plugin/dashboard/` : `api.py::build_initial_summary`, `providers/{__init__,spi,core,generic,live}_provider.py`, `live_{progress,phases,sessions}.py`.
- `scripts/` : `{sync_shared,audit_ecosystem,audit_checks}.py`, `ecosystem_install.py::orchestrate`.

## `../gravity-architect`
- `plugin/core/` : `io_utils.py::parse_artifact_file`, `waves.py` (`validate_waves`, `export_wave`, `main`), `delta.py::compute_delta_with_state`, `watches.py::collect_watches`, `code_graph.py` (`build_python_graph`, `compute_blast_radius`), `{discovery,git_collector,renderers}.py`.
- `plugin/hooks/pre_invocation_architect.py` · `plugin/scripts/` : `{sync_tracking,init_workspace,atelier_status,code_graph_audit,waves,validate,dashboard_provider}.py`.

## `../gravity-metrics`
- `plugin/metrics/` : `{collector,prompt_classifier,transcript_index,agent_tree,milestone_analyzer,pricing,history,lifecycle,store,purge,provider_cache,continuous_phases,diaulos_metrics,technical_signals,audits_reader,workspace_resolver}.py`.
- `plugin/hooks/` : `session_start_metrics.py` *(off)*, `pre_invocation_metrics.py` (`SPI-2`), `stop_auto_record.py` · `plugin/scripts/` : `{cli,dashboard_provider}.py`.

## `../gravity-workflow`
- `plugin/hooks/` : `pre_tool_guard.py::main`, `policy/evaluator.py::evaluate_tool_call`, `python_ast{,_eval,_imports,_readonly,_state,_flow,_cands,_calls}.py`, `{inline_scripts,js_eval,stdin_inspect}.py`.
- `plugin/observability/` : `{profile_engine,evo_engine,state_writer,metrics_signals}.py` · `workflows/` : `{swarm_wave,wave_runner,review_pipeline,worktree_ops,patch_apply,context_pack}.py`.

## `../gravity-ui`
- `plugin/core/` : `{models,url_policy,session_store,overlay_bundle}.py` (`[UX-PIN]` v2, anti-SSRF, `$GRAVITY_HOME/ui/`).
- `plugin/mcp/` : `server.py` (`GravityUiMcpServer`), `tools_schema.py`, `ui/{cibler_ui_js,studio_js,studio_html,styles}.py`.
- `plugin/proxy/` : `{loopback_proxy,html_injector}.py` · `plugin/scripts/` : `{cli,dashboard_provider,validate}.py`.
