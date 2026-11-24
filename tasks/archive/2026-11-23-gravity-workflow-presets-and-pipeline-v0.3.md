# `gravity-workflow` : refonte presets, pipeline & stockage v0.3

- **Dépôt cible :** `gravity-workflow` (`../gravity-workflow`)
- **Branche attendue :** `dev` *(aucun commit sur `main`, aucun `git push` ni tag)*
- **Spec source :** `specs/archive/2026-11-23-gravity-workflow-presets-and-pipeline-v0.3.md` *(atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-23` — `done` *(livré sur `dev` commit `ae6c50c`)*

---

## Contexte & Objectif
L'audit de `gravity-workflow v0.2.1` et le micro-test empirique `run_workflow` ont confirmé : (1) `review_pipeline.py` et `run_suite.py` échouent silencieusement sur leurs imports locaux car `__file__` est absent (`has_dunder_file: false`) et `os.environ` bloqué, forçant 100 % des runs sur `high/slow/safe` sans `Caveman` ni `live_state.json` ; (2) seules 7 clés fonctionnelles sur 21 sont lues dans `get_active_preset()`, `medium` (`inherit`) coûte 2× plus cher que `high` (`pro`) sur Gemini 4 Neon, `ultra` gaspille `xhigh` sur `Builder` et contredit `native_swarm` ; (3) `SessionStart`/`Stop`/`evo`/`Live` sont inactifs quand `.agents/gravity-workflow/` n'existe pas, et `evo` rétrograde en `flash_lite` les dépôts `< 80` fichiers ou avec de bons résultats ; (4) `Planner`/`Reviewer` accumulent des `read_file` en échec (`AUD-02-01`).

L'objectif est de fiabiliser le runtime `run_workflow`, simplifier les presets en **3 profils 100 % exécutés (`quick` / `standard` / `deep`)** avec **protocole A/B sur les modèles**, et centraliser le stockage runtime sous **`$GRAVITY_HOME/workflow/workspaces/<hash>/`** avec **`evo` consultatif**.

---

## Décisions figées

### 1. Correctif P0 `review_pipeline.py` & `run_suite.py` + `AUD-02-01`
- **Résolution `PLUGIN_ROOT` sans `__file__` ni `os.environ` (validée empiriquement) :**
  `Path(__file__).resolve().parent.parent` (si `__file__` présent) → `Path(args["plugin_root"])` → `WS_ROOT / "plugin"` → `WS_ROOT / ".agents/plugins/gravity-workflow"` → `Path.home() / ".gemini/config/plugins/gravity-workflow"`. Injecter `observability/` (et `evals/` dans `run_suite.py`) dans `sys.path`. En cas d'échec, logger explicitement l'exception dans `log()` (jamais de fallback silencieux).
- **Skip `Planner` sur plan fourni :** dès que `args.get("plan")` est fourni non vide, sauter le `Planner` séparé même en `standard` ou `deep` (sauf override explicite).
- **Pré-collecte d'arborescence & `validation_summary` (`AUD-02-01`) :**
  - `review_pipeline.py` collecte en pur Python une liste bornée des fichiers du dépôt (hors `.git`, `__pycache__`, `node_modules`, `.venv`) et l'injecte dans les prompts `Planner` et `Reviewer` — **sans jamais ajouter `run_command` aux agents lecture seule (`FORBIDDEN_READONLY_TOOLS` intact)**.
  - Ajouter `validation_summary` dans `BUILD_SCHEMA` pour transmettre au `Reviewer` les commandes/sorties de vérification déjà lancées par le `Builder`, plus repli diff sûr si `Non-Workspace File Access` est restreint.

### 2. Refonte presets : 3 profils 100 % exécutés + protocole A/B modèles (W1)
- **3 profils (`LEVEL_PRESETS`) + alias rétrocompatibles (`low→quick`, `medium→standard`, `high/ultra→deep`) :**
  - **`quick`** : exécution directe mono-fil (zéro `review_pipeline`) ; si pipeline forcé : `Builder` `"flash"` sans `Planner`, `0–1` remédiation (plus de `flash_lite` imposé pour le code).
  - **`standard`** *(défaut)* : direct sur tâche triviale ; `review_pipeline` sur lot significatif sans `Planner` si `plan`/handoff existe (`plan="flash"`, `build="flash"`, `review="pro"`, `1` remédiation ; repli `"flash"` si `allow_pro=False`).
  - **`deep`** : `Planner` `"pro"` (si non cadré) → `Builder` `"flash"` (`"pro"` sur override explicite) → `Reviewer` `"pro"` (`2` remédiations) ; suggestion `/plan /grill-me` / `/boost` / `/swarm` à l'initiative utilisateur uniquement (retrait `swarm_cross_model` et `Carbon /effort xhigh`, conforme `native_swarm/SKILL.md`).
- **Simplification des axes & suppression des 14 clés mortes :**
  - Supprimer l'axe `slow`/`fast` (accepter les mots-clés en alias tolérés sans crash).
  - **`unsafe` / `--no-verify` strictement éphémère :** applicable à 1 tâche / 1 invocation `run_workflow` uniquement, **jamais persisté** dans `profile.json`.
  - **`caveman` :** `"lite"` par défaut sur les 3 profils (`"full"` auto uniquement en Phase 3 sur contexte/coût élevé sain).
  - Nettoyer `get_active_preset()` pour ne retourner que les clés réellement lues/utiles (zéro clé morte ; `skip_verification` dérivée proprement).
- **Expérimentation A/B attribution des modèles :**
  - Exposer/maintenir `--plan-model`, `--build-model`, `--review-model` (`inherit` | `flash_lite` | `flash` | `pro`, `model_overrides` dans `profile.json`, et `Args` `review_pipeline.py`).
  - Journaliser `preset_profile` et `role_models` effectifs dans `runs.jsonl` et `live_state.json`, et documenter le protocole A/B (avec comparateur `gravity-metrics`) dans `docs/modes-and-routing.md`.

### 3. Stockage centralisé `$GRAVITY_HOME/workflow/workspaces/<hash>/` & `evo` consultatif (W2)
- **Stockage runtime centralisé :** sous `resolve_workflow_home() / "workspaces" / "<slug>-<sha256_8>"/` (`$GRAVITY_WORKFLOW_HOME` > `$GRAVITY_HOME/workflow` > `~/.gemini/gravity/workflow/`), stocker `profile.json`, `live_state.json`, `runs.jsonl` et `last_verified.patch` ; enregistrer `workspace_path` + `state_path` dans `live_workspaces.json` ; repli lecture seule sur `<ws>/.agents/gravity-workflow/profile.json` si présent. **Zéro fichier d'état écrit dans les workspaces cibles** (`.agents/` reste optionnel pour règles et `evals/cases.json`).
- **Cycle de vie actif partout :** `SessionStart`, `Stop`, `Live` et `gravity_profile` s'exécutent sur tous les dépôts sans nécessiter `/gravity-workflow init`.
- **`evo` comportemental consultatif :** supprimer le comptage `< 80` fichiers et toute chute vers `low`/`flash_lite` ; évaluer uniquement rejets `Reviewer`, erreurs outils/tests, `guard_deny_recent`, `eval_pass_rate` (et plus tard signaux `metrics` Phase 3) pour exposer `suggested_profile` (`standard` | `deep`) + motif dans `status` et `live_state.json` sans muter silencieusement le profil actif.

---

## Périmètre
- **Inclus :** `plugin/observability/{profile_engine.py,caveman_protocol.py,hook_runtime.py,state_writer.py}`, `plugin/workflows/review_pipeline.py`, `plugin/evals/run_suite.py`, `plugin/hooks/{session_start_caveman.py,stop_session_logger.py}`, `plugin/scripts/{init_workspace.py,validate.py,validators/*}`, `plugin/skills/{gravity-workflow,caveman}/SKILL.md`, `plugin/agents/{planner,builder,reviewer}.md`, `docs/`, `README.md`, `CHANGELOG.md` (`## [Unreleased]`), `tests/` & `plugin/scripts/test_unit.py`.
- **Exclu :** implémentation de `metrics_signals.py` et cure `SKILL.md <= 6 Ko` (traités juste après en Phase 3 sur cette base saine) ; découpage SRP monolithique de `safety_policy.py` et `test_unit.py` (Phase 6) ; merge `main`, tag ou `git push`.

## Fichiers probables
- `plugin/workflows/review_pipeline.py`, `plugin/evals/run_suite.py`
- `plugin/observability/{profile_engine.py,caveman_protocol.py,hook_runtime.py,state_writer.py}`
- `plugin/hooks/{session_start_caveman.py,stop_session_logger.py}`
- `plugin/agents/{planner,builder,reviewer}.md`, `plugin/skills/{gravity-workflow,caveman}/SKILL.md`
- `plugin/scripts/{init_workspace.py,validate.py,test_unit.py}`, `plugin/scripts/validators/{base.py,plugin_validator.py,workspace_validator.py}`
- `docs/{modes-and-routing.md,observability.md,agents-and-workflows.md,architecture.md}`, `README.md`, `CHANGELOG.md`, `tests/`

---

## Invariants à respecter (`../gravity-workflow/AGENTS.md`)
- Branche **`dev`** obligatoire ; *Conventional Commits* ; Git & versioning gérés par le chef d'orchestre uniquement (sous-agents/workers `swarm` ne committent/poussent/taguent jamais).
- **KISS, YAGNI, DRY, SOLID, CUPID** ; **100 % stdlib Python 3** dans `plugin/`, `workspace-template/`, `install.py`, `uninstall.py`, `tests/` ; **UTF-8 sans BOM** et **LF** stricts.
- **Intégrité du socle :** garder `"python3"` dans `hooks.json`/`sidecar.json`, préserver tout plugin `gravity` Core existant (`config/module.json` `id: "core"`), zéro `Module XX` dans `plugin/skills/` et `docs/`, `FORBIDDEN_READONLY_TOOLS` intact dans `planner.md` et `reviewer.md`.
- Documentation vivante synchronisée sous `docs/` dans le même lot ; tests 100 % isolés (`TemporaryDirectory`, zéro accès `~/.gemini/`).

## Critères d'acceptation & Vérifications obligatoires
- [ ] `review_pipeline.py` et `run_suite.py` résolvent `PLUGIN_ROOT` et importent `observability`/`evals` sans `__file__` ni `os.environ` (et sans fallback silencieux), sautent `Planner` quand `plan` est fourni, et injectent arborescence bornée + `validation_summary`.
- [ ] 3 profils (`quick`, `standard`, `deep`) + alias (`low`/`medium`/`high`/`ultra`) sans clé morte, `unsafe` non persisté, `caveman lite` défaut, `model_overrides` journalisés pour essais A/B.
- [ ] État runtime sous `$GRAVITY_HOME/workflow/workspaces/<hash>/` (zéro écriture `.agents/` par défaut) ; `evo` consultatif (`standard`/`deep`) sans chute `flash_lite`.
- [ ] Commandes passées avec `0` erreur après la dernière édition :
  ```powershell
  python plugin/scripts/validate.py --strict
  python plugin/scripts/validate.py --workspace workspace-template --strict
  agy plugin validate ./plugin --strict
  python plugin/scripts/test_unit.py
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

---

## Transmission & Retour attendu (`gravity` + `gravity-architect`)
- **Transmission possible via `/gravity-bridge` :** après **feu vert humain unique** avant tout `dispatch=true`.
- **Retour attendu pour `gravity-studio` :** fournir via `reply_thread` (ou à l'utilisateur) la liste des fichiers modifiés, le hash commit sur `dev`, le résultat exact des 5 vérifications obligatoires et l'entrée `CHANGELOG.md`.
