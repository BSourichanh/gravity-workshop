# Dette technique : découpage SRP et audit DRY

- **Date :** 2026-11-23
- **Statut :** `done`
- **Projets impactés :** `tous (5 modules)` *(principalement `gravity-workflow`, `gravity-architect`, `gravity`)*
- **Compatibilité Antigravity :** App `v2.34.0+` / CLI `agy v1.5.14`
- **Ordre programme :** **6/6** *(4/4 lots `done` sur `dev`)*
- **Handoffs :** [`2026-11-23-gravity-architect-srp-core-split.md`](../../handoffs/archive/2026-11-23-gravity-architect-srp-core-split.md) *(Lot 2 Architect — `done`, `f99108c`)* ; [`2026-11-23-gravity-workflow-split-test-unit.md`](../../handoffs/archive/2026-11-23-gravity-workflow-split-test-unit.md) *(Lot 3 Workflow — `done`, `96536bf`)* ; [`2026-11-23-gravity-audit-ecosystem-dry.md`](../../handoffs/archive/2026-11-23-gravity-audit-ecosystem-dry.md) *(Lot 1 `gravity` — `done`, `b64544d`)* ; [`2026-11-23-gravity-workflow-srp-safety-policy.md`](../../handoffs/archive/2026-11-23-gravity-workflow-srp-safety-policy.md) *(Lot 4 Workflow — `done`, `f9056da`)*

---

## 1. Problème & Critères de succès

### Problème
L'inspection structurelle du code Python sur les dépôts actuels (`v0.4.x` / `v0.2.1`) révèle trois monolithes critiques, un script d'init dépassant le seuil `800 L`, un fichier de tests monolithique et une duplication sans filet entre les 5 dépôts autonomes :
1. **`gravity-workflow/plugin/hooks/safety_policy.py` :** **5 384 lignes / 203 763 o / 90 définitions** (dont `_inspect_python_ast` de `760 L`, `_extract_inline_spec` de `254 L`, `_inspect_inline_script_code` de `218 L`). Ce moteur sécurité `PreToolUse` concentre parsing shell PowerShell/POSIX, inspection AST Python, analyse JS/stdin, règles Git/secrets et évaluation finale dans un seul fichier très coûteux à lire, auditer et faire évoluer sans régression.
2. **`gravity-architect/plugin/scripts/sync_tracking.py` :** **3 489 lignes / 135 943 o** mêlant utilitaires I/O, sanitisation de chemins, collecte Git lecture seule, veilles réseau/`agy`, calcul de deltas éditoriaux, génération Markdown et mise à jour des balises `<!-- AUTO:START/END -->`.
3. **`gravity-architect/plugin/scripts/init_workspace.py` (constat `v0.4.0` — D5) :** **889 lignes / 31 781 o / 26 fonctions**, désormais au-dessus du seuil d'alerte `800 L` après l'ajout de `--discover`, `--add`, `--watch` et `audits/code/`.
4. **`gravity-workflow/plugin/scripts/test_unit.py` :** **2 048 lignes / 100 833 o** dans un unique fichier de tests difficile à cibler rapidement.
5. **Dérive silencieuse entre dépôts autonomes :** `~120 Ko` d'`install.py` et `~95 Ko` de `validate.py` répliqués dans les 5 dépôts sans contrôle d'alignement (à l'origine des écarts relevés sur `gravity-bridge/install.py` et entre les validateurs).

### Critères de succès mesurables
1. **Zéro couplage runtime inter-dépôts :** chaque plugin reste 100 % autonome (zéro dépendance tierce, zéro import croisé entre dépôts) ; un détecteur lecture seule côté `gravity` (`scripts/audit_ecosystem.py`) contrôle la conformité au contrat commun.
2. **Façades 100 % rétrocompatibles :** `sync_tracking.py` et `safety_policy.py` deviennent des façades minces (`<= 220 L`) ré-exportant toutes leurs API publiques existantes, et `gravity-architect/init_workspace.py` redescend sous **`<= 450 L`** grâce à `plugin/core/discovery.py` + `plugin/core/io_utils.py` (D5) — zéro signature cassée.
3. **Sous-modules SRP lisibles :** chaque nouveau module extrait sous `gravity-architect/plugin/core/` et `gravity-workflow/plugin/hooks/policy/` respecte une responsabilité unique et reste `<= 450–600 L`.
4. **Iso-comportement strict sur la sécurité :** le découpage de `safety_policy.py` s'exécute en lot isolé **sans aucune modification fonctionnelle de règle**, validé contre l'oracle complet des tests existants éclatés en `tests/test_*.py` + dry-runs `validate.py --strict`.
5. **Validateurs & CI verts :** mise à jour explicite des listes blanches (`ALLOWED_LOCAL_MODULES` / `local_mods`) dans `validate.py`, passage complet de `validate.py --strict`, `agy plugin validate ./plugin --strict` et `unittest discover`.

---

## 2. Capacités existantes vérifiées

| Existant observé | Ce qu'il prouve / contraint | Action requise |
|---|---|---|
| `gravity-workflow/plugin/scripts/validate.py` (`161 L`) + `validators/{base,plugin_validator,workspace_validator}.py` | Modèle SRP déjà réussi en 100 % stdlib dans l'écosystème : façade courte + sous-paquet ciblé. | S'en inspirer directement pour `sync_tracking.py` (`core/`) et `safety_policy.py` (`policy/`). |
| `gravity-architect/plugin/scripts/validate.py` (L31) | `ALLOWED_LOCAL_MODULES = {"sync_tracking", "init_workspace", "validate"}` et `REQUIRED_DIRS` bloquent tout import local non déclaré. | **Piège vérifié :** ajouter `"core"` et les sous-modules extraits dans `ALLOWED_LOCAL_MODULES` + mettre à jour `REQUIRED_DIRS` et le copier-coller récursif de `install.py` si nécessaire. |
| `gravity-workflow/plugin/scripts/validators/plugin_validator.py` (L249) | `local_mods = {"validators", "state_writer", ...}` et `exec_scripts` codés en dur pour le contrôle stdlib-only. | **Piège vérifié :** ajouter `"policy"` (et ses sous-modules) dans `local_mods` lors du découpage de `safety_policy.py`. |
| `gravity-workflow/AGENTS.md` | Cite `python plugin/scripts/test_unit.py` et `python -m unittest discover -s tests -p "test_*.py" -v`. | Conserver un lanceur léger `test_unit.py` (ou coordonner la transition) pour éviter toute rupture d'automatisme. |

---

## 3. Options & Arbitrage (décisions `/grill-me`)

| Axe | Décision retenue | Alternatives écartées |
|---|---|---|
| **1. Périmètre & compatibilité des monolithes** | **Découper `sync_tracking.py`, `safety_policy.py` et `test_unit.py` par façades 100 % rétrocompatibles**, avec lot dédié isolé à **iso-comportement strict** pour `safety_policy.py`. | Laisser `safety_policy.py` monolithique (maintien d'un fichier de 5 384 L critique impossible à auditer finement) ; refondre les API internes sans façade (casserait imports et tests). |
| **2. Anti-dérive DRY inter-repos** | **Contrat canonique documenté + détecteur de dérive lecture seule côté `gravity`** (`scripts/audit_ecosystem.py`, zéro couplage runtime, chaque dépôt reste autonome). | Vendoring d'un module `_gravity_shared.py` copié à l'identique dans les 5 dépôts (lourd à synchroniser et source de conflits de merge sur chaque repo) ; absence totale de garde-fou. |

---

## 4. Architecture retenue

### 4.1 Détecteur de dérive lecture seule (`gravity/scripts/audit_ecosystem.py`)

Placé à la racine de `gravity` (100 % stdlib Python 3.10+, lecture seule stricte, `shell=False`) et documenté dans `gravity/docs/repo-standard.md` :

- **Paramètres :** `--repos-root <dir>` (défaut : parent du dépôt `gravity`), `--repos <liste>`, `--json`, `--strict`.
- **Contrôles effectués sur chacun des 5 dépôts :**
  1. **Contrat CLI `install.py` :** analyse AST + inspection parser pour vérifier la présence des 11 drapeaux du contrat commun (cf. [`2026-11-23-consolidation-cli-lifecycle.md`](2026-11-23-consolidation-cli-lifecycle.md)).
  2. **Contrat `validate.py` :** présence de `--strict`, validation des 9 champs `plugin.json`, validation `config/module.json` v1, contrôle stdlib-only, UTF-8 sans BOM / LF, et `--fix-python-cmd` sur les plugins exposant des manifests exécutables (`hooks.json`, `mcp_config.json`, `sidecar.json`).
  3. **Budgets Hot/Cold, `plugin/rules/AGENTS.md` (D4) & taille des fichiers Python :**
     - `AGENTS.md` racine `<= 2 500 o` (3 sections obligatoires).
     - `plugin/rules/AGENTS.md` (double seuil D4) : **avertissement si `> 600 o`**, **erreur bloquante si `> 1 000 o`** (0 frontmatter YAML ; exception documentée `gravity-workflow`).
     - `plugin/plugin.json` version synchronisée avec la dernière section de `CHANGELOG.md`.
     - **Alerte dette monolithique :** avertissement au-delà de **`800 L`** par fichier `.py`, erreur au-delà de **`1 500 L`** (avec table d'exceptions transitoires explicitement datée jusqu'à exécution des lots 2–4).
- **Sortie :** tableau synthétique clair en console (ou JSON CI-ready), code de sortie `0` si conforme, `1` si dérive critique.

### 4.2 Découpage SRP de `gravity-architect` (`sync_tracking.py` `3 489 L` + `init_workspace.py` `889 L` → `plugin/core/`, D5)

Extraire **6 modules cohésifs** sous `gravity-architect/plugin/core/` (avec `plugin/core/__init__.py`), tous `<= 600 L` :

| Fichier cible | Responsabilité unique | Fonctions principales extraites |
|---|---|---|
| `plugin/core/io_utils.py` | I/O UTF-8 atomique (`newline="\n"`), sanitisation chemins, résolution `gravity_home`/atelier | `_configure_utf8_stdio`, `_write_json_if_changed`, `_write_md_if_changed`, `_write_utf8`, `default_architect_home`, `resolve_workspace_root`, `_sanitize_markdown_paths`, `resolve_public_mode` *(partagé entre `sync_tracking.py` et `init_workspace.py`)* |
| `plugin/core/discovery.py` *(D5)* | Découverte lecture seule de dépôts, inspection Git/manifestes et rendu des cartes projet | `discover_repositories`, `inspect_project_dir`, `_is_git_repo`, `_compute_portable_path`, `_detect_git_branches`, `_extract_pyproject_description`, `_extract_readme_summary`, `_extract_role`, `_build_project_entry`, `_render_project_card` |
| `plugin/core/git_collector.py` | Collecte lecture seule Git/plugin/versions (zéro mutation) | `run_readonly_cmd`, `collect_project_snapshot`, `_parse_porcelain_lines`, `compare_plugin_dirs`, `parse_version_from_text`, `extract_latest_changelog_section`, `detect_version_source` |
| `plugin/core/watches.py` | Veille plateforme (`agy`, dépôts GitHub, mode `--offline`) | `_collect_watches`, helpers cache/parsing releases |
| `plugin/core/delta.py` | Diff éditorial Hot/Cold, empreinte `editorial_state.json`, `--ack-editorial` | `compute_delta_with_state`, `_editorial_prose_sha256`, chargement/sauvegarde état éditorial |
| `plugin/core/renderers.py` | Rendu Markdown et mise à jour des zones `<!-- AUTO:START/END -->` | `render_ecosystem_snapshot_markdown`, `render_delta_markdown`, `_build_ecosystem_blocks`, `apply_auto_doc_updates` |
| `plugin/scripts/sync_tracking.py` *(façade ~180 L)* | CLI `argparse`, `run_sync`, `main()` et ré-exports rétrocompatibles | Injecte `PLUGIN_ROOT` dans `sys.path`, importe `core.*` et ré-exporte les symboles testés par `tests/` |
| `plugin/scripts/init_workspace.py` *(allégé `<= 450 L`)* | CLI `init`/`--discover`/`--add` et déploiement des templates | Réutilise `core.io_utils` et `core.discovery`, ré-exporte les symboles attendus par `tests/test_init_and_install.py` |

- **Adaptation associée :** ajouter `"core"` et les sous-modules (`"io_utils"`, `"discovery"`, `"git_collector"`, `"watches"`, `"delta"`, `"renderers"`) dans `ALLOWED_LOCAL_MODULES` + `REQUIRED_DIRS` dans `gravity-architect/plugin/scripts/validate.py`, et vérifier que `gravity-architect/install.py` copie bien `core/` récursivement.

### 4.3 Éclatement de `gravity-workflow/plugin/scripts/test_unit.py` (`2 048 L` → `tests/test_*.py`)

Effectuer cet éclatement **avant** le découpage de `safety_policy.py` afin de disposer d'une batterie modulaire claire et rapide comme oracle :

- Scinder les classes de tests par domaine dans `gravity-workflow/tests/` :
  - `test_safety_paths.py`, `test_safety_shell.py`, `test_safety_python_ast.py`, `test_safety_inline_scripts.py`,
  - `test_profile_engine.py`, `test_caveman.py`, `test_hooks_runtime.py`, `test_validators.py`, `test_sidecar_widget.py`.
- Transformer `plugin/scripts/test_unit.py` en fin lanceur compatibilité (~25 L) qui exécute `unittest discover` sur `tests/` (pour préserver les commandes existantes dans `AGENTS.md` / hooks / CI sans surprise).

### 4.4 Découpage SRP sécurisé de `gravity-workflow/plugin/hooks/safety_policy.py` (`5 384 L` → façade + `plugin/hooks/policy/`)

**Règle absolue : lot dédié 100 % à iso-comportement** — aucune modification de règle, de motif regex ou de politique `allow/ask/deny` dans le même lot que le découpage structurel.

| Fichier cible | Responsabilité unique | Contenu extrait (cible `<= 550 L` / fichier) |
|---|---|---|
| `plugin/hooks/policy/constants.py` | Tables statiques, motifs secrets/destructeurs, listes d'outils | Constantes globales et regex compilées |
| `plugin/hooks/policy/paths.py` | Normalisation chemins et protections plugin/harnais/secrets | `normalize_path`, `matches_any`, `_is_active_plugin_protected_path`, `is_harness_protected`, `_is_destructive_target`, `_is_secret_matching_glob` |
| `plugin/hooks/policy/shell_parser.py` | Tokenisation et découpage shell PowerShell / POSIX | `_find_matching_paren`, `_split_shell_chains`, `split_shell_segments`, `_tokenize_shell_segment_rich`, `_extract_command_head_args_rich`, `_extract_redirections` |
| `plugin/hooks/policy/git_and_fs.py` | Règles Git (`force-push`, `config -c`) et `rm`/accès secrets | `_parse_git_invocation`, `_check_git_config_overrides`, `_is_git_force_push`, `_parse_posix_rm`, `_is_destructive_rm_segment`, `_extract_secret_inspectable_tokens` |
| `plugin/hooks/policy/python_ast.py` | Inspection AST Python (découpage interne des 760 L actuels) | `_eval_static_seq` + helpers par famille d'appel (imports, I/O fichiers, `subprocess`/`os`, sérialisation/eval) + `_inspect_python_ast` orchestrateur |
| `plugin/hooks/policy/inline_scripts.py` | Extraction et inspection des scripts inline (`python -c`, `node -e`, stdin) | `_extract_inline_spec`, `_inspect_inline_script_code`, `_eval_js_str_expr`, `_get_stdin_interpreter_kind` |
| `plugin/hooks/policy/evaluator.py` | Décision finale fail-closed et orchestration des politiques | `_evaluate_shell_command` et fonctions d'évaluation appelées par les hooks |
| `plugin/hooks/safety_policy.py` *(façade ~150 L)* | Point d'entrée unique rétrocompatible | Ré-exporte toutes les API et symboles publics utilisés par `pre_tool_guard.py`, `validate.py` et `tests/` |

- **Vérification pré/post obligatoire :** exécuter l'intégralité des tests de sécurité, `validate.py --strict`, `validate.py --workspace workspace-template --strict` et `agy plugin validate ./plugin --strict` avant et après découpage ; comparer le nombre exact de tests exécutés (0 test ignoré ou désactivé).

---

## 5. Impacts & Invariants vérifiés

Contrôle effectué contre [`tracking/projects/`](../../tracking/projects/) :

- **`gravity` :** ajout de `scripts/audit_ecosystem.py` (hors `plugin/`, zéro couplage runtime), tests `tests/test_audit_ecosystem.py`, documentation dans `docs/repo-standard.md`, `README.md`, `CHANGELOG.md`.
- **`gravity-architect` :** extraction `plugin/core/{io_utils,discovery,git_collector,watches,delta,renderers}.py` + façade `plugin/scripts/sync_tracking.py` (`<= 220 L`) + allègement `plugin/scripts/init_workspace.py` (`889 L` → `<= 450 L`, zéro alerte `> 800 L`), mise à jour `plugin/scripts/validate.py` (`ALLOWED_LOCAL_MODULES` + `REQUIRED_DIRS`), vérification `install.py`, `README.md`, `CHANGELOG.md`.
- **`gravity-workflow` :** éclatement `test_unit.py` (`2 048 L`) → `tests/test_*.py` puis découpage `safety_policy.py` → `plugin/hooks/policy/`, mise à jour `validators/plugin_validator.py` (`local_mods`), `docs/safety-and-hooks.md`, `docs/validation-and-development.md`, `CHANGELOG.md`. Vérifier explicitement que la copie `install.py` copie `hooks/policy/` intégralement (y compris `__init__.py`).
- **Invariants transverses :** 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF strict, zéro `Module XX`, zéro dépendance entre dépôts au runtime, développement exclusif sur `dev`.

---

## 6. Découpage en lots & futurs handoffs

> **Séquencement :** Phase **6/6** *(le Lot 1 `audit_ecosystem.py` est activable tôt en mode avertissement)*.

1. **Lot 1 (`gravity`) — Détecteur de dérive inter-repos (`scripts/audit_ecosystem.py`) :**
   - Pose le garde-fou lecture seule sur les contrats `install.py`, `validate.py`, budgets D4 (`> 600 o` avert. / `> 1 000 o` erreur) et seuils `800 L / 1 500 L` + tests `unittest` isolés.
2. **Lot 2 (`gravity-architect`) — Découpage `sync_tracking.py` + `init_workspace.py` → `plugin/core/*` (D5) :**
   - Extraction des 6 sous-modules (`io_utils`, `discovery`, `git_collector`, `watches`, `delta`, `renderers`) avec façade rétrocompatible + `init_workspace.py <= 450 L`, mise à jour `validate.py`, non-régression complète `tests/`.
3. **Lot 3 (`gravity-workflow`) — Éclatement `test_unit.py` → `tests/test_*.py` :**
   - Séparation par domaine + fin lanceur `test_unit.py`, vérification stricte du même volume de cas exécutés.
4. **Lot 4 (`gravity-workflow`) — Découpage isolé à iso-comportement de `safety_policy.py` → `plugin/hooks/policy/*` :**
   - Extraction en 7 sous-modules + façade rétrocompatible, mise à jour `plugin_validator.py` (`local_mods`), oracle complet vert sans aucune modification fonctionnelle des politiques.

---

## 7. État de re-vérification (`2026-11-23` — `v0.4.x` / `v0.2.1`)

- [x] Compteurs exacts mesurés : `safety_policy.py` (`5 384 L`), `sync_tracking.py` (`3 489 L`), `test_unit.py` (`2 048 L`), `gravity-architect/init_workspace.py` (`889 L`, inclus en Lot 2 via D5).
- [x] `ALLOWED_LOCAL_MODULES` (`gravity-architect/validate.py`) et `local_mods` (`gravity-workflow/validators/plugin_validator.py`) vérifiés comme points d'attention critiques.
- [x] Seuils alignés sur [`2026-11-23-consolidation-cli-lifecycle.md`](2026-11-23-consolidation-cli-lifecycle.md) (11 drapeaux) et [`2026-11-23-optimisation-tokens-metrics-workflow.md`](2026-11-23-optimisation-tokens-metrics-workflow.md) (D4 `600 o / 1 000 o`).
- [ ] Passer la spec en `validated` et créer les handoffs des lots 1 à 4 le moment venu.
