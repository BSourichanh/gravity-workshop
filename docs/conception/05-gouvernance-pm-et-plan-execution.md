# 05 — Gouvernance PM conventionnelle, anti-dérive IA et plan d'exécution M2–M6

> **Document :** `docs/conception/05-gouvernance-pm-et-plan-execution.md` · **Statut :** Référentiel normatif (Milestone M1)  
> **Exigences couvertes :** `R2`, `R3`, `R4`, `AC-1`, `AC-2`, `AC-3`, `AC-4`, `AC-5`, `AC-6`  
> **Documents associés :** [`00-INDEX.md`](00-INDEX.md) · [`01-cahier-des-charges.md`](01-cahier-des-charges.md) · [`02-userflows.md`](02-userflows.md) · [`03-architecture-et-diagrammes.md`](03-architecture-et-diagrammes.md) · [`04-arbitrage-architecture-depots.md`](04-arbitrage-architecture-depots.md)

---

## 1. Architecture PM conventionnelle Hot / Warm / Cold (`R2`)

La gouvernance PM s'appuie sur le socle existant assaini de `gravity-workshop` ([`AGENTS.md`](../../AGENTS.md), [`projects.json`](../../projects.json), [`templates/repo-standard.md`](../../templates/repo-standard.md), [`specs/_TEMPLATE.md`](../../specs/_TEMPLATE.md), [`tasks/_TEMPLATE.md`](../../tasks/_TEMPLATE.md)) et de `gravity-architect`, structuré en **3 couches** avec plafonds stricts en **octets UTF-8** :

| Couche | Rôle dans le cycle IA | Artefacts normatifs | Plafond UTF-8 strict | État baseline & action M2 |
|---|---|---|---|---|
| **Hot** *(chargée en contexte actif)* | Règles de travail, état courant, specs/tâches en cours, contrats critiques | `gravity-workshop/AGENTS.md` | **`<= 2 500` B** | Solide (`< 2 500` B) ; figer règle ouverture mono-workspace |
| **Hot** | Règles locales des 4 dépôts produits (`*/AGENTS.md`) | `*/AGENTS.md` (3 sections `##`) | **`<= 1 600` B** *(modèle)* / `<= 2 500` B max | Conserver 3 sections `##`, zéro spec transverse |
| **Hot** | Règles plugins installées (`*/plugin/rules/AGENTS.md`) | `rules/AGENTS.md` | **`<= 600` B** (`<= 1 000` B pour `gravity-workflow`) | Contrôlé par `audit_ecosystem.py` |
| **Hot** | Carte globale de l'écosystème | [`ECOSYSTEM.md`](../../ECOSYSTEM.md) | **`<= 6 000` B** | **Dépassement avéré (`6 701` B sur `main`/`refonte/conception`, `8 288` B sur `archive/pre-refonte-wip`)** -> compacter `<= 6 000` B en M2 (`TASK-WS-01`) |
| **Hot** | Fiches synthétiques des 4 dépôts produits | `tracking/projects/*.md` | **`<= 3 500` B / fiche** | **Dépassement avéré sur `archive/pre-refonte-wip` (`gravity-workflow.md` `3 691` B vs `3 333` B sur `main`/`refonte/conception`)** -> compacter `<= 3 500` B en M2 |
| **Hot** | Veille plateforme & matrice d'impact | [`tracking/antigravity/IMPACT.md`](../../tracking/antigravity/IMPACT.md) | **`<= 6 000` B** | Conforme (`< 6 000` B) |
| **Hot** | Spécifications et tâches actives | `specs/*.md`, `tasks/*.md` | `<= 5` fichiers code/tâche | Archiver `2026-11-23-backlog-idees-v0.3.md` et réconcilier les `9` tâches `ready` orphelines |
| **Warm** *(lue à la demande)* | Conception complète, fiches architecture, contrats et workflows | `docs/conception/00..05.md`, `docs/{INDEX,architecture,contracts,workflows,reference}/*.md` | **`<= 4 000` B / fiche** *(fiches techniques `docs/*` hors dossier `conception/`)* | Réintégrer sélectivement les 9 fiches Warm depuis `archive/pre-refonte-wip` en M2/M4 |
| **Cold** *(historique immutable)* | Archives fermées, audits séparés, snapshots bruts | `specs/archive/`, `tasks/archive/`, `audits/code/`, `audits/agents/`, `tracking/antigravity/releases/` | Hors budget Hot | `audits/code/` (Architect RO) strictement isolé de `audits/agents/` (Metrics RO) |

### Règles de format des artefacts PM (`specs/` & `tasks/`)

- **Identifiant canonique de spec (`SPEC-<DOMAINE>-<NN>`) :** chaque fichier `specs/YYYY-MM-DD-<slug>.md` déclare `- **Spec ID :** SPEC-<DOMAINE>-<NN>`, `- **Statut :** draft | validated | superseded`, `- **Critères d'acceptation :** AC-*` et la table de découpage en `TASK-*`.
- **Identifiant canonique de tâche (`TASK-<DOMAINE>-<NN>`) :** chaque fichier `tasks/YYYY-MM-DD-wN-<repo>-<slug>.md` déclare obligatoirement `- **Task ID :**`, `- **Spec ID :**`, `- **Spec source :** specs/YYYY-MM-DD-<slug>.md`, `- **Acceptance Criteria Covered :**`, `- **Vague :**`, `- **Dépôt cible :**`, `- **Branche attendue :**`, `- **Dépendances :**`, `- **Profil workflow :**` et `- **Ancres exactes :**` (`chemin::symbole ~Ln`).
- **Descriptions de skills & manifestes :** `SKILL.md` description `<= 160` caractères ; `plugin.json` `description <= 160` caractères et `suggestedPrompts` de longueur exacte `3` (`<= 100` caractères chacun).

---

## 2. Les 6 portes déterministes anti-dérive IA (`R2`)

Pour empêcher l'IA de contourner les plans, d'inventer des périmètres ou de laisser des tâches périmées, **6 portes mécaniques fail-closed** s'enchaînent de la spécification à la release :

| # | Porte anti-dérive | Mécanisme vérifiable & fichiers d'ancrage | Condition de blocage (fail-closed) |
|---|---|---|---|
| **1** | **Traçabilité `Spec -> Task -> Wave` obligatoire** | `gravity-architect/plugin/core/io_utils.py::parse_artifact_file` + `core/waves.py::validate_waves` (`SPEC-GOV-02`, `TASK-ARCH-01`). Templates mis à jour : `specs/_TEMPLATE.md`, `tasks/_TEMPLATE.md`. | `waves.py --check-waves` rejette (`exit 1`, aucun `wave_plan_v1`) si `Spec ID` ou `Spec source` est absent, si le fichier spec n'existe pas, si son statut `!= validated`, si `Acceptance Criteria Covered` est vide, ou si une dépendance est cyclique / manquante. |
| **2** | **Périmètre borné & posture RO stricte sur le code produit** | `waves.py` + `gravity-workshop/AGENTS.md` + `swarm_wave.py`. | Rejet si `> 5` fichiers code (hors `tests/` et docs), si `> 1` tâche par dépôt et par vague, si deux tâches d'une même vague partagent un `target_files`, ou si les ancres `::`/`~L` manquent. Zéro édition directe des dépôts produits depuis `gravity-workshop` (y compris `CHANGELOG.md [Unreleased]`, édité uniquement en worktree). |
| **3** | **Ouverture mono-workspace & budgets Hot bloquants** | Règle d'exploitation dans `gravity-workshop/AGENTS.md` + `sync_tracking.py --check` + `audit_ecosystem.py` + `projects.json` (`hot_budgets`). | Interdiction d'ouvrir les 5 dépôts simultanément en multi-root (évite le chargement simultané de `8` `AGENTS.md`/`rules/AGENTS.md` dans les `20k` tokens de `defaultRulesBudget`). Blocage CI/audit si `ECOSYSTEM.md > 6 000 B`, `tracking/projects/*.md > 3 500 B`, `AGENTS.md > 2 500 B` ou `IMPACT.md > 6 000 B`. |
| **4** | **Commits traçables & garde contre tâches `ready` périmées (`AUD-05-09`)** | Conventional Commits `[TASK-<ID>]` / `SPEC-<ID>` + `atelier_status.py` + `audit_ecosystem.py`. | Détection automatique des tâches au statut `ready` dont les fichiers/commits sont déjà appliqués ou dont la spec est archivée (`AUD-05-09`). En M2 (`TASK-WS-01`), assainissement explicite de `specs/2026-11-23-backlog-idees-v0.3.md` (refs retirées `gravity-bridge`, `handoffs/`, `/gravity backup`, `collector.py 3078 L`) et réconciliation des `9` tâches `ready` en suspens (`2026-11-25-live-workflow-*`, `2026-11-26-product-docs-en-dry-ai-*`). |
| **5** | **Vérification à froid indépendante & audit écosystème strict** | Reviewer `/swarm` (`0 fork`, *Preuve ou Silence*) + `sync_shared.py --check` + `audit_ecosystem.py --verify-parallel --strict --check-installed` (`TASK-CORE-05`). | Rejet automatique si verdict reviewer `BLOCKER`/`MAJOR`, si `sync_shared.py --check` détecte un écart SHA-256, si un fichier `plugin/*.py` (hors exemption documentée `plugin/mcp/ui/*.py`) dépasse `1 500` L (`FAIL`) ou `800` L (`WARN --strict`), ou si `--check-installed` diverge. |
| **6** | **Points de contrôle humains bornés** | Orchestrateur Phase 2 -> Phase 3 + Phase 4 Release. | Exactement **1** approbation humaine explicite avant le lancement de la production (`RequestFeedback=True` / `ask_question`), puis **1** accord humain explicite obligatoire avant tout `merge -> main` et création de tag `vX.Y.Z`. |

---

## 3. Référence Git `R3-prep` et workflow base propre (`M2–M6`)

### 3.1 Inventaire figé de préservation M1 Part A (`R3`)

Toutes les modifications antérieures sont préservées de manière immuable avant toute ligne de refonte :

| Dépôt | Branche active actuelle | Base propre `main` | Snapshot `dev` (`archive/pre-refonte-dev`) | Snapshot WIP (`archive/pre-refonte-wip`) | Remarques R3 |
|---|---|---|---|---|---|
| `gravity` | `main` (`b7995a4`) | `b7995a4` (`v0.3.0`) | `854114e` (`+22` commits) | Aucun WIP (`0` sale) | Prêt pour branche `refonte/socle` depuis `main` |
| `gravity-workflow` | `main` (`658d8b9`) | `658d8b9` (`v0.4.0`) | `cab1056` (`+13` commits) | Aucun WIP (`0` sale) | Prêt pour branche `refonte/socle` depuis `main` |
| `gravity-metrics` | `main` (`773f4c6`) | `773f4c6` (`v0.5.1`) | `94bf14c` (`+16` commits) | Aucun WIP (`0` sale) | Prêt pour branche `refonte/socle` depuis `main` |
| `gravity-architect` | `main` (`d1dc3c9`) | `d1dc3c9` (`v0.5.1`) | `673a582` (`+14` commits) | `ed9e78e` (`12` fichiers : `11 M`, `1 D`) | Liens directs `CHANGELOG.md` + retrait `archives-readme.md` portés en M4 (`TASK-ARCH-03`) |
| `gravity-workshop` | `refonte/conception` (`c8ece1b` + commit M1) | `c8ece1b` (`archive/pre-refonte-main`, ancêtre `origin/main` `6dfabb1`) | N/A | `83a8a7e` (`40` chemins : `11 M`, `11 D`, `18 ??`) | `tracking/snapshots/` (`5` fichiers ignorés) préservé intact |

### 3.2 Protocole Git base propre (`R3` / `AC-3`)

1. **Interdiction absolue de réécriture :** les branches `archive/pre-refonte-dev`, `archive/pre-refonte-wip` et `archive/pre-refonte-main` sont en **lecture seule définitive** (`git branch -D`, `git push --force` et `git rebase` sur ces refs sont strictement interdits).
2. **Clôture M1 sur `gravity-workshop` :** après validation du dossier `docs/conception/00..05` sur `refonte/conception`, fusion propre sur `main` (sur accord humain ou porte M1), puis création des artefacts M2 sur branche dédiée `refonte/pm-m2` (ou intégration directe tracée sur `refonte/conception` -> `main`).
3. **Ouverture des branches propres `refonte/socle` (M2, `TASK-WS-02`) :** sur chacun des 4 dépôts de code (`gravity`, `gravity-workflow`, `gravity-metrics`, `gravity-architect`), créer `git checkout -b refonte/socle main` depuis `main` propre (`v0.3.0`, `v0.4.0`, `v0.5.1`, `v0.5.1`).
4. **Portage architectural sélectif (jamais de merge aveugle de `dev`) :** chaque fonctionnalité des `+65` commits de `archive/pre-refonte-dev` et des WIP de `archive/pre-refonte-wip` est inspectée en lecture seule (`git show archive/pre-refonte-...`) et portée proprement dans la nouvelle architecture modulaire (`gravity_shared` + `SPI-1..SPI-4` + fichiers `< 800` L) sous un `SPEC-*` et un `TASK-*` explicites.
5. **Convergence fin de refonte (M6) :** après `100 %` PASS des tests unitaires, des Tiers E2E 1–5 et de `audit_ecosystem.py --verify-parallel --strict` + `--check-installed`, intégration de `refonte/socle` dans `dev` (ou branche cible), puis `merge -> main` + tags SemVer uniquement sur **accord humain explicite** (`Porte 6`).

---

## 4. Plan d'exécution complet et traçable (M2–M6)

### 4.1 Vue d'ensemble des jalons et dépendances

```text
M1 (Validé) ──> M2 (Gouvernance R2, Anti-dérive & Branches refonte/socle)
                  │
                  ▼
                M3 (Socle partagé Python 3.10+ stdlib gravity_shared & SPI-1..SPI-4)
                  │
        ┌─────────┴──────────┐
        ▼                    ▼
M4 (gravity +          M5 (gravity-workflow +
    gravity-architect +     gravity-metrics)
    gravity-workshop)       [parallélisable avec M4]
        │                    │
        └─────────┬──────────┘
                  ▼
                M6 (Tests 100 %, E2E Tiers 1–4, Tier 5 adversarial & audit_ecosystem strict)
```

### 4.2 Matrice exhaustive des Spécifications (`SPEC-*`) et Tâches (`TASK-*`)

Chaque brique refondue en M2–M6 est rattachée 1:1 à un `SPEC-*`, un ou plusieurs `TASK-*`, des fichiers cibles, un plafond LOC, une vague et des critères de vérification (`AC-1..AC-6`).

> **Note d'alignement M2 (`tasks/` DAG `W1..W16` & plafond `<= 5` fichiers code, `Portes 1–2`) :**
> Afin de satisfaire simultanément la règle `max 1 task/dépôt/vague`, `wave(dep) < wave(task)` et le plafond strict `<= 5` fichiers code par lot dans `waves.py --check-waves`, les vagues locales de conception ci-dessous se déploient dans `tasks/` en **16 vagues globales séquentielles (`W1..W16`)** et les 7+ lots touchant `> 5` fichiers code sont scindés en sous-tâches bornées (`a`/`b`/`c`) :
> - **M2 (`done` en `tasks/archive/`):** `TASK-WS-01` (`45a5ee3`), `TASK-WS-02` (`4d5a18b`) ; **`TASK-ARCH-01`** actif en **`W6`** (`gravity-architect`).
> - **M3 (`gravity`, `W1..W5`):** `TASK-SHARED-01` (`W1`) -> `02` (`W2`), `03` (`W3`), `04` (`W4`) -> `05` (`W5`).
> - **M4 (`gravity` `W6..W13`, `gravity-architect` `W6..W9`, `gravity-workshop` `W14`):** `TASK-CORE-01a` (`W6`) -> `01b` (`W7`) -> `02a` (`W8`) -> `02b` (`W9`) -> `03a` (`W10`) -> `03b` (`W11`) -> `04` (`W12`) -> `05` (`W13`) ; `TASK-ARCH-01` (`W6`) -> `02` (`W7`) -> `03a` (`W8`) -> `03b` (`W9`) ; `TASK-WS-03` (`W14`).
> - **M5 (`gravity-workflow` `W6..W12`, `gravity-metrics` `W6..W11`):** `TASK-WF-01a` (`W6`) -> `01b` (`W7`) -> `02` (`W8`) -> `03` (`W9`) -> `04a` (`W10`) -> `04b` (`W11`) -> `04c` (`W12`) ; `TASK-MET-01a` (`W6`) -> `01b` (`W7`) -> `02` (`W8`) -> `03a` (`W9`) -> `03b` (`W10`) -> `03c` (`W11`).
> - **M6 (`gravity` / écosystème, `W15..W16`):** `TASK-E2E-01` (`W15`) -> `TASK-E2E-02` (`W16`).
> - Voir la table complète 1:1 dans [`tracking/TRACEABILITY.md`](../../tracking/TRACEABILITY.md).

| Jalon | Vague | Spec ID | Task ID | Dépôt cible | Fichiers / Modules cibles & Portée exacte | Plafond LOC cible | Dépendances | Couverture (`#`, `EC`, `C`/`SPI`, `AC`) |
|---|---|---|---|---|---|---|---|---|
| **M2** | `W1` | `SPEC-GOV-01` | `TASK-WS-01` | `gravity-workshop` | Compacter `ECOSYSTEM.md` (`<= 6 000` B) et `tracking/projects/gravity-workflow.md` (`<= 3 500` B) ; archiver `specs/2026-11-23-backlog-idees-v0.3.md` ; réconcilier les `9` tâches `ready` antérieures ; mettre à jour `projects.json` v6 (`sync_shared.py --check`) ; réintégrer `docs/INDEX.md` + 9 fiches Warm (`<= 4 000` B) depuis `archive/pre-refonte-wip` ; fixer `AGENTS.md` mono-workspace ; créer le registre `specs/`/`tasks/` M2–M6. | Budgets Hot stricts | `M1` | `#28`, `C10`, `AC-1`, `AC-2` |
| **M2** | `W1` | `SPEC-GOV-01` | `TASK-WS-02` | 5 dépôts (`refonte/socle`) | Créer `refonte/socle` depuis `main` propre sur `gravity`, `gravity-workflow`, `gravity-metrics`, `gravity-architect` ; vérifier l'intangibilité de `archive/pre-refonte-dev` / `archive/pre-refonte-wip` / `archive/pre-refonte-main` ; configurer `.gitattributes` (`eol=lf`). | N/A (Git) | `M1` | `R3`, `AC-3`, `AC-4` |
| **M2** | `W1` | `SPEC-GOV-02` | `TASK-ARCH-01` | `gravity-architect` + `gravity-workshop` | Durcir `plugin/core/io_utils.py::parse_artifact_file` (parser `Spec ID`, `Spec source`, `Acceptance Criteria Covered`, FR/EN), `plugin/core/waves.py::validate_waves` (fail-closed `Spec source` existant + `status == validated`), `plugin/scripts/atelier_status.py` (alerte `AUD-05-09` sur tâches `ready` périmées) ; mettre à jour `specs/_TEMPLATE.md` et `tasks/_TEMPLATE.md`. | `< 650` L / fichier | `TASK-WS-02` | `#12`, `#15`, `EC-3`, `C9`, `C10`, `AC-2` |
| **M3** | `W1` | `SPEC-SHARED-01` | `TASK-SHARED-01` | `gravity` (`shared/gravity_shared/`) | Créer `atomic_io.py` (`fsync` + `os.replace` + retry WinError + UTF-8 no-BOM LF), `file_lock.py` (`fcntl`/`msvcrt` fail-closed `TimeoutError`), `path_safety.py` (`is_symlink_or_junction` 3.10+, `ensure_safe_dir`, `is_within_root`), `hook_runtime.py` (`reconfigure` UTF-8, stdin timeout, JSON stdout, parseur nu) + tests `test_shared_{atomic_io,locks,path_safety,hook_runtime}.py`. | `< 350` L / module | `TASK-WS-02` | `#30`, `EC-2`, `EC-4`, `C1`, `C12`, `SPI-4`, `AC-4`, `AC-5` |
| **M3** | `W1` | `SPEC-SHARED-01` | `TASK-SHARED-02` | `gravity` (`shared/gravity_shared/`) | Créer `transcript_reader.py` (parseur incrémental unifié `transcript.jsonl`, extraction codes retour shell, normalisation chemins worktrees Linux/Windows/Snap) + `tests/test_shared_transcript_reader.py`. | `< 450` L | `TASK-SHARED-01` | `#5`, `#26`, `#30`, `SPI-4`, `AC-4`, `AC-5` |
| **M3** | `W2` | `SPEC-SHARED-02` | `TASK-SHARED-03` | `gravity` (`shared/gravity_shared/` + `scripts/`) | Créer `installer_core.py` (moteur 11 flags unifié, parité `_is_symlink_or_junction` et `_is_lock_oserror`, réécriture `"python3"` Windows, rollback automatique, `core/sources.json`) + `scripts/sync_shared.py` (`--apply`/`--check`/`--json` SHA-256) + tests `test_shared_installer.py` et `test_sync_shared.py`. | `< 550` L / module | `TASK-SHARED-01` | `#29`, `C5`, `C11`, `C12`, `SPI-4`, `AC-4`, `AC-5` |
| **M3** | `W2` | `SPEC-SHARED-02` | `TASK-SHARED-04` | `gravity` (`shared/gravity_shared/`) | Créer `validator_core.py` (9 champs `plugin.json`, `module.json` v1 incl. `dashboard`/`capture_policy`/`signals`, `SKILL.md <= 160` car., `--fix-python-cmd`, BOM/LF/liens/chemins personnels, analyse AST 100 % stdlib Python 3.10+, isolation temporaire Snap `/snap/bin/agy` pour `agy plugin validate`) + `tests/test_shared_validator.py`. | `< 650` L | `TASK-SHARED-01` | `#29`, `EC-6`, `C2`, `C3`, `C12`, `SPI-4`, `AC-4`, `AC-5` |
| **M3** | `W2` | `SPEC-SHARED-03` | `TASK-SHARED-05` | `gravity` (`shared/gravity_shared/`) | Créer `signal_bus.py` (`signal_v1` `$GRAVITY_HOME/signals/<topic>/<slug>.json` via `atomic_io` + `file_lock`) ; formaliser schémas `SPI-1` (`dashboard`), `SPI-2` (`capture_policy`) et `SPI-3` (`signals`) dans `validator_core` + `tests/test_shared_signal_bus.py` ; exécuter `sync_shared.py --apply` initial. | `< 350` L | `TASK-SHARED-03`, `TASK-SHARED-04` | `C1`, `C2`, `SPI-1..SPI-4`, `AC-4`, `AC-5` |
| **M4** | `W1` | `SPEC-CORE-01` | `TASK-CORE-01` | `gravity` | Remplacer `~3 900` L de logique compagnon dans `dashboard/providers/` par `spi.py` (`SPI-1` sous-processus `shell=False` `15s`) + `core_provider.py` + `generic_provider.py` + `live_provider.py` (appuyé sur `_shared.transcript_reader`) + `live_progress.py` ; corriger `"0/8"` -> `"0/0"` dans `api.py` et `mcp/server.py` ; supprimer `bridge_links.py` et `_BRIDGE_SNIFF_CACHE` ; tests `test_dashboard_spi.py`. | `< 600` L / module | `M3` (`TASK-SHARED-05`) | `#5`, `C4`, `C8`, `SPI-1`, `AC-4`, `AC-5` |
| **M4** | `W1` | `SPEC-CORE-01` | `TASK-CORE-02` | `gravity` | Mettre à jour `mcp/widget_html.py`, `mcp/ui/live_views_js.py`, `mcp/ui/metrics_views_js.py` et `mcp/ui/styles.py` (`< 150` KiB, `0` `innerHTML`, progression structurée `live_progress`, suppression de toute référence active `gravity-studio` et des anciens mocks `"0/8"`) + mise à jour tests UI. | `< 750` L *(exemption `mcp/ui/*.py` maintenue si nécessaire, objectif `< 800` L)* | `TASK-CORE-01` | `#5`, `EC-1`, `AC-4`, `AC-5` |
| **M4** | `W2` | `SPEC-CORE-02` | `TASK-CORE-03` | `gravity` | Scinder `plugin/scripts/init_env.py` (`1 420` L) en `core/doctor.py` (`< 550` L), `core/overview.py` (`< 400` L), `scripts/init_env.py` (`< 500` L) ; propager `dashboard` (`SPI-1`) et `capture_policy` (`SPI-2`) dans `core/modules.json` ; brancher `hooks/pre_invocation_gravity.py` sur `_shared.hook_runtime` ; durcir `core/bundle.py` (`EC-4`) et `core/updater.py` (`_shared` check) via `_shared.atomic_io`/`path_safety`/`file_lock`. | `< 550` L / module | `TASK-SHARED-05` | `#1–#4`, `#6–#8`, `EC-4`, `C1`, `C2`, `C4`, `C5`, `AC-4`, `AC-5` |
| **M4** | `W2` | `SPEC-CORE-02` | `TASK-CORE-04` | `gravity` | Remplacer `gravity/install.py` (`826` L -> `~70` L) et slimmer `plugin/scripts/validate.py` (`1 066` L -> `< 350` L) sur `_shared.installer_core` / `_shared.validator_core` ; vérifier `plugin/_shared/` + `.shared_manifest.json` ; nettoyer refs `gravity-studio` dans tests/docs `gravity`. | `install.py ~70` L, `validate.py < 350` L | `TASK-SHARED-03`, `TASK-SHARED-04` | `#29`, `C3`, `C11`, `C12`, `EC-6`, `AC-4`, `AC-5` |
| **M4** | `W3` | `SPEC-CORE-02` | `TASK-CORE-05` | `gravity` | Rééquilibrer `scripts/audit_ecosystem.py` (`1 016` L -> `< 750` L) et `scripts/audit_checks.py` (`< 750` L) ; mettre à jour `scripts/ecosystem_install.py` (`sync_shared.py --check` préalable) ; ajouter contrôles `check_shared_sync`, `SPI-1..3`, propreté `gravity-studio` et cohérence R2 (`AUD-05-09`) ; adapter tests `test_audit_ecosystem.py`. | `< 750` L / module | `TASK-CORE-03`, `TASK-CORE-04` | `#9`, `#10`, `EC-1`, `EC-6`, `C10`, `C11`, `AC-5`, `AC-6` |
| **M4** | `W2` | `SPEC-ARCH-01` | `TASK-ARCH-02` | `gravity-architect` | Remplacer `gravity-architect/install.py` (`726` L -> `~70` L) et `plugin/scripts/validate.py` (`876` L -> `< 300` L) sur `_shared` (`installer_core`, `validator_core`, parité `_is_symlink_or_junction` / `_is_lock_oserror`) ; brancher `hooks/pre_invocation_architect.py` sur `_shared.hook_runtime` ; appliquer `SKILL.md <= 160` car. et `100 %` docs EN. | `install.py ~70` L, `validate.py < 300` L | `M3` (`TASK-SHARED-05`) | `#11`, `#16`, `#29`, `C2`, `C3`, `C11`, `C12`, `AC-4`, `AC-5` |
| **M4** | `W3` | `SPEC-ARCH-01` | `TASK-ARCH-03` | `gravity-architect` | Ajouter `wave_name` dans `core/waves.py` ; intégrer WIP `archive/pre-refonte-wip` (`ed9e78e` : liens directs `CHANGELOG.md` dans `git_collector.py`/`renderers.py`, retrait `archives-readme.md`) ; brancher `init_workspace.py` et `sync_tracking.py` sur `_shared.atomic_io`/`file_lock` ; créer `plugin/scripts/dashboard_provider.py` (`SPI-1`, `< 550` L, parsing FR/EN) et déclarer `dashboard` + `capture_policy` (`SPI-2`) dans `config/module.json` ; nettoyer `gravity-studio` dans tests. | `< 550` L / module | `TASK-ARCH-01`, `TASK-ARCH-02` | `#13–#16`, `EC-3`, `EC-5`, `C2`, `C6`, `C9`, `SPI-1`, `SPI-2`, `AC-4`, `AC-5` |
| **M4** | `W3` | `SPEC-WS-01` | `TASK-WS-03` | `gravity-workshop` | Aligner `projects.json` (v6), `ECOSYSTEM.md`, `ROADMAP.md`, `tracking/projects/*.md` et fiches Warm `docs/` sur l'état post-M4 (`SPI-1..4`, `gravity_shared`, 0 lien mort, 0 dépassement budget Hot, 0 ref `gravity-studio` hors Cold `archive/`). | Budgets Hot/Warm stricts | `TASK-CORE-05`, `TASK-ARCH-03` | `#28`, `C10`, `AC-1`, `AC-2` |
| **M5** | `W1` | `SPEC-WF-01` | `TASK-WF-01` | `gravity-workflow` | Décomposer `hooks/policy/python_ast.py` (`1 976` L FAIL -> `python_ast_eval.py`, `python_ast_imports.py`, `python_ast_readonly.py`, `python_ast.py` `< 650` L chacun) et `hooks/policy/inline_scripts.py` (`1 379` L -> `js_eval.py`, `stdin_inspect.py`, `inline_scripts.py` `< 600` L chacun) ; vérifier couverture 17 outils + `PreToolUse` fail-closed (`EC-2`) via tests unitaires. | `< 650` L / module | `M3` (`TASK-SHARED-05`) | `#17`, `EC-1`, `EC-2`, `AC-4`, `AC-5` |
| **M5** | `W1` | `SPEC-WF-01` | `TASK-WF-02` | `gravity-workflow` | Décomposer `observability/profile_engine.py` (`1 278` L -> `profile_engine.py` `< 650` L + `evo_engine.py` `< 450` L) ; migrer `observability/metrics_signals.py` sur `_shared.signal_bus` (`SPI-3`, lecture `$GRAVITY_HOME/signals/session-metrics/<slug>.json`) ; migrer `state_writer.py` et `stop_session_logger.py` sur `_shared.file_lock`/`atomic_io`. | `< 650` L / module | `M3` (`TASK-SHARED-05`) | `#18–#20`, `C8`, `SPI-3`, `SPI-4`, `AC-4`, `AC-5` |
| **M5** | `W2` | `SPEC-WF-01` | `TASK-WF-03` | `gravity-workflow` | Décomposer `workflows/patch_apply.py` (`954` L -> `worktree_ops.py` `< 350` L + `patch_apply.py` `< 550` L) ; unifier repli Snap Linux (`~/gravity-worktrees`, `EC-6`) et cleanup protégé dans `swarm_wave.py` + `worktree_ops.py` ; corriger `"0/8"` -> `"0/0"` et vraie progression dans `state_writer.py`, `wave_runner.py`, `review_pipeline.py` ; garder garde-fou `_is_workflow_runtime()` dans `evals/run_suite.py`. | `< 600` L / module | `TASK-WF-02` | `#21–#23`, `EC-6`, `C8`, `C9`, `AC-4`, `AC-5` |
| **M5** | `W2` | `SPEC-WF-01` | `TASK-WF-04` | `gravity-workflow` | Remplacer `install.py` (`1 877` L FAIL -> `~75` L), `uninstall.py` (`~40` L) et slimmer `plugin/scripts/validate.py` + `validators/*` (`< 350` L / module) sur `_shared` ; brancher tous les hooks (`pre_tool_guard`, `post_tool_format`, `session_start_caveman`, `stop_session_logger`) sur `_shared.hook_runtime` ; créer `plugin/scripts/dashboard_provider.py` (`SPI-1`, `< 450` L) et déclarer `SPI-1`/`SPI-3` dans `config/module.json` ; nettoyer `gravity-studio`/`gravity-bridge` dans `evals/cases.json` et docs (100 % EN, `SKILL.md <= 160` car.). | `< 450` L / module | `TASK-WF-01`, `TASK-WF-03` | `#17–#23`, `#29`, `C2`, `C3`, `C11`, `C12`, `SPI-1`, `SPI-4`, `AC-4`, `AC-5` |
| **M5** | `W1` | `SPEC-MET-01` | `TASK-MET-01` | `gravity-metrics` | Décomposer `metrics/collector.py` (`3 588` L FAIL) en 5 modules `< 750` L : `prompt_classifier.py`, `transcript_index.py` (appuyé sur `_shared.transcript_reader`), `agent_tree.py`, `milestone_analyzer.py`, `collector.py` (façade `< 650` L) ; corriger `metrics/history.py:302` (écriture non atomique) et `history_lock`/`state_file_lock` (abandon du passage silencieux sans verrou sous Windows) via `_shared.atomic_io` + `_shared.file_lock`. | `< 750` L / module | `M3` (`TASK-SHARED-02`, `TASK-SHARED-05`) | `#26`, `EC-1`, `C7`, `SPI-4`, `AC-4`, `AC-5` |
| **M5** | `W2` | `SPEC-MET-01` | `TASK-MET-02` | `gravity-metrics` | Découpler `hooks/pre_invocation_metrics.py` via `SPI-2` (lecture dynamique de `capture_policy` dans `core/modules.json`, suppression regexes `_ARCHITECT_*_RE` et import privé `collector._extract_label_keywords`) ; émettre `signal_v1` (`SPI-3`) via `_shared.signal_bus` à chaque enregistrement ; créer `plugin/scripts/dashboard_provider.py` (`SPI-1`, `< 550` L) ; maintenir isolation stricte `audits_reader.py` (`audits/agents/` uniquement). | `< 550` L / module | `TASK-MET-01` | `#24–#27`, `EC-5`, `C2`, `C7`, `C10`, `SPI-1`, `SPI-2`, `SPI-3`, `AC-4`, `AC-5` |
| **M5** | `W2` | `SPEC-MET-01` | `TASK-MET-03` | `gravity-metrics` | Remplacer `gravity-metrics/install.py` (`767` L -> `~70` L) et `plugin/scripts/validate.py` (`776` L -> `< 300` L) sur `_shared` (rétablissement parité `_is_symlink_or_junction` et `_is_lock_oserror` Windows) ; supprimer anciens MCP `server.py`/`app_js.py` de `main` et drapeaux cachés `--bridge-db` dans `cli.py` ; nettoyer `gravity-studio` dans tests/docs tout en conservant le classement historique `*-studio` documenté dans `workspace_resolver.py` ; docs 100 % EN (`SKILL.md <= 160` car.). | `< 550` L / module | `TASK-MET-02` | `#26`, `#29`, `C3`, `C11`, `C12`, `SPI-4`, `AC-4`, `AC-5` |
| **M6** | `W1` | `SPEC-GOV-03` | `TASK-E2E-01` | 5 dépôts | Exécuter 100 % des suites unitaires des 5 dépôts dans un environnement **Python 3.10+ nu** (`python3 -I` / venv vide 0 dépendance tierce) ; vérifier analyse AST 100 % stdlib (`sys.stdlib_module_names` + compatibilité 3.10) et nettoyage complet des refs `gravity-studio`/`gravity-bridge` actives. | `0` dépendance externe | `M4`, `M5` | `#34`, `#35`, `AC-4`, `AC-5` |
| **M6** | `W2` | `SPEC-GOV-03` | `TASK-E2E-02` | 5 dépôts + `$GRAVITY_HOME` | Exécuter `sync_shared.py --check`, `audit_ecosystem.py --verify-parallel --strict` et `--check-installed` (`0 FAIL`, `0 WARN > 800` L hors exemption `mcp/ui/*.py`) ; valider la suite E2E indépendante Tiers 1–4 + durcissement adversarial Tier 5 ; vérifier parité Linux (incl. Snap `agy`) et Windows (`--fix-python-cmd`, `msvcrt.locking`, jonctions NTFS, `cp1252`) ; préparer convergence `refonte/socle -> dev` (et `main` + tags uniquement sur accord humain). | `0 FAIL`, `0` monolithe | `TASK-E2E-01` | `#34`, `#35`, `EC-1..EC-6`, `AC-3..AC-6` |

---

## 5. Critères d'entrée et de sortie par jalon (`M1` à `M6`)

| Jalon | Critère d'entrée | Critère de sortie vérifiable (porte de passage) |
|---|---|---|
| **M1** | `archive/pre-refonte-*` créés et vérifiés (M1 Part A) | Dossier `docs/conception/00..05` complet, commit propre sur `gravity-workshop` (`refonte/conception`), validé point par point par reviewer, challenger et auditeur (`AC-1`). |
| **M2** | M1 validé | Budgets Hot `gravity-workshop` conformes (`ECOSYSTEM.md <= 6 000 B`, `tracking/projects/*.md <= 3 500 B`), `waves.py --check-waves` fail-closed sur `Spec ID`/`Spec source == validated`, `AUD-05-09` actif, `refonte/socle` ouvert sur les 4 dépôts de code depuis `main` propre (`AC-2`, `AC-3`). |
| **M3** | M2 validé | `gravity/shared/gravity_shared/` (`8` modules) + `sync_shared.py --check` (`PASS`), `test_shared_*.py` 100 % PASS en Python 3.10+ nu (`AC-4`, `AC-5`). |
| **M4** | M3 validé | `gravity`, `gravity-architect`, `gravity-workshop` refondus : `SPI-1` actif dans `gravity_dashboard`, `"0/8"` supprimé, `init_env`/`validate`/`audit_ecosystem` `< 800` L, `100 %` tests unitaires PASS. |
| **M5** | M3 validé | `gravity-workflow`, `gravity-metrics` refondus : `collector.py`, `python_ast.py`, `inline_scripts.py`, `profile_engine.py`, `patch_apply.py` `< 800` L, `SPI-1`/`SPI-2`/`SPI-3` actifs, verrous Windows fail-closed, `100 %` tests unitaires PASS. |
| **M6** | M4 + M5 validés | `100 %` tests unitaires + E2E Tiers 1–4 + Tier 5 adversarial PASS en Python 3.10+ nu, `audit_ecosystem.py --verify-parallel --strict` & `--check-installed` `0 FAIL` / `0` monolithe, parité Linux/Windows vérifiée (`AC-4`, `AC-5`, `AC-6`). |
