# 02 — Userflows de bout en bout (6 familles complètes)

> **Document :** `docs/conception/02-userflows.md` · **Statut :** Référentiel normatif (Milestone M1)  
> **Architecture retenue :** [`DEC-ARCH-01`](04-arbitrage-architecture-depots.md#4-décision-contraignante-dec-arch-01) · **Spécification associée :** [`01-cahier-des-charges.md`](01-cahier-des-charges.md)

Chaque parcours précise explicitement : **acteurs**, **préconditions**, **déclencheur**, **entrées**, **déroulement étape par étape** (distinction stricte **0 token LLM** vs **tour LLM**), **sorties** et **branches d'erreur / récupération**.

---

## Famille 1 — Bootstrap, Init, Status, Doctor, Update & Export-Import (`gravity` Core)

### 1A. `/gravity` nu — Vue système instantanée (0 token LLM)

- **Acteurs :** Utilisateur, runtime Antigravity `PreInvocation`, `gravity/plugin/hooks/pre_invocation_gravity.py`, `gravity/plugin/core/overview.py`.
- **Préconditions :** Plugin `gravity` installé dans `~/.gemini/config/plugins/gravity/` (ou portée `workspace`).
- **Déclencheur :** Utilisateur saisit `/gravity` ou `/gravity:gravity` sans argument (`invocationNum == 0` ou absent).
- **Entrées :** JSON sur `stdin` (`lastUserInput` / `userInput` / `prompt`, `invocationNum`).
- **Étapes (0 token LLM) :**
  1. `pre_invocation_gravity.py` configure stdio UTF-8 (`_shared.hook_runtime`), lit `stdin` (timeout `1s`), supprime les balises injectées (`<ADDITIONAL_METADATA>`, `<USER_SETTINGS_CHANGE>`).
  2. Vérifie que la commande normalisée est strictement `/gravity` sans arguments et `invocationNum in (None, 0)`.
  3. Exécute `init_env.run_environment(overview=True)` en **lecture seule** (`$GRAVITY_HOME`, `core/modules.json`, santé modules, config MCP, version App Antigravity, index 5 parcours).
  4. Retourne `{"injectSteps": [{"systemMessage": {..., "metadata": {"user_markdown": md}}}], "terminationBehavior": "terminate"}`, sortie `0`.
- **Branches d'erreur / repli :** `stdin` vide/invalide, `invocationNum > 0`, ou `/gravity <sous-commande>` -> émet `{}` sortie `0` (passage au modèle LLM).

### 1B. Installation topologique (`ecosystem_install.py`) & `/gravity init`

- **Acteurs :** Utilisateur / Script, `gravity/scripts/sync_shared.py`, `gravity/scripts/ecosystem_install.py`, `*/install.py` (`_shared.installer_core`), `gravity/plugin/scripts/init_env.py`.
- **Préconditions :** Python 3.10+ nu, dépôts présents sous `<WORKSPACE_ROOT>/` (ou `--repos-root`).
- **Déclencheur :** Exécution CLI `python3 gravity/scripts/ecosystem_install.py --install [--tier 1|2|3 | --modules CSV] [--scope global|workspace] [--method copy|agy] [--strict]` puis `/gravity init` (ou `init_env.py`).
- **Étapes :**
  1. **Vérification SSOT (`DEC-ARCH-01`) :** `ecosystem_install.py` lance `sync_shared.py --check` ; tout écart SHA-256 entre `gravity/shared/gravity_shared/` et `*/plugin/_shared/` bloque l'installation (`exit 1`).
  2. **Validation CLI :** rejette les combinaisons invalides (`--pull` + `--check`, `--method agy` + `--scope workspace`), vérifie la présence de chaque dépôt et `install.py`.
  3. **Exécution topologique :** lance `<repo>/install.py` dans l'ordre `gravity -> gravity-workflow -> gravity-metrics -> gravity-architect` (inversé pour `--uninstall`).
  4. **Par plugin (`_shared.installer_core`) :** copie `plugin/` (sans symlinks/jonctions), réécrit `"python3"` sur la copie installée sous Windows (`--fix-python-cmd`, sauf `--no-fix-python`), exécute `validate.py --strict`, et enregistre la provenance dans `$GRAVITY_HOME/core/sources.json` (portée `global`, hors `--dry-run`).
  5. **Initialisation `$GRAVITY_HOME` (`init_env.py`) :** crée `$GRAVITY_HOME/{core,workflow,metrics,architect,signals}/`, scanne `*/config/module.json` v1, valide `plugin_name == plugin.json:name` et écrit `$GRAVITY_HOME/core/modules.json` atomiquement (`temp + fsync + os.replace`).
- **Branches d'erreur / récupération :** si `validate.py --strict` échoue après copie, `installer_core` restaure/supprime la copie défectueuse (**rollback automatique**) et `ecosystem_install.py` stoppe au premier échec (`exit 1`).

### 1C. `/gravity status`, `/gravity modules` & `/gravity doctor`

- **Acteurs :** Utilisateur, `init_env.py`, `core/doctor.py`.
- **Déclencheur :** `init_env.py --status [--json]`, `--check [--json]`, ou `--migration-plan [--shell auto|powershell|bash] [--json]`.
- **Étapes (100 % lecture seule, 0 token si CLI) :**
  1. Lit `core/modules.json` et revalide chaque `config/module.json` v1 + `plugin.json` sur disque (y compris champs `SPI-1` `dashboard`, `SPI-2` `capture_policy`, `SPI-3` `signals`).
  2. Contrôle `mcp_config.json`, sonde la version App Antigravity (`winreg` sous Windows ; `snap list antigravity` / `dpkg-query` sous Linux ; alerte si `< 2.34.0`), détecte les dossiers obsolètes (`~/.gemini/gravity-*`, `~/.gravity`), vérifie la lisibilité de `ateliers.json`, `history.jsonl`, `runs.jsonl`.
  3. Sous `--migration-plan`, produit un script manuel en 4 étapes prêt à copier-coller sans écrire sur le disque.
- **Branches d'erreur :** sortie `1` uniquement en cas de registre corrompu ou de contrat `module.json` invalide.

### 1D. `/gravity update` (`core/updater.py`)

- **Acteurs :** Utilisateur, `core/updater.py`, `core/sources.json`.
- **Déclencheur :** `init_env.py --check-updates` (RO) ou `--update [--force] [--modules CSV] [--link PATH] [--repos-root DIR] [--offline] [--dry-run] [--json]`.
- **Étapes :**
  1. Lit `$GRAVITY_HOME/core/sources.json` en rejetant tout symlink/jonction (`_shared.path_safety`).
  2. Sous `--link` / `--repos-root`, met à jour ou résout les dépôts locaux valides (`plugin/plugin.json` + `install.py`).
  3. Sous `--check-updates`, sonde `git status` / `git rev-list` en RO.
  4. Sous `--update`, si non `--offline`, exécute `git pull --ff-only` par dépôt (saute proprement `dirty`, `detached`, `no_upstream`, `diverged` sauf logique compatible), vérifie `sync_shared` si `gravity` local présent, puis réinstalle **compagnons d'abord, puis `core`**, et rafraîchit `core/modules.json`.
- **Branches d'erreur :** isolation stricte par dépôt ; un échec sur un dépôt n'interrompt pas les suivants et fait retourner `exit 1` en fin d'exécution.

### 1E. `/gravity export` & `/gravity import` (`core/bundle.py`)

- **Acteurs :** Utilisateur, `core/bundle.py`.
- **Déclencheur :** `--export [--out PATH] [--include-atelier PATH] [--set-drive-dir PATH]` ou `--import ZIP [--dry-run]`.
- **Étapes Export :**
  1. Collecte uniquement les fichiers portables (`metrics/`, `workflow/*/profile.json`, `architect/ateliers.json`, atelier optionnel) en excluant strictement `core/modules.json`, `core/sources.json`, `workflow/live_workspaces.json`, `metrics/session_meta.json`, `*.lock`, `*.db-wal`, `*.db-shm`, symlinks/jonctions, `.git`, `__pycache__`, `.venv`.
  2. Calcule le SHA-256 de chaque entrée dans `manifest.json` et écrit le ZIP atomiquement (`temp + fsync + os.replace`).
- **Étapes Import (fail-closed en mémoire) :**
  1. Ouvre et valide intégralement le ZIP **en mémoire avant toute écriture disque** (`EC-4`) : rejette toute traversée `..`, chemin absolu, lettre de lecteur Windows, caractère `NUL`, symlink/jonction ou divergence SHA-256.
  2. Remappe les chemins cibles vers le `$GRAVITY_HOME` courant et écrit atomiquement (ou simule sous `--dry-run`).

### 1F. `/gravity help` (`--guide`)

- **Déclencheur :** `init_env.py --guide`.
- **Sortie :** affiche en texte intégral non tronqué la boucle d'usage en 3 étapes, les commandes de tous les modules enregistrés et les pointeurs `docs/`, sortie `0`.

---

## Famille 2 — Dashboard unifié MCP (`gravity_dashboard` SEP-1865)

- **Acteurs :** Utilisateur, Hôte Antigravity (`global` / `aux_pane`), Modèle LLM (appelle uniquement `open_gravity_dashboard`), Serveur MCP `gravity/plugin/mcp/server.py`, `dashboard/api.py`, Dispatcher `SPI-1` (`spi.py`) + fournisseurs compagnons (`dashboard_provider.py`).
- **Préconditions :** Serveur `gravity_dashboard` déclaré dans `mcp_config.json` ; hôte Antigravity `>= 2.34.0` pour l'UI HTML5 SEP-1865 (repli texte gracieux si `< 2.34.0`).
- **Déclencheur :** Clic barre latérale/`aux_pane` `Gravity`, `/gravity dashboard`, ou handoff `SYSTEM_MESSAGE` émis par `gravity-metrics`.
- **Étapes :**
  1. **Négociation MCP :** l'hôte démarre `python3 plugin/mcp/server.py` (stdio JSON-RPC 2.0) ; `initialize` négocie `io.modelcontextprotocol/ui` / `com.google.antigravity/ui`.
  2. **Découverte (`tools/list`) :** expose exactement 10 outils :
     - **Visible modèle + app (`1`) :** `open_gravity_dashboard(view?, project?, ws?, atelier?, target?, metrics_sub?, module_id?)`.
     - **App uniquement `visibility: ["app"]`, 0 token LLM (`9`) :** `gravity_get_live_session`, `gravity_get_overview`, `gravity_get_workflow_state`, `gravity_get_metrics_state`, `gravity_get_session_detail`, `gravity_metrics_action`, `gravity_read_audit`, `gravity_get_architect_state`, `gravity_get_module_info`.
  3. **Ouverture (`open_gravity_dashboard`) :** `api.build_initial_summary(...)` construit un résumé texte concis (`0/0` par défaut hors vague active, **plus de `"0/8"`**) et attache `_meta.ui.resourceUri = "ui://gravity/dashboard.html"`.
  4. **Chargement UI (`resources/read`) :** `widget_html.render_dashboard_html()` sert un document HTML5 pure-DOM (`< 150` KiB, `0` `innerHTML`, `0` requête HTTP externe) offrant les 4 onglets cœur (**En direct**, **Projets**, **Historique**, **Système**) + onglets OCP dynamiques via `generic_provider.py` / `SPI-1`.
  5. **Rafraîchissement incrémental (0 token LLM) :** l'UI appelle les endpoints `gravity_get_*` en passant `since_signature`.
     - `api.py` route les vues cœur vers `core_provider` / `live_provider` (`_shared.transcript_reader` + `live_progress.py`) et délègue les domaines compagnons (`architect`, `metrics`, `workflow`) via **`SPI-1`** aux `dashboard_provider.py` enregistrés dans `core/modules.json` (`shell=False`, timeout `15s`).
     - Si la signature est inchangée -> `dashboard/providers/__init__.py::unchanged_response()` (`~L56`) retourne immédiatement `{"changed": false, "unchanged": true}`.
     - Si la charge dépasse `450 000` B -> `dashboard/providers/__init__.py::enforce_payload_budget()` (`~L300`) réduit de manière déterministe les listes historiques.
  6. **Actions interactives (0 token LLM) :** depuis l'onglet **Historique**, l'utilisateur déclenche `gravity_metrics_action(action=record|update|update-meta|ignore|unignore|remove, ...)`. `SPI-1` / `metrics_actions` valide l'identifiant cible (`^[A-Za-z0-9][A-Za-z0-9._:@-]{0,127}$`) et exécute `cli.py --json` (`shell=False`, timeout `20s`).
  7. **Lecture d'audit isolée (`gravity_read_audit`) :** vérifie que le chemin demandé réside strictement sous `<atelier>/audits/agents/` (sans symlink/jonction ni `..`) et rejette tout accès à `audits/code/`.
- **Branches d'erreur :** paramètres invalides -> JSON-RPC `-32602` ; `cli.py` absent -> `{ok: false}` sans casser la boucle MCP ; tentative d'accès à `audits/code/` -> rejet explicite.

---

## Famille 3 — Cycle de vie multi-dépôts (`Conception -> Planification -> Production -> Validation`)

- **Acteurs :** Propriétaire humain, Orchestrateur racine (session ouverte dans `gravity-workshop` uniquement), subagents `research` (RO), builders `/swarm` et reviewers à froid `/swarm` (ou `wave_runner.py` opt-in), `gravity-architect`, `gravity-workflow`, `gravity-metrics`, `gravity`.
- **Préconditions :** Workspace ouvert uniquement sur `gravity-workshop` (anti-collision `AGENTS.md`) ; posture RO stricte sur `../gravity*`.
- **Phase 0 — Statut nu (0 token LLM) :** `/gravity-architect` -> `pre_invocation_architect.py` exécute `atelier_status.py` en RO -> `terminate`.
- **Phase 1 — Conception :**
  1. Utilisateur saisit `/gravity-architect <instruction>`.
  2. Le hook `PreInvocation` de `gravity-metrics` consulte `capture_policy` dans `core/modules.json` (`SPI-2`) : si la sous-commande n'est pas exclue (`init|add|sync|status|archive|audit`) et n'est pas consultative, il démarre idempotentement la fenêtre `architect-<slug>` à l'étape courante du transcript.
  3. L'orchestrateur exécute `sync_tracking.py --workspace . --offline --print-delta` ; si `NO_EDITORIAL_CHANGES`, il ne relit pas les fiches inchangées.
  4. L'orchestrateur lance `research` en RO sur `../gravity*`, pose les questions de cadrage (`/grill-me` / `ask_question`, auto-clarté complète), effectue les 3 contrôles pré-spec (ROI/existant, `IMPACT.md`, `repo-standard.md`), et rédige `specs/YYYY-MM-DD-<slug>.md` avec identifiant `SPEC-<DOMAINE>-<NN>` et statut `validated`.
- **Phase 2 — Planification :**
  1. `research` relève les ancres exactes `::symbole ~Ln` dans les dépôts cibles.
  2. L'orchestrateur rédige les tâches bornées `tasks/YYYY-MM-DD-wN-<repo>-<slug>.md` (`TASK-<DOMAINE>-<NN>`, `Spec ID`/`Spec source`, `<= 5` fichiers code, `CHANGELOG.md` dans le worktree, profil `quick|standard|deep`).
  3. Exécution de `waves.py --check-waves --workspace .` : validation **fail-closed** (`EC-3` : `wave >= 1`, `<= 1` tâche/dépôt/vague, fichiers disjoints, DAG acyclique, `<= 5` fichiers code, ancres `::`/`~L`, `Spec source` existant et `status == validated`).
  4. **1 unique point de contrôle humain** (`RequestFeedback=True` / `ask_question`) avant production, suivi de `/compact`.
- **Phase 3 — Production (vague par vague) :**
  1. `waves.py --export-wave N --workspace . --out waveN.json` compile le contrat `wave_plan_v1` (`C9`, bloquant `draft`/`done`/`archived`/`cancelled`).
  2. **Moteur par défaut (`execution_engine == "swarm"`) :**
     - `swarm_wave.py prepare --wave-plan waveN.json --json` vérifie `expected_branch`, crée des worktrees détachés (`$GRAVITY_HOME/workflow/worktrees/` ou `~/gravity-worktrees` sous Snap Linux) et génère des briefs builder `<= 700` car. (avec directive Caveman 1 ligne).
     - L'orchestrateur lance les builders `/swarm` en parallèle ; chacun modifie code + tests + `CHANGELOG.md [Unreleased]`, exécute `validate.py --strict` et `unittest`, sans jamais `commit`/`push`/`tag`.
     - `swarm_wave.py diff --state <s.json> --json` indexe sélectivement les fichiers ajoutés (`git add -N`), extrait les `.patch` et génère les briefs reviewers à froid (`0` fork).
     - Les reviewers `/swarm` auditent `.patch` + `plan_file` (*Preuve ou Silence*) ; si `FAIL`, au maximum 1 passe de correction ciblée ; si `PASS`, `swarm_wave.py apply` applique sur la branche cible et `cleanup` supprime les worktrees.
  3. **Alternative opt-in (`execution_engine == "run_workflow"`) :** `wave_runner.py` exécute en parallèle par dépôt (saute `Planner` si `plan_file` présent, watchdogs `900s`/`360s`, application via `patch_apply.py` + nettoyage `try/finally`).
  4. L'orchestrateur commit localement sur la branche de travail (`[TASK-...]`) entre chaque vague.
- **Phase 4 — Validation & Clôture :**
  1. Porte fail-closed : `sync_shared.py --check` puis `audit_ecosystem.py --verify-parallel --strict` (`validate.py --strict`, `agy plugin validate ./plugin --strict`, `unittest` en parallèle `max_workers=4`, timeout `300s`). Blocage immédiat avant tout `push` en cas d'échec.
  2. `git push origin <branche_travail>` (jamais `--force`).
  3. Réinstallation locale **uniquement en fin de Phase 4** : `ecosystem_install.py --update --modules <...> --strict` + vérification `audit_ecosystem.py --check-installed`.
  4. Archivage `specs/` -> `specs/archive/` et `tasks/` -> `tasks/archive/` (`done`), mise à jour `ECOSYSTEM.md`/`ROADMAP.md`, puis `sync_tracking.py --offline --ack-editorial --print-delta`.
  5. Clôture télémétrie : `cli.py record <cid> -l "<slug>" --workspace . --update`.
  6. **Release (`merge -> main` + tag `vX.Y.Z`) :** exécutée **uniquement** sur approbation humaine explicite.

---

## Famille 4 — Exécution mono-dépôt (`gravity-workflow`)

- **Acteurs :** Développeur / Agent dans un dépôt unique, hooks Antigravity (`PreToolUse`, `PostToolUse`, `Stop` actifs ; `SessionStart` `"enabled": false`), `profile_engine.py`, `evo_engine.py`, `caveman_protocol.py`, `review_pipeline.py`, `/swarm`, `evals/run_suite.py`.
- **Étapes :**
  1. **`SessionStart` (`session_start_caveman.py`, désactivé `"enabled": false` dans `plugin/hooks.json`) :** *(script et skill `/caveman` conservés, sans injection automatique au démarrage)* résout le workspace, charge `$GRAVITY_HOME/workflow/workspaces/<slug>/profile.json` (par défaut `standard`, `caveman: lite`, `execution_engine: swarm`), et émet la directive Caveman si activé (`0` étape si `off`). L'auto-clarté (prose complète) reste impérative sur refus `PreToolUse`, confirmations irréversibles et `/grill-me`/`ask_question`.
  2. **`PreToolUse` (`pre_tool_guard.py`) :** intercepte les 17 outils (`SHELL_TOOLS`, `FILE_WRITE_TOOLS`, `FILE_READ_TOOLS`, `DIR_READ_TOOLS`, `WORKFLOW_TOOLS`, outils associés). Contrôle secrets, commandes destructrices (`rm -rf`, `git push --force`, `DROP`), auto-modification harnais (`hooks.json`, `01-safety-boundaries.md`), et AST de `python -c` / `run_workflow` (`python_ast*.py`, `inline_scripts.py`). Émet `{"decision": "allow"|"force_ask"|"deny"}` sortie `0` (**fail-closed** `force_ask` sur toute erreur/JSON vide).
  3. **`PostToolUse` (`post_tool_format.py`) :** lance `ruff`/`black`/`prettier` (si présents) sur les fichiers hors `.agents/`, puis émet strictement `{}` sortie `0`.
  4. **`--no-verify` éphémère & commandes `/caveman` :** `profile_engine.py set` met à jour `profile.json` (`quick|standard|deep|evo`, `--caveman`, `--engine`, modèles A/B) mais refuse par `ValueError` toute tentative de persister `--no-verify` ou `unsafe`. `/caveman commit` génère un commit `<= 50` car. ; `/caveman compress <file>` crée une sauvegarde `.original` en bloquant les fichiers sensibles.
  5. **Exécution mono-dépôt :** `/swarm` (`workspace="share"`) ou `review_pipeline.py` opt-in (`Planner -> Builder -> Reviewer`, `Preuve ou Silence`, `BLOCKER`/`MAJOR` => `FAIL`).
  6. **`Stop` (`stop_session_logger.py`) :** ajoute une entrée à `runs.jsonl` sous verrou `_shared.file_lock`, puis `evo_engine.evolve_on_stop` lit `SPI-3` (`$GRAVITY_HOME/signals/session-metrics/<slug>.json`, minimum 2 sessions archivées) + erreurs récentes et met à jour uniquement `suggested_profile` consultatif sans toucher au profil actif.

---

## Famille 5 — Télémétrie, métriques et séparation des audits (`gravity-metrics`)

- **Acteurs :** Utilisateur, `session_start_metrics.py` *(hook `SessionStart` désactivé `"enabled": false`)*, `pre_invocation_metrics.py`, `scripts/cli.py`, moteur `metrics/` (`collector` décomposé, `history`, `lifecycle`, `pricing`, `workspace_resolver`, `audits_reader`), fournisseur `SPI-1` `metrics`.
- **Étapes :**
  1. **`SessionStart` (`session_start_metrics.py`, séparé en entrée dédiée `"enabled": false` dans `plugin/hooks.json`, `PreInvocation` actif) :** *(handler conservé sans déclenchement auto)* associe `conversation_id` racine -> `(cwd, project)` dans `$GRAVITY_HOME/metrics/session_meta.json`, en ignorant tout worktree (`/.gemini/antigravity/worktrees/`, `~/gravity-worktrees/`).
  2. **`PreInvocation` (`pre_invocation_metrics.py`) :**
     - `/gravity-metrics` nu -> `SYSTEM_MESSAGE` redirigeant vers `open_gravity_dashboard(view="metrics")`.
     - `/gravity-metrics start [label]` -> démarre la fenêtre dans `active_captures.json`, répond en Markdown **0 token LLM** (`terminate`).
     - `/gravity-metrics stop|finish|record [label]` -> déclenche collecte/enregistrement (`history.jsonl`, `reports/<slug>.json`, `METRICS.md`) et émet le handoff vers `view="metrics", metrics_sub="sessions", target=slug` (protégé contre la double injection via lecture fin de transcript).
     - `/gravity-metrics pending` -> liste les sessions non archivées et oriente vers `metrics_sub="pending"`.
     - Commande tierce déclarée dans `core/modules.json:capture_policy` (`SPI-2`, ex. `/gravity-architect <action>`) -> démarre idempotentement la capture à l'étape du tour courant.
  3. **CLI complète (`cli.py` — 10 sous-commandes, toutes compatibles `--json`) :** `start`, `add`, `record` (alias `archive`), `pending`, `list`, `inspect`, `remove`, `update-meta`, `ignore`, `unignore`.
  4. **Collecte, pricing et signal `SPI-3` :** `transcript_index` + `_shared.transcript_reader` lisent `brain/<cid>/.system_generated/logs/transcript.jsonl` et `agent_tree` découvre récursivement les subagents/swarm ; `pricing.py` applique `pricing_catalog.json` (`2026_nov_standard`, `2027_standard`) ; `workspace_resolver.py` classe `atelier` vs `code` ; `history.py` écrit atomiquement sous verrou fail-closed `_shared.file_lock` ; `signal_bus` publie `$GRAVITY_HOME/signals/session-metrics/<workspace_slug>.json` (`SPI-3`).
  5. **Isolation des audits (`audits_reader.py`) :** lit en RO strict `gravity-workshop/audits/agents/*.md` pour la sous-vue `Audits` ; rejette `audits/code/`, `..` et tout symlink/jonction.

---

## Famille 6 — Récupération erreurs, hors-ligne, Windows et Linux Snap

### 6A. Exécution 100 % hors-ligne (`--offline`)
- `ecosystem_install.py` et `audit_ecosystem.py` fonctionnent à `100 %` sans réseau.
- `sync_tracking.py --offline --skip-antigravity` ignore la requête HTTP vers `antigravity.google/docs/changelog.md` et exploite le cache local `tracking/antigravity/`.
- `/gravity update --offline` saute `git pull` et réinstalle proprement depuis les clones Git locaux.

### 6B. Compatibilité et récupération Windows
- **Encodage console `cp1252` :** chaque script/hook appelle `reconfigure(encoding="utf-8", errors="replace")` dès l'entrée (`_shared.hook_runtime`).
- **Piège alias Microsoft Store `"python3"` :** les manifestes sources conservent `"python3"` ; `_shared.installer_core` exécute `has_real_python3()` + `--fix-python-cmd` sur la copie installée pour substituer `sys.executable` / `python` / `py -3`, avec rollback complet si `validate.py --strict` échoue.
- **Jonctions NTFS :** `_shared.path_safety.is_symlink_or_junction()` détecte les liens symboliques et jonctions sous Python 3.10+ (y compris avant 3.12 `is_junction`), empêchant toute fuite hors racine lors de l'installation, du nettoyage ou de `/gravity import`.
- **Verrous fichiers Windows (`WinError 5/32/33`) :** `_shared.file_lock` exécute `msvcrt.locking(..., msvcrt.LK_NBLCK, 1)` avec réessais bornés et échoue explicitement (`TimeoutError`, jamais de passage silencieux sans verrou) ; `atomic_io` applique une boucle de réessai sur `os.replace`.
- **Prévention CRLF/BOM :** `.gitattributes` `eol=lf`, écriture `newline="\n"`, contrôle strict BOM/CRLF dans `validator_core` et `audit_ecosystem.py`.

### 6C. Récupération confinement Snap `/snap/bin/agy` sous Linux (`EC-6`)
- **Worktrees :** lorsqu'un environnement Linux utilise `/snap/bin/agy` et que la cible par défaut est sous un dotdir caché (`~/.gemini/...`), `worktree_ops.py` et `swarm_wave.py` basculent automatiquement vers `$GRAVITY_WORKTREE_BASE` ou `~/gravity-worktrees`.
- **Validation plugin :** lorsque `agy plugin validate` doit inspecter un plugin situé sous `~/.gemini/`, `validator_core` / `audit_checks.py` copient temporairement `plugin/` dans un répertoire non caché lisible par Snap, exécutent `agy plugin validate ./plugin --strict`, et suppriment le dossier temporaire dans un bloc `finally`.

### 6D. Récupération hooks, état corrompu et crash worktree
- **`PreToolUse` en défaut :** émet `{"decision": "force_ask"}` sortie `0` (jamais `allow` ni crash).
- **`PreInvocation` / `SessionStart` *(désactivé par défaut)* / `Stop` en défaut :** émettent `{}` sortie `0` afin de ne jamais bloquer le tour utilisateur.
- **Worktree `/swarm` ou `wave_runner` interrompu :** `try/finally` appelle `cleanup_worktree_best_effort` protégé par liste blanche/garde-fous (interdiction de supprimer la racine workspace, `.git`, `.agents`, ou `plugin/`) ; une capture métriques tronquée se répare via `cli.py record <cid> --update`.
