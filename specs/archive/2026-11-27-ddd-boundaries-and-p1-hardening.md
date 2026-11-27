# Découplage DDD via `SPI-1` et durcissement `P1` des contrats

- **Spec ID :** `SPEC-ARCH-02`
- **Date :** 2026-11-27
- **Statut :** `done`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`, `AC-4`, `AC-5`
- **Projets impactés :** `gravity` | `gravity-architect` | `gravity-workflow` | `gravity-metrics`
- **Tasks :** [`2026-11-27-w1-architect-spi-health-and-p1.md`](../../tasks/archive/2026-11-27-w1-architect-spi-health-and-p1.md) · [`2026-11-27-w1-metrics-spi-health-and-live-meta.md`](../../tasks/archive/2026-11-27-w1-metrics-spi-health-and-live-meta.md) · [`2026-11-27-w1-workflow-spi-health-and-p1.md`](../../tasks/archive/2026-11-27-w1-workflow-spi-health-and-p1.md) · [`2026-11-27-w2-gravity-doctor-spi-decoupling.md`](../../tasks/archive/2026-11-27-w2-gravity-doctor-spi-decoupling.md) · [`2026-11-27-w3-gravity-live-provider-spi-decoupling.md`](../../tasks/archive/2026-11-27-w3-gravity-live-provider-spi-decoupling.md)

---

## 1. Problème & Critères de succès

L'audit code & architecture du 2026-11-27 ([`2026-11-27-audit-code-ecosystem.md`](../../audits/code/2026-11-27-audit-code-ecosystem.md), constats `CODE-02-1` à `CODE-02-4`, `CODE-02-6`, `CODE-02-10`, `CODE-02-12`, `CODE-02-13`) identifie des fuites résiduelles de *Bounded Contexts* dans `gravity` Core (`doctor.py` et `live_provider.py`), des contournements de `_shared.atomic_io`, un contrôle `expected_branch` fail-open dans `wave_runner.py` et un écart de validation `Task ID` dans `waves.py`.

**Critères d'acceptation :**
- **AC-1 (`gravity` — découplage `doctor` & CLI) :** `plugin/core/doctor.py` ne lit plus directement les fichiers internes de `architect`, `metrics` ou `workflow` (`_inspect_architect_ateliers_ro`, `_inspect_metrics_health_ro`, `_inspect_workflow_health_ro` supprimés) et délègue la santé de chaque module via `SPI-1` (`--view health`, timeout `5s`, repli générique sûr). Supprimer l'import `dashboard.api` depuis `core/doctor.py` (injection `overview_fn` depuis `init_env.py`) et remplacer les `print()` directs de `doctor.py` / `overview.py` par des formateurs retournant `str` vers l'adapteur CLI `init_env.py`.
- **AC-2 (`gravity` — découplage `live_provider` & nettoyage) :** `plugin/dashboard/providers/live_provider.py` consomme la vue `SPI-1` `--view live-meta` de `gravity-metrics` au lieu de lire `<metrics_home>/{active_captures,session_meta}.json`, et n'utilise plus le repli direct `read_workflow_live_c8_ro` sur les fichiers internes de `workflow` (`live_progress.py` allégé). Supprimer le code mort post-SPI-1 (`classify_verdict_tone`, `extract_md_*`) dans `plugin/dashboard/providers/__init__.py`.
- **AC-3 (`gravity-architect`) :** Exposer `--view health` (`SPI-1`) dans `plugin/scripts/dashboard_provider.py` et `plugin/config/module.json` ; déléguer `plugin/core/io_utils.py::write_utf8` à `_shared.atomic_io.write_text_atomic` et `default_architect_home` à `_shared.path_safety.safe_home_dir` ; valider explicitement `Task ID` dans `plugin/core/waves.py::validate_waves` (`Porte 1`) ; ajouter `"scripts/dashboard_provider.py"` à `EXEC_SCRIPTS` dans `install.py`.
- **AC-4 (`gravity-workflow`) :** Exposer `--view health` (`SPI-1`) dans `plugin/scripts/dashboard_provider.py` et `plugin/config/module.json` ; rendre `plugin/workflows/wave_runner.py::_check_expected_branch` strictement **fail-closed** (erreur Git ou `HEAD detached` -> échec, avec re-vérification avant `apply_verified_patch`) ; migrer les écritures de `swarm_wave.py` (`_save_state`, patch) et `patch_apply.py` (`_safe_save_verified_patch`) vers `_shared.atomic_io`.
- **AC-5 (`gravity-metrics` & vérifs globales) :** Exposer `--view health` et `--view live-meta` (`SPI-1`) dans `plugin/scripts/dashboard_provider.py` et `plugin/config/module.json` ; supprimer les 2 blocs `except ImportError:` morts dans `plugin/metrics/collector.py:70-211`. `sync_shared.py --check`, `audit_ecosystem.py --verify-parallel --strict --check-installed` et 100 % des suites unitaires doivent passer.

---

## 2. Capacités existantes vérifiées

- `gravity/plugin/dashboard/providers/spi.py` (`invoke_dashboard_provider`) orchestre déjà les appels sous-processus RO (`shell=False`, validation `plugin_dir` et symlinks `_shared.path_safety`, budget payload).
- Les 3 compagnons implémentent déjà `scripts/dashboard_provider.py` (`--view <nom>`, `--json`) déclaré dans `plugin/config/module.json::dashboard.views`.
- `gravity/shared/gravity_shared/atomic_io.py` (`write_text_atomic`, `write_json_atomic`) et `path_safety.py` (`safe_home_dir`, `is_symlink_or_junction`) sont déjà projetés dans `*/plugin/_shared/`.

---

## 3. Options & Arbitrage

| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Extension pragmatique `SPI-1` (`health` + `live-meta`) + durcissements P1** | Élimine les 3 fuites de *Bounded Contexts* en réutilisant le port `SPI-1` existant (KISS/DRY), 0 nouveau protocole | Exige d'exécuter les compagnons (Vague 1) avant le consommateur `gravity` (Vagues 2–3) | **Retenue** |
| **B — Durcissements P1 uniquement (garder `doctor.py` & `live_provider.py` couplés)** | Moins de fichiers modifiés | Laisse 3 fuites de *Bounded Contexts* et une inversion `core -> dashboard` actives | Rejetée |
| **C — Nouveau contrat `SPI-5` dédié santé/métadonnées séparé de `SPI-1`** | Séparation stricte UI vs diagnostic | Sur-ingénierie (YAGNI) : duplique le registre `module.json` et le dispatcher `spi.py` | Rejetée |

---

## 4. Architecture retenue

### Ports `SPI-1` étendus (`Bounded Contexts`)
- **Contrat `--view health` (`architect`, `metrics`, `workflow`) :**
  - Entrée : `dashboard_provider.py --view health --json` (strictement RO, `0` écriture disque, confinement `_shared.path_safety`).
  - Sortie JSON : `{"ok": true, "status": "OK"|"WARN"|"ERR", "summary": "<texte court>", "warnings": ["..."]}`.
  - Coté Core (`doctor.py` -> `spi.py`, timeout `5s`), si un module tiers ne déclare pas `"health"` dans `dashboard.views`, conserver le repli générique (`home présent` / `home non initialisé`) sans jamais inspecter ses fichiers internes.
- **Contrat `--view live-meta` (`gravity-metrics`) :**
  - Entrée : `dashboard_provider.py --view live-meta --json`.
  - Sortie JSON : `{"ok": true, "active_captures": {...}, "session_meta": {...}, "signature": "<digest>"}`.
  - `gravity/plugin/dashboard/providers/live_provider.py` consomme `--view live-meta` via `spi.py` et interroge `workflow` uniquement via `--view workflow` (repli sûr vide `available: False`, `"0/0"` si indisponible ; suppression de `read_workflow_live_c8_ro`).

### Durcissements P1 & KISS/YAGNI
- **Architecture CLI `gravity` :** `overview.py` et `doctor.py` retournent des structures/chaînes pures (`format_*`) ; `init_env.py` porte exclusivement la lecture d'arguments et l'impression stdout, et injecte `dashboard.api.get_overview` dans `run_dashboard_diagnostic` (suppression du cycle `core -> dashboard`).
- **Intégrité I/O & garde-fous :** `gravity-architect/plugin/core/io_utils.py::write_utf8` et `gravity-workflow/plugin/workflows/{swarm_wave,patch_apply}.py` passent intégralement par `_shared.atomic_io`. `wave_runner.py::_check_expected_branch` aligne sa politique fail-closed sur `swarm_wave.py`. `waves.py::validate_waves` vérifie explicitement `task_id` (`Task ID` non vide).
- **KISS/YAGNI assumé :** ne pas extraire d'interfaces abstraites pour les scripts linéaires de `gravity-metrics` (`agent_tree.py`, `milestone_analyzer.py`) ni pour `bundle.py` (export/import transverse) sans second adapteur prouvé.

---

## 5. Impacts & Invariants vérifiés

- Contrôle effectué contre [`tracking/projects/_TEMPLATE.md`](../../tracking/projects/_TEMPLATE.md), [`tracking/antigravity/IMPACT.md`](../../tracking/antigravity/IMPACT.md) et [`docs/conception/00-INDEX.md`](../../docs/conception/00-INDEX.md).
- Respect strict de `MAX_CODE_FILES_PER_TASK = 5` et `<= 1` task par dépôt et par vague (`3` vagues séquencées : Vague 1 fournisseurs SPI + P1 compagnons, Vague 2 `doctor`/`init_env` Core, Vague 3 `live_provider` Core).
- 100 % bibliothèque standard Python 3.10+, parité Linux/Windows (`_shared.atomic_io`, `_shared.path_safety`), zéro fichier `> 800` L.

---

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-ARCH-02a` | `1` | `gravity-architect` | [`2026-11-27-w1-architect-spi-health-and-p1.md`](../../tasks/archive/2026-11-27-w1-architect-spi-health-and-p1.md) | Vue SPI-1 `health` (`dashboard_provider.py`, `module.json`), `io_utils.py` (`_shared.atomic_io`, `safe_home_dir`), `waves.py` (`task_id`), `install.py` (`EXEC_SCRIPTS`) — `5` fichiers code/JSON |
| `TASK-ARCH-02b` | `1` | `gravity-metrics` | [`2026-11-27-w1-metrics-spi-health-and-live-meta.md`](../../tasks/archive/2026-11-27-w1-metrics-spi-health-and-live-meta.md) | Vues SPI-1 `health` + `live-meta` (`dashboard_provider.py`, `module.json`), suppression blocs `except ImportError:` morts (`collector.py`) — `3` fichiers code/JSON |
| `TASK-ARCH-02c` | `1` | `gravity-workflow` | [`2026-11-27-w1-workflow-spi-health-and-p1.md`](../../tasks/archive/2026-11-27-w1-workflow-spi-health-and-p1.md) | Vue SPI-1 `health` (`dashboard_provider.py`, `module.json`), `wave_runner.py` fail-closed `expected_branch`, `swarm_wave.py` + `patch_apply.py` (`_shared.atomic_io`) — `5` fichiers code/JSON |
| `TASK-ARCH-02d` | `2` | `gravity` | [`2026-11-27-w2-gravity-doctor-spi-decoupling.md`](../../tasks/archive/2026-11-27-w2-gravity-doctor-spi-decoupling.md) | `doctor.py` (délégation SPI-1 `health`, retrait lectures 3 contextes et inversion `core -> dashboard`), `overview.py` (`format_*`), `init_env.py` (adapteur CLI) — `3` fichiers code *(dép. W1)* |
| `TASK-ARCH-02e` | `3` | `gravity` | [`2026-11-27-w3-gravity-live-provider-spi-decoupling.md`](../../tasks/archive/2026-11-27-w3-gravity-live-provider-spi-decoupling.md) | `live_provider.py` (consommation `live-meta`), `live_progress.py` (retrait `read_workflow_live_c8_ro`), `providers/__init__.py` (retrait code mort) — `3` fichiers code *(dép. W2)* |
