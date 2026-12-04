# Durcissement sécurité, performance & contrats de l'écosystème Gravity

- **Spec ID :** `SPEC-AUD-01`
- **Date :** 2026-11-30
- **Statut :** `done`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`, `AC-4`, `AC-5`
- **Projets impactés :** `gravity` | `gravity-metrics` | `gravity-architect` | `gravity-workflow`
- **Tasks :** [`2026-11-30-w1-gravity-dashboard-backend-perf-and-p0.md`](../tasks/2026-11-30-w1-gravity-dashboard-backend-perf-and-p0.md) · [`2026-11-30-w1-metrics-spi-contract-audit-and-hooks.md`](../tasks/2026-11-30-w1-metrics-spi-contract-audit-and-hooks.md) · [`2026-11-30-w1-architect-spi-fastpath-and-isolation.md`](../tasks/2026-11-30-w1-architect-spi-fastpath-and-isolation.md) · [`2026-11-30-w1-workflow-context-pack-hardening.md`](../tasks/2026-11-30-w1-workflow-context-pack-hardening.md) · [`2026-11-30-w4-gravity-core-security-and-audit-perf.md`](../tasks/2026-11-30-w4-gravity-core-security-and-audit-perf.md) · [`2026-11-30-w5-gravity-shared-and-audit-checks.md`](../tasks/2026-11-30-w5-gravity-shared-and-audit-checks.md)

---

## 1. Problème & Critères de succès

L'audit du `2026-11-30` ([`2026-11-30-audit-code-ecosystem.md`](../audits/code/2026-11-30-audit-code-ecosystem.md), verdict `FAIL`) relève **4 P0** côté backend/SPI/compagnons et plusieurs failles P1 de performance, sécurité et fiabilité sur les 4 dépôts plugins.

- **`AC-1` (Perf & exactitude Backend Dashboard `gravity`) :**
  - `live_provider.py` met en cache mémoire `(sig, data, ts)` les appels `live-meta` et `workflow` avec TTL court (`5s`) et passage de `since_signature`, supprime le double appel `resolve_dashboard_provider`, résorbe le thrashing `_WF_CHILD_CACHE` (filtre fraîcheur `brain/` + cache `_read_first_transcript_ts`), ajoute un bucket temporel dans `sig_parts` lorsque des agents sont `active`/`idle` (transition `active → waiting` après `300s`), corrige `summary.cache_hit_pct` sur `sum(input_tokens) + sum(cache_read_tokens)`, et isole correctement `start_step=None` sur capture réutilisée + `archive_only` multi-niveaux dans `live_progress.py` (tout en maintenant chaque module `< 800 L`).
  - `server.py` supprime l'appel mort `get_workflow_state()` dans `open_gravity_dashboard` et parallélise les vues initiales.
- **`AC-2` (Contrats MCP & isolation SPI `gravity`) :**
  - `server.py` et `api.py` préservent `None` vs `""` dans `update-meta` (`label`/`project`/`note`), bloquent précocement `<root_id>:code/` dans `read_metrics_audit`, et appliquent `_enforce_trajectory_budget` aux vues simples (`metrics`, `architect`, `session-detail`) ainsi qu'à `live` et `read_audit`.
  - `spi.py` rend `views=[]` fail-closed, assainit les variables d'environnement des compagnons lors d'un `gravity_home`/`home_dir` isolé, et exclut `phases`/`cycle_phases`/`warnings`/`ateliers` de la troncature `all_list_keys`.
- **`AC-3` (Contrat UI, confinement `audits/` & hooks `gravity-metrics`) :**
  - `gravity-metrics/plugin/scripts/dashboard_provider.py` (`< 800 L`) émet `by_workspace` réel, ajoute `useful_tokens`/`total_tokens` dans `by_project`, expose `max_context_tokens`/`context_alerts_count`/`context_critical_count` dans `_compute_kpis`, honore `ctx.get("gravity_home")` et bloque `<root_id>:code/`.
  - `audits_reader.py::discover_audit_roots` rejette tout symlink/jonction sur les segments parents depuis `ws_path` jusqu'à `audits/agents`.
  - `stop_auto_record.py` n'active `explicit_validation_cmd` que pour des commandes de validation exécutées **après** `last_prod_step` et sorties avec code `0` ; `pre_invocation_metrics.py` décapite les préfixes `quick|standard|deep|unsafe|slow|fast` avant l'évaluation `SPI-2` (`capture_policy`).
- **`AC-4` (Sécurité, justesse & perf Core/`_shared` `gravity`) :**
  - `bundle.py`, `updater.py` et `init_env.py` contrôlent les symlinks via `resolve_gravity_home_raw()` **avant** `.resolve()` + vérifient les sous-dossiers avant `mkdir` ; `bundle.py` borne les décompressions ZIP-bomb et sécurise les écritures atomiques ; `updater.py` utilise `git status --porcelain=v2 --branch` + `fetch` parallèle ; `doctor.py` échappe `$` en PowerShell, génère une étape 3 portable et parallélise les probes `health` SPI-1.
  - `audit_ecosystem.py` honore `--check-installed` même avec `--verify-parallel` et utilise `safe_home_dir()` ; `validator_core.py` et `audit_checks.py` remplacent `rglob("*")` par `os.walk` élagué mono-passe et gèrent `subprocess.TimeoutExpired` ; `installer_core.py` rejette/ignore les symlinks à la copie, supprime `assert` et utilise `_best_effort_remove`.
- **`AC-5` (Durcissement P1 `gravity-architect` & `gravity-workflow`) :**
  - `gravity-architect` : `_scan_code_audits_ro` devient stat-only avant `since_signature`, `clean_md_field` nettoie les backticks déséquilibrés, et `sync_tracking.py` isole `GRAVITY_METRICS_HOME` quand `gemini_home` est passé et vérifie l'appartenance à `active_captures`.
  - `gravity-workflow` : `context_pack.py` supporte les plages virgules, les multi-symboles par puce, les sous-titres `###`, les décorateurs AST, la protection anti-symlink sur `output_path` et ferme les fences Markdown sur troncature ; `swarm_wave.py` supprime l'import mort `BUILDER_HYGIENE_DIRECTIVE` et réutilise `worktree_ops._run_git`.

## 2. Capacités existantes vérifiées
- Le bus `SPI-1..4` (`gravity_shared`, `spi.py`, `dashboard_provider.py`), le vérificateur `waves.py` et la suite `unittest` (`204` tests Core + compagnons) sont déjà en place et 100 % stdlib Python 3.10+.
- Aucune nouvelle dépendance ni nouveau protocole n'est nécessaire : il s'agit de corriger les contrats, caches, garde-fous symlinks et découpages existants.

## 3. Options & Arbitrage

| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Traitement écosystème complet en vagues séquencées (`W1..W5`)** | Résorbe les 4 P0 backend/SPI + les P1 Core/`_shared`/compagnons sans collision `<= 5` fichiers code | 6 tasks réparties sur 4 dépôts | **Retenue** |
| **B — P0 backend uniquement** | Plus court | Laisse subsister les failles symlinks/ZIP-bomb Core et `rglob` lent | Rejetée |

## 4. Architecture retenue
- **Parallélisme maîtrisé (`W1`) :** `TASK-AUD-01..04` traitent en parallèle les 4 dépôts sans collision de fichiers.
- **Séquencement `gravity` (`W2 -> W3 -> W4 -> W5`) :** les vagues UI (`SPEC-UX-04`, `W2–W3`) consomment les nouveaux champs `metrics` de `W1`, puis `W4` (`plugin/core/`, `init_env.py`, `audit_ecosystem.py`) et `W5` (`shared/gravity_shared/` + miroir `_shared` via `sync_shared.py --apply --repos gravity` + `audit_checks.py`) clôturent Core sans conflit sur `gravity`.
- **Fail-closed & `< 800 L` :** `live_progress.py` (`799 L`), `live_provider.py` (`768 L`) et `gravity-metrics/plugin/scripts/dashboard_provider.py` (`787 L`) doivent être compactés/factorisés pour rester strictement `< 800 L`.

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/gravity.md`](../tracking/projects/gravity.md), [`tracking/projects/gravity-metrics.md`](../tracking/projects/gravity-metrics.md), [`tracking/projects/gravity-architect.md`](../tracking/projects/gravity-architect.md), [`tracking/projects/gravity-workflow.md`](../tracking/projects/gravity-workflow.md) et [`docs/contracts/storage-and-signals.md`](../docs/contracts/storage-and-signals.md).
- Invariants : branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, `"python3"` conservé, parité SHA-256 `_shared` propagée en Phase 4 via `sync_shared.py --apply`.

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-AUD-01` | `1` | `gravity` | [`2026-11-30-w1-gravity-dashboard-backend-perf-and-p0.md`](../tasks/2026-11-30-w1-gravity-dashboard-backend-perf-and-p0.md) | Perf Live/startup, budget MCP, `update-meta`, isolation SPI-1 et `live_progress` |
| `TASK-AUD-02` | `1` | `gravity-metrics` | [`2026-11-30-w1-metrics-spi-contract-audit-and-hooks.md`](../tasks/2026-11-30-w1-metrics-spi-contract-audit-and-hooks.md) | Contrat `by_workspace`/pression contexte, confinement `audits/`, `stop_auto_record` & `SPI-2` |
| `TASK-AUD-03` | `1` | `gravity-architect` | [`2026-11-30-w1-architect-spi-fastpath-and-isolation.md`](../tasks/2026-11-30-w1-architect-spi-fastpath-and-isolation.md) | Fast-path `since_signature` stat-only, isolation `sync_tracking` & fix `clean_md_field` |
| `TASK-AUD-04` | `1` | `gravity-workflow` | [`2026-11-30-w1-workflow-context-pack-hardening.md`](../tasks/2026-11-30-w1-workflow-context-pack-hardening.md) | Durcissement parser/AST/fences `context_pack.py` & nettoyage `_run_git` dans `swarm_wave.py` |
| `TASK-AUD-05` | `4` | `gravity` | [`2026-11-30-w4-gravity-core-security-and-audit-perf.md`](../tasks/2026-11-30-w4-gravity-core-security-and-audit-perf.md) | Garde symlinks pré-resolve, plafonds ZIP-bomb, perf git/health, `--verify-parallel` + `--check-installed` |
| `TASK-AUD-06` | `5` | `gravity` | [`2026-11-30-w5-gravity-shared-and-audit-checks.md`](../tasks/2026-11-30-w5-gravity-shared-and-audit-checks.md) | `os.walk` mono-passe, `TimeoutExpired`, durcissement `installer_core` & parité `_shared` |
