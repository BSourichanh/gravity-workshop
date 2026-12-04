# Matrice de Traçabilité 1:1 & Règles Anti-Dérive IA (`R2`, `M2–M6`)

> **État Git :** `M1–M6` `DONE` (`VICTORY CONFIRMED`) — `refonte/socle` fusionnée `--ff-only` dans `main` (`gravity-workshop`, issue de `refonte/conception` @ `e36789a`)  
> **Référentiels :** [`docs/conception/00-INDEX.md`](../docs/conception/00-INDEX.md) · [`01-cahier-des-charges.md`](../docs/conception/01-cahier-des-charges.md) · [`05-gouvernance-pm-et-plan-execution.md`](../docs/conception/05-gouvernance-pm-et-plan-execution.md) · [`docs/workflows/anti-drift-gates.md`](../docs/workflows/anti-drift-gates.md)

---

## 1. Règles Anti-Dérive IA & Checklist des 6 Garde-Fous

Toute session IA opérant sur les 5 dépôts Gravity est soumise aux **6 garde-fous mécaniques fail-closed** suivants (`05 § 2`) :

| Garde-fou | Contrôle déterministe | Condition de blocage (`FAIL`) |
|---|---|---|
| **Traçabilité `Spec -> Task -> Wave`** | `io_utils.py::parse_artifact_file` + `waves.py::validate_waves` (`SPEC-GOV-02`, `TASK-ARCH-01`) | `Spec ID` ou `Spec source` absent, fichier spec manquant, `Statut != validated`, `Acceptance Criteria Covered` vide, dépendance manquante/cyclique ou `wave(dep) >= wave(task)`. |
| **Périmètre borné & RO code** | `waves.py` + `gravity-workshop/AGENTS.md` + `swarm_wave.py` | `> 5` fichiers code (hors `tests/` et docs `.md`/`.rst`/`.txt`/`docs/`), `> 1` task par dépôt et par vague, chevauchement `target_files`, ancre `::`/`~L` manquante, ou édition directe dans `../gravity*` hors worktree. |
| **Mono-workspace & budgets** | `AGENTS.md` + `projects.json` v6 + `sync_tracking.py` + `audit_ecosystem.py` | Ouverture multi-root des 5 dépôts ; dépassement `AGENTS.md > 2 500` B, `ECOSYSTEM.md > 6 000` B, `tracking/projects/*.md > 3 500` B, `IMPACT.md > 6 000` B, ou Warm `docs/**/*.md > 4 000` B (hors `conception/`). |
| **Commits `[TASK-*]` & hygiène** | `atelier_status.py` (`AUD-05-09`) + `audit_checks.py` + archivage M2/M4 | Tâche `ready` périmée (spec archivée/superseded ou ancres déjà appliquées) ; commit sans préfixe `[TASK-<ID>]` ; référence active non-Cold à d'anciens noms retirés. |
| **Revue à froid & audit strict** | Reviewer `/swarm` + `sync_shared.py --check` + `audit_ecosystem.py --verify-parallel --strict --check-installed` | Verdict `BLOCKER`/`MAJOR`, écart SHA-256 `.shared_manifest.json`, monolithe `> 800` L (`WARN --strict`) / `> 1 500` L (`FAIL`), import tiers hors stdlib Python 3.10+, divergence `--check-installed`. |
| **Validation humaine (prod & release)** | Phase 2 -> Phase 3 & Phase 4 Release | Lancement de la production sans accord humain explicite ; tout `merge -> main` ou `git tag vX.Y.Z` sans validation humaine explicite. |

---

## 2. Traçabilité Exigences (`R1–R4`), Critères (`AC-1..AC-6`) & Cas Limites (`EC-1..EC-6`)

| ID | Libellé synthétique | Conception M1 | `SPEC-*` | `TASK-*` (`refonte/socle`) | Jalon(s) |
|---|---|---|---|---|---|
| **`R1` / `AC-1`** | Conception 5 projets, userflows, diagrammes, arbitrage `DEC-ARCH-01` (C2) | `00..05.md` (`e36789a`) | `SPEC-GOV-01`, `SPEC-WS-01` | `TASK-WS-01` *(done)*, `TASK-WS-03` *(done)* | `M1` (done), `M2` (done), `M4` (done) |
| **`R2` / `AC-2`** | Gouvernance PM conventionnelle, anti-dérive IA & traçabilité 1:1 | `01 § 2, § 6.2`, `05 § 1–2, § 4` | `SPEC-GOV-01`, `SPEC-GOV-02`, `SPEC-WS-01` | `TASK-WS-01` *(done)*, `TASK-ARCH-01` *(done)*, `TASK-WS-03` *(done)* | `M2` (done), `M4` (done) |
| **`R3` / `AC-3`** | Préservation WIP/`dev` (`archive/pre-refonte-*`) & base propre `refonte/socle` -> `main` | `04 § 1`, `05 § 3`, `00 § 4` | `SPEC-GOV-01`, `SPEC-GOV-03` | `TASK-WS-02` *(done)*, `TASK-E2E-02` *(done)* | `M1` (done), `M2` (done), `M6` (done) |
| **`R4` / `AC-4`** | 100 % stdlib Python 3.10+ (0 dépendance) & parité Linux/Windows | `01 § 5.2, § 6.1`, `02 § F6` | `SPEC-SHARED-01..03`, `SPEC-CORE-01..02`, `SPEC-ARCH-01`, `SPEC-WF-01`, `SPEC-MET-01`, `SPEC-GOV-03` | `TASK-SHARED-01..05` *(done)*, `M4` *(done)*, `M5` *(done)*, `TASK-E2E-01` *(done)*, `TASK-E2E-02` *(done)* | `M3` (done), `M4` (done), `M5` (done), `M6` (done) |
| **`AC-5`** | 100 % des suites unitaires des 5 projets passent après dernière modif | `01 § 6.2`, `05 § 4–5` | Toutes les `12` `SPEC-*` | Tous les `TASK-*` (`M3–M6` *done*) | `M3–M6` (done) |
| **`AC-6`** | `audit_ecosystem.py --verify-parallel --strict` & `--check-installed` (`0 FAIL`) | `01 § 2.1, § 5.1`, `05 § 2, § 4` | `SPEC-CORE-02`, `SPEC-GOV-03` | `TASK-CORE-05` *(done)*, `TASK-E2E-02` *(done)* | `M4` (done), `M6` (done) |
| **`EC-1`** | Audit strict monolithes (`collector`, `python_ast`), SHA-256 & install sync | `01 § 3 EC-1` | `SPEC-CORE-01..02`, `SPEC-WF-01`, `SPEC-MET-01`, `SPEC-GOV-03` | `TASK-CORE-02a..05` *(done)*, `TASK-WF-01a..04c` *(done)*, `TASK-MET-01a..03d` *(done)*, `TASK-E2E-02` *(done)* | `M4` (done), `M5` (done), `M6` (done) |
| **`EC-2`** | `PreToolUse` fail-closed (`force_ask` exit `0` sur stdin vide/invalide/erreur) | `01 § 3 EC-2` | `SPEC-SHARED-01`, `SPEC-WF-01` | `TASK-SHARED-01` *(done)*, `TASK-WF-01a/b` *(done)*, `TASK-WF-04b` *(done)* | `M3` (done), `M5` (done) |
| **`EC-3`** | `waves.py` fail-closed (`<= 5`, `max 1/repo/wave`, DAG, `::`/`~L`, `Spec source`) | `01 § 3 EC-3` | `SPEC-GOV-02`, `SPEC-ARCH-01` | `TASK-ARCH-01` *(done)*, `TASK-ARCH-03a` *(done)* | `M2`/`M4` (done) |
| **`EC-4`** | `bundle.py --import` validation ZIP 100 % en mémoire avant écriture | `01 § 3 EC-4` | `SPEC-SHARED-01`, `SPEC-CORE-02` | `TASK-SHARED-01` *(done)*, `TASK-CORE-03b` *(done)* | `M3` (done), `M4` (done) |
| **`EC-5`** | `PreInvocation` `/gravity-architect` (0-token) & `metrics` (`capture_policy` `SPI-2`) | `01 § 3 EC-5` | `SPEC-ARCH-01`, `SPEC-MET-01` | `TASK-ARCH-02` *(done)*, `TASK-ARCH-03b` *(done)*, `TASK-MET-02` *(done)* | `M4` (done), `M5` (done) |
| **`EC-6`** | Confinement Snap `/snap/bin/agy` (worktrees `~/gravity-worktrees`, tmp non caché) | `01 § 3 EC-6` | `SPEC-SHARED-02`, `SPEC-CORE-02`, `SPEC-WF-01`, `SPEC-GOV-03` | `TASK-SHARED-04` *(done)*, `TASK-CORE-04..05` *(done)*, `TASK-WF-03` *(done)*, `TASK-E2E-02` *(done)* | `M3–M6` (done) |

---

## 3. Traçabilité Fonctionnalités (`#1–#30`) & Contrats (`C1–C12`, `SPI-1..SPI-4`)

| Élément (`01`) | Portée | `SPEC-*` | `TASK-*` (`refonte/socle`) |
|---|---|---|---|
| **`#1`–`#4`, `#6`–`#8`** | `/gravity` 0-token, `init`, `status`, `doctor`, `update`, `export`/`import`, `help` | `SPEC-CORE-02` | `TASK-CORE-03a` *(done)*, `TASK-CORE-03b` *(done)* |
| **`#5`** | `/gravity dashboard` & MCP App `gravity_dashboard` (`SPI-1`, UI pure-DOM) | `SPEC-CORE-01`, `SPEC-SHARED-01` | `TASK-SHARED-02` *(done)*, `TASK-CORE-01a..02b` *(done)* |
| **`#9`–`#10`** | `ecosystem_install.py`, `audit_ecosystem.py` & `audit_checks.py` | `SPEC-CORE-02` | `TASK-CORE-05` *(done)* |
| **`#11`–`#16`** | `/gravity-architect` nu, `atelier_status`, `init_workspace`, `sync_tracking`, `waves`, skills | `SPEC-GOV-02`, `SPEC-ARCH-01` | `TASK-ARCH-01` *(done)*, `TASK-ARCH-02` *(done)*, `TASK-ARCH-03a` *(done)*, `TASK-ARCH-03b` *(done)* |
| **`#17`–`#23`** | Hooks `PreToolUse`/`PostToolUse`/`SessionStart (off)`/`Stop`, `evo`, `swarm_wave`, `wave_runner`, `evals` | `SPEC-WF-01` | `TASK-WF-01a..04c` *(done)* |
| **`#24`–`#27`** | `SessionStart (off)`, `PreInvocation` (`SPI-2`), `cli.py`, `collector` split, `audits_reader` | `SPEC-SHARED-01`, `SPEC-MET-01` | `TASK-SHARED-02` *(done)*, `TASK-MET-01a..03d` *(done)* |
| **`#28`** | Gouvernance Hot/Warm/Cold `gravity-workshop` | `SPEC-GOV-01`, `SPEC-WS-01` | `TASK-WS-01` *(done)*, `TASK-WS-03` *(done)* |
| **`#29`** | `install.py` (11 flags) & `validate.py --strict` unifiés | `SPEC-SHARED-02`, `SPEC-CORE-02`, `SPEC-ARCH-01`, `SPEC-WF-01`, `SPEC-MET-01` | `TASK-SHARED-03/04` *(done)*, `TASK-CORE-04` *(done)*, `TASK-ARCH-02` *(done)*, `TASK-WF-04a` *(done)*, `TASK-MET-03a` *(done)* |
| **`#30`** | Primitives stdlib `gravity_shared/` & `sync_shared.py` (`SPI-4`) | `SPEC-SHARED-01..03` | `TASK-SHARED-01..05` *(done)* |
| **`C1`–`C12`** | `$GRAVITY_HOME`, `module.json`, `plugin.json`, `modules.json`, `sources.json`, `ateliers.json`, `metrics/`, `workflow/`, `wave_plan_v1`, Workshop, CLI 11 flags, `"python3"` | Toutes `SPEC-*` (`GOV`, `SHARED`, `CORE`, `ARCH`, `WF`, `MET`, `WS`) | `M2–M5` *(done)* |
| **`SPI-1`** | Dashboard Provider SPI (`spi.py` -> `*/scripts/dashboard_provider.py`) | `SPEC-SHARED-03`, `SPEC-CORE-01`, `SPEC-ARCH-01`, `SPEC-WF-01`, `SPEC-MET-01` | `TASK-SHARED-05` *(done)*, `TASK-CORE-01a/b/c` *(done)*, `TASK-ARCH-03b` *(done)*, `TASK-WF-04c` *(done)*, `TASK-MET-02` *(done)* |
| **`SPI-2`** | `capture_policy` dans `module.json` -> `core/modules.json` -> `pre_invocation_metrics` | `SPEC-SHARED-03`, `SPEC-CORE-02`, `SPEC-ARCH-01`, `SPEC-MET-01` | `TASK-SHARED-05` *(done)*, `TASK-CORE-03a` *(done)*, `TASK-ARCH-03b` *(done)*, `TASK-MET-02` *(done)* |
| **`SPI-3`** | Bus `signal_v1` (`$GRAVITY_HOME/signals/session-metrics/<slug>.json`) | `SPEC-SHARED-03`, `SPEC-WF-01`, `SPEC-MET-01` | `TASK-SHARED-05` *(done)*, `TASK-MET-01b` *(done)*, `TASK-MET-02` *(done)*, `TASK-WF-02` *(done)*, `TASK-WF-04c` *(done)* |
| **`SPI-4`** | SSOT `gravity/shared/gravity_shared/` -> `*/plugin/_shared/` + `plugin/.shared_manifest.json` | `SPEC-SHARED-01..03`, `SPEC-CORE-02` | `TASK-SHARED-01..05` *(done)*, `TASK-CORE-05` *(done)*, `TASK-E2E-02` *(done)* |

---

## 4. Traçabilité Modules & Fichiers (`refonte/socle`, 1:1)

### 4.1 `gravity` (M3 `W1–W5` + M4 `W6–W14` + M6 `W16–W17`)
| Module / Fichier | Action | `SPEC-*` | `TASK-*` (Vague) |
|---|---|---|---|
| `.gitattributes` | Créé (`eol=lf`) | `SPEC-GOV-01` | `TASK-WS-02` *(done)* |
| `shared/gravity_shared/{__init__,atomic_io,file_lock,path_safety,hook_runtime}.py` | Créés (SSOT) | `SPEC-SHARED-01` | `TASK-SHARED-01` (`W1` *done*) |
| `shared/gravity_shared/transcript_reader.py` | Créé (SSOT) | `SPEC-SHARED-01` | `TASK-SHARED-02` (`W2` *done*) |
| `shared/gravity_shared/installer_core.py`, `scripts/sync_shared.py` | Créés (SSOT) | `SPEC-SHARED-02` | `TASK-SHARED-03` (`W3` *done*) |
| `shared/gravity_shared/validator_core.py` | Créé + `SPI-1..3` | `SPEC-SHARED-02`, `SPEC-SHARED-03` | `TASK-SHARED-04` (`W4`), `TASK-SHARED-05` (`W5`) *(done)* |
| `shared/gravity_shared/signal_bus.py` | Créé (SSOT) | `SPEC-SHARED-03` | `TASK-SHARED-05` (`W5` *done*) |
| `plugin/dashboard/providers/spi.py` | Créé (`SPI-1`) | `SPEC-CORE-01` | `TASK-CORE-01a` (`W6` *done*) |
| `plugin/dashboard/providers/{__init__,core_provider}.py`, `plugin/dashboard/{__init__,api}.py` | Refondus (`"0/0"`, retrait `get_bridge_state`) | `SPEC-CORE-01` | `TASK-CORE-01a` (`W6` *done*) |
| `plugin/dashboard/providers/{generic_provider,live_provider,live_progress}.py`, `plugin/mcp/{tools_schema,server}.py` | Portés/Refondus | `SPEC-CORE-01` | `TASK-CORE-01b` (`W7` *done*) |
| `plugin/dashboard/providers/bridge_provider.py` | **Supprimé** | `SPEC-CORE-01` | `TASK-CORE-01c` (`W8` *done*) |
| `plugin/mcp/widget_html.py`, `plugin/mcp/ui/{styles,views_js,app_js}.py` | Refondus (`"0/0"`) | `SPEC-CORE-01` | `TASK-CORE-02a` (`W9` *done*) |
| `plugin/dashboard/providers/architect_provider.py` | **Supprimé** | `SPEC-CORE-01` | `TASK-CORE-02a` (`W9` *done*) |
| `plugin/mcp/ui/{__init__,charts_js,live_views_js,metrics_views_js}.py` | Portés (`< 800` L) | `SPEC-CORE-01` | `TASK-CORE-02b` (`W10` *done*) |
| `plugin/dashboard/providers/metrics_provider.py` | **Supprimé** | `SPEC-CORE-01` | `TASK-CORE-02b` (`W10` *done*) |
| `plugin/scripts/init_env.py`, `plugin/core/{doctor,overview,registry}.py`, `plugin/hooks/pre_invocation_gravity.py` | Scindés/Portés | `SPEC-CORE-02` | `TASK-CORE-03a` (`W11` *done*) |
| `plugin/core/{bundle,updater}.py` | Portés (`_shared`) | `SPEC-CORE-02` | `TASK-CORE-03b` (`W12` *done*) |
| `install.py`, `plugin/scripts/validate.py`, `plugin/config/module.json`, `plugin/hooks.json` | Slimmés/Alignés | `SPEC-CORE-02` | `TASK-CORE-04` (`W13` *done*) |
| `plugin/dashboard/providers/workflow_provider.py` | **Supprimé** | `SPEC-CORE-02` | `TASK-CORE-04` (`W13` *done*) |
| `scripts/{audit_ecosystem,audit_checks,ecosystem_install}.py` | Rééquilibrés/Portés | `SPEC-CORE-02` | `TASK-CORE-05` (`W14` *done*) |
| Vérification Python 3.10+ nu, `sync_shared --check`, `audit_ecosystem --strict`, E2E Tiers 1–5 | Validation finale *(done)* | `SPEC-GOV-03` | `TASK-E2E-01` (`W16` *done*), `TASK-E2E-02` (`W17` *done*) |
| `plugin/dashboard/providers/{live_phases,live_provider,live_progress}.py` | Fenêtre `start_step` & ventilation 4 phases Live | `SPEC-UX-03` | `TASK-UX-10` (`W1` *done*, `4e3653a`) |

### 4.2 `gravity-architect` (M2/M4 `W6–W9`)
| Module / Fichier | Action | `SPEC-*` | `TASK-*` (Vague) |
|---|---|---|---|
| `.gitattributes` | Créé (`eol=lf`) | `SPEC-GOV-01` | `TASK-WS-02` *(done)* |
| `plugin/core/io_utils.py`, `plugin/core/waves.py`, `plugin/scripts/atelier_status.py`, `plugin/core/delta.py`, `plugin/templates/{spec,task}-template.md` | Portés & durcis (`Spec source`, `AUD-05-09`) | `SPEC-GOV-02` | `TASK-ARCH-01` (`W6` *done*) |
| `install.py`, `plugin/scripts/validate.py`, `plugin/hooks/pre_invocation_architect.py`, `plugin/hooks.json`, `plugin/plugin.json` | Slimmés/Portés (`_shared`) | `SPEC-ARCH-01` | `TASK-ARCH-02` (`W7` *done*) |
| `plugin/core/{waves,git_collector,renderers}.py`, `plugin/scripts/{init_workspace,sync_tracking}.py` | `wave_name`, WIP `ed9e78e`, `_shared` | `SPEC-ARCH-01` | `TASK-ARCH-03a` (`W8` *done*) |
| `plugin/scripts/dashboard_provider.py`, `plugin/config/module.json` | Créé (`SPI-1`) + `SPI-2` | `SPEC-ARCH-01` | `TASK-ARCH-03b` (`W9` *done*) |
| `plugin/scripts/sync_tracking.py`, `tests/{test_sync_tracking,test_architect_auto_close_and_phases}.py` | Isolation projet/`tempdir` auto-clôture & `data/history.jsonl` | `SPEC-UX-03` | `TASK-UX-12` (`W1` *done*, `44af068`) |

### 4.3 `gravity-workflow` (M5 `W6–W12`, `1cb32d6` *done*)
| Module / Fichier | Action | `SPEC-*` | `TASK-*` (Vague) |
|---|---|---|---|
| `.gitattributes` | Créé (`eol=lf`) | `SPEC-GOV-01` | `TASK-WS-02` *(done)* |
| `plugin/hooks/policy/{python_ast,python_ast_eval,python_ast_imports,python_ast_readonly,python_ast_state,python_ast_flow,python_ast_cands,python_ast_calls}.py` | Scindés (`8` modules `< 650` L) | `SPEC-WF-01` | `TASK-WF-01a` (`W6` *done*) |
| `plugin/hooks/policy/{inline_scripts,js_eval,stdin_inspect}.py` | Scindés (`< 600` L) | `SPEC-WF-01` | `TASK-WF-01b` (`W7` *done*) |
| `plugin/observability/{profile_engine,evo_engine,metrics_signals,state_writer}.py`, `plugin/hooks/stop_session_logger.py` | Scindés/`SPI-3`/`"0/0"`/`_shared` | `SPEC-WF-01` | `TASK-WF-02` (`W8` *done*) |
| `plugin/workflows/{worktree_ops,patch_apply,swarm_wave,wave_runner,review_pipeline}.py` | Scindés/Portés (Snap `EC-6`) | `SPEC-WF-01` | `TASK-WF-03` (`W9` *done*) |
| `install.py`, `plugin/scripts/validate.py`, `plugin/scripts/validators/{base,plugin_validator,workspace_validator}.py` | Slimmés (`_shared`) | `SPEC-WF-01` | `TASK-WF-04a` (`W10` *done*) |
| `plugin/hooks/{pre_tool_guard,post_tool_format,session_start_caveman,safety_policy}.py`, `plugin/hooks/policy/evaluator.py` | Migrés (`_shared.hook_runtime`), `SessionStart` `"enabled": false` | `SPEC-WF-01` | `TASK-WF-04b` (`W11` *done*) |
| `plugin/scripts/dashboard_provider.py`, `plugin/config/module.json`, `plugin/evals/{cases.json,run_suite.py}` | Créé `SPI-1`/Alignés | `SPEC-WF-01` | `TASK-WF-04c` (`W12` *done*) |
| `plugin/hooks/hook_runtime.py` | **Supprimé** | `SPEC-WF-01` | `TASK-WF-04c` (`W12` *done*) |
| `plugin/workflows/{context_pack,swarm_wave,patch_apply}.py`, `plugin/scripts/validators/plugin_validator.py` | Créé/Optimisé (`-U6`, Context Pack AST, briefs `<= 700`, `--verify-summary`) | `SPEC-WF-02` | `TASK-WF-05` (`W1` *done*, `437b42e`) |

### 4.4 `gravity-metrics` (M5 `W6–W12`, `ab17e65` *done*)
| Module / Fichier | Action | `SPEC-*` | `TASK-*` (Vague) |
|---|---|---|---|
| `.gitattributes` | Créé (`eol=lf`) | `SPEC-GOV-01` | `TASK-WS-02` *(done)* |
| `plugin/metrics/{collector,prompt_classifier,transcript_index,agent_tree,milestone_analyzer}.py` | Scindés (`< 750` L) | `SPEC-MET-01` | `TASK-MET-01a` (`W6` *done*) |
| `plugin/metrics/{history,lifecycle,store,technical_signals}.py`, `plugin/config/pricing_catalog.json` | Atomique/Verrou fail-closed/`SPI-3`/Portés | `SPEC-MET-01` | `TASK-MET-01b` (`W7` *done*) |
| `plugin/hooks/{pre_invocation_metrics,session_start_metrics}.py`, `plugin/scripts/dashboard_provider.py`, `plugin/metrics/audits_reader.py`, `plugin/config/module.json` | `SPI-2`, `_shared`, `SPI-1`, RO `audits/agents/`, `SessionStart` `"enabled": false` | `SPEC-MET-01` | `TASK-MET-02` (`W8` *done*) |
| `install.py`, `plugin/scripts/{validate,cli}.py`, `plugin/metrics/{workspace_resolver,__init__}.py` | Slimmés/Portés (`_shared`) | `SPEC-MET-01` | `TASK-MET-03a` (`W9` *done*) |
| `plugin/mcp/{__init__,server,widget_html,ui/__init__,ui/app_js}.py` | **Supprimés** (lot 1) | `SPEC-MET-01` | `TASK-MET-03b` (`W10` *done*) |
| `plugin/mcp/ui/{charts,markdown_view,styles}.py`, `plugin/mcp_config.json`, `plugin/metrics/bridge_links.py` | **Supprimés** (lot 2) | `SPEC-MET-01` | `TASK-MET-03c` (`W11` *done*) |
| `plugin/hooks/hook_runtime.py` | **Supprimé** (`147` L dupliqué) | `SPEC-MET-01` | `TASK-MET-03d` (`W12` *done*) |
| `plugin/hooks/pre_invocation_metrics.py`, `plugin/metrics/{milestone_analyzer,transcript_index}.py` | `pending` Conception RO, `session_meta` démarrage & `has_plan_signal` | `SPEC-UX-03` | `TASK-UX-11` (`W1` *done*, `0e8cc2f`) |

### 4.5 `gravity-workshop` (M2 + M4 `W15`)
| Module / Fichier | Action | `SPEC-*` | `TASK-*` (Vague) |
|---|---|---|---|
| `.gitattributes` | Créé (`eol=lf`, `4d5a18b`) | `SPEC-GOV-01` | `TASK-WS-02` *(done)* |
| `projects.json` v6, `AGENTS.md`, `ECOSYSTEM.md`, `ROADMAP.md`, `tracking/projects/*.md`, `docs/{INDEX,architecture/*,contracts/*,reference/*,workflows/*}.md`, `specs/archive/`, `tasks/archive/` | Assainis & réconciliés (`45a5ee3`) | `SPEC-GOV-01` | `TASK-WS-01` *(done)* |
| `specs/*.md` (`12`), `tasks/*.md` (`35`), `tasks/archive/` (`2`), `tracking/TRACEABILITY.md`, `docs/workflows/anti-drift-gates.md`, `docs/conception/05` § 4.2 | Traçabilité & plans M2–M6 | `SPEC-GOV-01` | M2 Lot 3 *(refonte/socle)* |
| `projects.json`, `ECOSYSTEM.md`, `ROADMAP.md`, `tracking/projects/*.md`, `docs/*.md` | Alignement post-M4 | `SPEC-WS-01` | `TASK-WS-03` (`W15` *done*) |
