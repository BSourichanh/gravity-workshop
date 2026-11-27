# Audit Code & Architecture — ecosystem

- **Date :** 2026-11-27
- **Cible :** `ecosystem` (`gravity-workshop`, `gravity`, `gravity-architect`, `gravity-workflow`, `gravity-metrics`)
- **Branche & Commit :** `main` @ `2f3b4a8` (`gravity-workshop`) · `dev` @ `ea80514` (`gravity`) · `dev` @ `ca37891` (`gravity-architect`) · `dev` @ `9d38947` (`gravity-workflow`) · `dev` @ `aa5b2b6` (`gravity-metrics`)
- **Périmètre :** *Lecture seule — dépôts, documentation Hot/Warm/Cold, contrats `SPI-1..4`, frontières Hexagonal/DDD, `sync_shared.py --check`, `audit_ecosystem.py --verify-parallel --strict --check-installed` et `atelier_status.py`.*
- **Verdict :** `WARN` *(0 P0 / 6 P1 / 8 P2)*

---

## 1. Inventaire dépôts / branches / commits & versions

| Projet | Branche active | Commit (`HEAD`) | Version manifeste | Tag (`main`) | État |
|---|---|---|---|---|---|
| `gravity-workshop` | `main` | `2f3b4a8` | N/A *(atelier privé)* | `main` (`2f3b4a8`) | `OK` *(specs `SPEC-DOC-01`/`SPEC-MET-06` archivées)* |
| `gravity` | `dev` | `ea80514` | `0.3.0` | `v0.3.0` (`cfde38e`) | `OK+INST` *(`+2` commits post-`main`)* |
| `gravity-architect` | `dev` | `ca37891` | `0.5.1` | `v0.5.1` (`9a77eac`) | `OK+INST` *(`+1` commit post-`main`)* |
| `gravity-workflow` | `dev` | `9d38947` | `0.4.0` | `v0.4.0` (`b3b1b89`) | `OK+INST` *(`+1` commit post-`main`)* |
| `gravity-metrics` | `dev` | `aa5b2b6` | `0.5.1` | `v0.5.1` (`98d9bc5`) | `OK+INST` *(`+2` commits post-`main`)* |

---

## 2. Qualité d'ingénierie (KISS / YAGNI / DRY / SOLID / CUPID)

- **Lisibilité & découpage :** `0` fichier de production `> 800` lignes sur les 4 dépôts plugins (`max = 742 L` dans `../gravity/scripts/audit_ecosystem.py`, `max = 731 L` dans `../gravity-workflow/plugin/hooks/policy/shell_parser.py`, `max = 711 L` dans `../gravity-metrics/plugin/metrics/prompt_classifier.py`, `max = 625 L` dans `../gravity-architect/plugin/core/waves.py`).
- **Duplication & complexité :**
  - `../gravity-architect/plugin/core/io_utils.py::write_utf8` (`L62-L82`) réimplémente `NamedTemporaryFile` + `os.replace` sans `fsync` ni retry Windows `WinError 5/32/33`, au lieu d'utiliser `_shared.atomic_io.write_text_atomic`.
  - `_run_git` est redéfini dans `../gravity-workflow/plugin/workflows/swarm_wave.py:55-59` et `wave_runner.py:243-246` appelle `subprocess.run` directement au lieu de réutiliser `worktree_ops._run_git`.
  - `../gravity-metrics/plugin/metrics/collector.py:70-211` conserve deux blocs `except ImportError:` morts dupliquant `technical_signals` et `workspace_resolver`.
  - `../gravity/plugin/dashboard/providers/__init__.py:22-34,250-315` conserve des helpers Markdown morts (`classify_verdict_tone`, `extract_md_*`) depuis le retrait des anciens providers.
- **Frontières domaine & découplage (Hexagonal / DDD pragmatique) :**
  - **Conformes :** le *Shared Kernel* `../gravity/shared/gravity_shared/` (`9` modules, 100 % stdlib, `0` import depuis `plugin/`) et la projection RO `*/plugin/_shared/` (`SPI-4`) sont propres ; `SPI-1` (`api.py` + `spi.py` -> `*/scripts/dashboard_provider.py`), `SPI-2` (`pre_invocation_metrics.py` -> `capture_policy` dans `core/modules.json`) et `SPI-3` (`store.py` -> `_shared.signal_bus` -> `metrics_signals.py`) sont actifs.
  - **Fuites inter-contextes :** `../gravity/plugin/core/doctor.py:225-415` inspecte directement les fichiers internes des 3 contextes bornés (`architect/ateliers.json`, `metrics/data/history.jsonl`, `workflow/{hooks.json,live_workspaces.json,live_state.json,runs.jsonl}`), importe `dashboard.api` depuis `core/` (`L493`, inversion de couche) et appelle `print()` directement (`L174-196, L509-531`, idem `overview.py:94-124`). `../gravity/plugin/dashboard/providers/live_provider.py:506-510` lit directement `metrics/{active_captures,session_meta}.json` et `live_progress.py:467-535` lit directement `workflow/{live_workspaces,live_state}.json` en repli SPI-1.
  - **Frontières domaine / I/O poreuses (KISS/YAGNI à arbitrer) :** dans `../gravity-metrics/plugin/metrics/`, seul `technical_signals.py` (et `formatters.py`) est 100 % sans I/O ; `agent_tree.py`, `milestone_analyzer.py` et `prompt_classifier.py:333-423` (lecture directe `profile.json` du contexte `workflow`) mêlent règles métier et FS. Dans `../gravity-architect/plugin/core/`, `waves.py` embarque son CLI (`main()`) et `delta.py`/`watches.py`/`renderers.py` mêlent calcul et I/O direct. Cycle d'import lazy `profile_engine.py` ↔ `evo_engine.py` dans `../gravity-workflow/plugin/observability/`.

---

## 3. Invariants & contrats (`config/module.json`, `plugin.json`, séparation Hot / Cold)

- **Manifeste & contrat module :** les 4 `plugin/plugin.json` (9 champs officiels) et `plugin/config/module.json` (`schema_version: 1`) passent `validate.py --strict` et `agy plugin validate ./plugin --strict`. `SPEC-DOC-01` (`AC-1..AC-5`) est livré avec parité byte-à-byte 100 % entre `gravity-workshop/{specs,tasks,audits/code,tracking/projects}/_TEMPLATE.md` et `../gravity-architect/plugin/templates/`, ainsi qu'entre `../gravity-workflow/plugin/templates/` et `workspace-template/`.
- **Séparation Hot / Cold & vagues (`tasks/`) :** budgets Hot/Warm respectés (`AGENTS.md` `2 432/2 500` o, `ECOSYSTEM.md` `4 656/6 000` o, `tracking/projects/*.md` `<= 3 145/3 500` o, `IMPACT.md` `4 434/6 000` o, Warm `docs/**/*.md <= 3 900/4 000` o, `AGENTS.md` plugins `1 557–2 079` o).
- **Écarts contrats & incohérences documentaires :**
  - Contradiction `SPI-3` : `docs/contracts/storage-and-signals.md:37`, `docs/architecture/known-tech-debt.md:25` et `../gravity-workflow/docs/modes-and-routing.md:71` documentent un repli RO `history.jsonl` absent de `metrics_signals.py`.
  - `docs/contracts/wave-execution-contract.md:34` exige `Task ID` dans `waves.py::validate_waves`, non vérifié dans `../gravity-architect/plugin/core/waves.py:341-373`.
  - `docs/reference/symbol-map.md:36` place `widget_html.py` sous `plugin/mcp/ui/` au lieu de `plugin/mcp/widget_html.py` ; `docs/architecture/module-registry-and-ui.md:47` attribue un appel direct `cli.py --json (20s)` à `gravity_metrics_action` au lieu du routage `SPI-1` (`15s`).
  - `tracking/projects/*.md` indiquent `Post-M6 (main @ <hash>)` avec des hashes erronés alors que les évolutions `SPEC-DOC-01`/`SPEC-MET-06` vivent sur `dev`.
  - Mentions résiduelles `refonte/socle` dans les docs/templates atelier après fusion `M6`, modèle 2 couches dans `templates/repo-standard.md`, et docs publiques pré-M4 dans `../gravity/docs/`, `../gravity-workflow/docs/safety-and-hooks.md`, `../gravity-architect` (`handoff`) et `../gravity-metrics` (`plugin.json`, `SKILL.md`).

---

## 4. Sécurité, hygiène & tests (stdlib, UTF-8, LF)

- **Dépendances & sûreté :** 100 % bibliothèque standard Python 3.10+, zéro `shell=True`, confinement symlinks/jonctions `_shared.path_safety` et `audits/agents/` vérifié. Point P1 : `../gravity-workflow/plugin/workflows/wave_runner.py:239-253` (`_check_expected_branch`) est fail-open sur erreur Git ou `HEAD detached`, contrairement à `swarm_wave.py:62-72`.
- **Encodage & vérifications :** UTF-8 sans BOM et LF vérifiés ; `sync_shared.py --check` (`4/4 ok`), `audit_ecosystem.py --verify-parallel --strict` (`4/4 PASS`, `12/12` vérifs OK), `audit_ecosystem.py --strict --check-installed` (`4/4 PASS`, `OK+INST`, `rules_cumul=1 567 o`), `atelier_status.py` (`0` alerte).

---

## 5. Constats `CODE-02-N` (`P0` / `P1` / `P2`)

| ID | Sévérité | Fichier / Symbole | Constat factuel | Action recommandée |
|---|---|---|---|---|
| `CODE-02-1` | `P1` | `../gravity/plugin/core/doctor.py:225-415,493` & `overview.py:94-124` | Lit directement les stockages `architect`/`metrics`/`workflow`, importe `dashboard.api` depuis `core/` et appelle `print()` directement. | Déléguer via vue `SPI-1` `health`, injecter `overview_fn` depuis `init_env.py` et retourner `str` (`SPEC-ARCH-02`). |
| `CODE-02-2` | `P1` | `../gravity/plugin/dashboard/providers/live_provider.py:506-510` & `live_progress.py:467-535` | Lit directement `metrics/{active_captures,session_meta}.json` et `workflow/{live_workspaces,live_state}.json` en repli SPI-1. | Exposer `--view live-meta` sur `gravity-metrics` et supprimer `read_workflow_live_c8_ro` (`SPEC-ARCH-02`). |
| `CODE-02-3` | `P1` | `../gravity-architect/plugin/core/io_utils.py:62-82,204` | `write_utf8` réimplémente l'écriture atomique sans `fsync` ni retry Windows ; `default_architect_home` contourne `safe_home_dir`. | Déléguer à `_shared.atomic_io.write_text_atomic` et `_shared.path_safety.safe_home_dir` (`SPEC-ARCH-02`). |
| `CODE-02-4` | `P1` | `../gravity-workflow/plugin/workflows/wave_runner.py:239-253` & `swarm_wave.py:171-173,302` / `patch_apply.py:97-98` | `_check_expected_branch` est fail-open sur erreur Git / `HEAD detached` ; écritures state/patch non atomiques. | Rendre `_check_expected_branch` fail-closed (+ re-vérif avant apply) et utiliser `_shared.atomic_io` (`SPEC-ARCH-02`). |
| `CODE-02-5` | `P1` | `docs/contracts/storage-and-signals.md:37`, `docs/architecture/known-tech-debt.md:25`, `../gravity-workflow/docs/{modes-and-routing.md:71,safety-and-hooks.md:15,34-43}` | Contradictions doc ↔ code : faux repli `history.jsonl` dans `metrics_signals.py`, « 7 sous-modules » `policy/` (réel 16), hooks décrits pré-v0.3.0. | Aligner les fiches `gravity-workshop` et les docs `gravity-workflow` sur l'état réel (`SPEC-DOC-02`). |
| `CODE-02-6` | `P1` | `tracking/projects/*.md`, `docs/reference/symbol-map.md:36`, `docs/architecture/module-registry-and-ui.md:47`, `docs/contracts/wave-execution-contract.md:34` & `../gravity-architect/plugin/core/waves.py:341-373` | Hashes/branches faux (`main` vs `dev`), mauvais chemin `widget_html.py`, route `gravity_metrics_action` (`SPI-1` 15s), `Task ID` non vérifié dans `waves.py`. | Corriger les docs atelier (`SPEC-DOC-02`) et valider explicitement `task_id` dans `waves.py::validate_waves` (`SPEC-ARCH-02`). |
| `CODE-02-7` | `P2` | `AGENTS.md`, `docs/workflows/lifecycle-4-phases.md`, `docs/contracts/wave-execution-contract.md`, `tasks/_TEMPLATE.md`, `projects.json`, `../gravity-architect/plugin/templates/task-template.md`, `../gravity-metrics/AGENTS.md:9` | Références actives à `refonte/socle` après clôture `M6` alors que le travail courant vit sur `dev`. | Basculer la branche de travail active sur `dev` (`SPEC-DOC-02`). |
| `CODE-02-8` | `P2` | `templates/repo-standard.md:26-27,47-58` & `docs/INDEX.md:47-60` | `repo-standard.md` décrit un modèle 2 couches (Hot/Cold sans Warm), `Python 3` et `sidecar.json` ; `anti-drift-gates` absent du Mermaid `docs/INDEX.md`. | Aligner sur 3 couches + Python 3.10+ sans `sidecar.json` et compléter le Mermaid (`SPEC-DOC-02`). |
| `CODE-02-9` | `P2` | `../gravity/docs/{architecture,module-contract,roadmap,README,repo-standard}.md` & `../gravity/{AGENTS.md,plugin/plugin.json,plugin/rules/AGENTS.md,plugin/skills/gravity/SKILL.md}` | Sections/versions obsolètes pré-M4 (`v0.1.0`/`v0.2.0`, `transition-mcp`/`sidecar`, `cost-telemetry`, omission `SPI-1`/`SPI-2`, `export`/`import`). | Rafraîchir les docs et métadonnées `gravity` (`SPEC-DOC-02`). |
| `CODE-02-10` | `P2` | `../gravity-architect/{AGENTS.md,plugin/rules/AGENTS.md,plugin/templates/{spec,task,impact}-template.md,install.py:20-26}` | Reliquats `handoff`, templates génériques liés à `00-INDEX.md` / `gravity-workshop`, `dashboard_provider.py` absent d'`EXEC_SCRIPTS`. | Nettoyer docs/templates (`SPEC-DOC-02`) et compléter `EXEC_SCRIPTS` (`SPEC-ARCH-02`). |
| `CODE-02-11` | `P2` | `../gravity-metrics/{plugin/plugin.json,plugin/config/module.json,README.md,plugin/README.md,SKILL.md,CHANGELOG.md}` | Description widget MCP App obsolète, prompt RO ambigu, `mode auto` vs `evo`, `--purge-state`/`--if-exists` manquants, double `### Changed`. | Aligner manifestes, guides CLI et `CHANGELOG.md` (`SPEC-DOC-02`). |
| `CODE-02-12` | `P2` | `../gravity-metrics/plugin/metrics/{collector,agent_tree,milestone_analyzer,prompt_classifier}.py` | 2 blocs `except ImportError:` morts (`collector.py:70-211`) ; lecture directe `profile.json` workflow (`prompt_classifier.py:333-423`). | Supprimer les blocs morts dans `collector.py` (`SPEC-ARCH-02`) ; conserver le reste sous KISS/YAGNI. |
| `CODE-02-13` | `P2` | `../gravity/plugin/dashboard/providers/__init__.py:22-34,250-315` & `plugin/core/bundle.py:250-289` | Code mort post-SPI-1 (`classify_verdict_tone`, `extract_md_*`) et couplage schéma backup/restore `bundle.py`. | Supprimer le code mort dans `providers/__init__.py` (`SPEC-ARCH-02`). |
| `CODE-02-14` | `P2` | `../gravity-workflow/plugin/observability/{profile_engine,evo_engine}.py` & `docs/architecture.md:43,100` | Cycle d'import lazy `profile_engine <-> evo_engine` ; `docs/architecture.md` ne liste que 4/8 modules `python_ast*.py` et omet Hexagonal/DDD sur `06`. | Mettre à jour `docs/architecture.md` (`SPEC-DOC-02`). |

---

## 6. Plan d'actions priorisé

1. **P0 (bloquant) :** Aucun constat bloquant immédiat (`sync_shared.py --check`, `audit_ecosystem.py --strict --verify-parallel`, `unittest` et `--check-installed` sont 100 % verts).
2. **P1 (important) :**
   - Traiter la cohérence documentaire et les contradictions doc ↔ code (`CODE-02-5`, `CODE-02-6`) dans la spec [`2026-11-27-docs-consistency-and-dev-alignment.md`](../../specs/2026-11-27-docs-consistency-and-dev-alignment.md) (`SPEC-DOC-02`).
   - Traiter les fuites de *Bounded Contexts* (`doctor.py`, `live_provider.py`), les écritures atomiques (`io_utils.py`, `swarm_wave.py`, `patch_apply.py`), `wave_runner.py` fail-closed et `waves.py` (`task_id`) dans la spec [`2026-11-27-ddd-boundaries-and-p1-hardening.md`](../../specs/2026-11-27-ddd-boundaries-and-p1-hardening.md) (`SPEC-ARCH-02`).
3. **P2 (amélioration) :** Résorber les dérives documentaires résiduelles (`refonte/socle` -> `dev`, `templates/repo-standard.md`, docs publiques des 4 plugins) via `SPEC-DOC-02` et nettoyer le code mort (`collector.py`, `providers/__init__.py`) + `EXEC_SCRIPTS` via `SPEC-ARCH-02`.
