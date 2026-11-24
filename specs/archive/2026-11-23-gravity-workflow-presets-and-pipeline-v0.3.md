# Refonte presets, pipeline et stockage Workflow v0.3

- **Date :** 2026-11-23
- **Statut :** `done` *(livré sur `dev` : `gravity-workflow@ae6c50c`)*
- **Projets impactés :** `gravity-workflow`
- **Compatibilité Antigravity :** App `v2.34.0+` / CLI `agy v1.5.14`
- **Handoffs :** [`2026-11-23-gravity-workflow-presets-and-pipeline-v0.3.md`](../../handoffs/archive/2026-11-23-gravity-workflow-presets-and-pipeline-v0.3.md) (`done`)

---

## 1. Problème & Critères de succès

### Problème vérifié dans `gravity-workflow v0.2.1`
L'audit du code, des runs réels (`audit-01`/`audit-02`) et le micro-test empirique `run_workflow` révèlent 5 défauts majeurs :
1. **Bug P0 — `review_pipeline.py` & `run_suite.py` cassés dans `run_workflow` :** dans l'environnement Python embarqué (`3.13.18`) de `run_workflow`, **`__file__` est absent** (`"has_dunder_file": false`) et `os.environ` est bloqué en inline. `review_pipeline.py` échoue silencieusement sur ses 3 imports locaux (`profile_engine`, `caveman_protocol`, `state_writer`) → **100 % des runs tombent sur le fallback `high/slow/safe`**, `Caveman` n'a jamais été injecté (`0/14` agents) et `live_state.json` n'est jamais écrit ; `run_suite.py` crashe sur `eval_checks` / `CASES_PATH`.
2. **Surface boursouflée et largement fictive (100 états / 14 clés mortes) :** seules **7 clés fonctionnelles sur 21** retournées par `get_active_preset()` sont lues en Python (`preset["skip_verification"]` elle-même est ignorée dans `review_pipeline.py` L158). En plus, `args["plan"]` est ignoré en mode `slow`, relançant un `Planner` même avec un handoff déjà cadré.
3. **Calibrage Gemini 4 & `native_swarm` sous-optimal :**
   - **Inversion de coût `medium` > `high` :** sur Gemini 4 Neon (`$3/$15`), `medium` (`inherit`) coûte **2× plus cher** que `high` (`pro` → `hydrogen-tiered-xhigh`, `$1.50/$7.50`).
   - `ultra` met `build_model="pro"` (latence et tokens `xhigh` sur éditions mécaniques), cite `Carbon (/effort xhigh)` (plafonné à `high`) et active `swarm_cross_model: True` en contradiction avec `native_swarm/SKILL.md` (`disable-model-invocation: true`, même modèle sauf demande utilisateur).
   - `unsafe` / `fast` restent persistés indéfiniment dans `profile.json` ; `caveman` passe en télégraphique `full` dès `high`/`ultra`.
4. **Scoring `evo` cassé *(bloque la Phase 3 `metrics_signals.py`)* :** plafond statique `60/100`, et tout dépôt `< 80` fichiers (6/6 dépôts Gravity) tombe en `low` (`flash_lite`) après `clean_streak >= 3` — même un dépôt `init full` avancé chute en `low` dès `evals 100 %` (`-5`) ou futur bonus `-5` Phase 3.
5. **Schisme de stockage & 58 erreurs `read_file` (`AUD-02-01`) :** `SessionStart`/`Stop`/`evo`/`Live` exigent `.agents/gravity-workflow/profile.json` dans le workspace (actif sur `0/6` dépôts locaux), tandis que `review_pipeline.py` écrit `.agents/gravity-workflow/observability/last_verified.patch` dans les dépôts. Par ailleurs, `Planner`/`Reviewer` n'ont plus `find_by_name`/`list_dir` ni `run_command` (`FORBIDDEN_READONLY_TOOLS`) et accumulent les `read_file` spéculatifs en échec.

### Critères de succès mesurables
1. **Runtime `run_workflow` 100 % fonctionnel (`0` fallback silencieux) :** résolution déterministe de `PLUGIN_ROOT` sans `__file__` ni `os.environ` validée par le micro-test empirique (`sys.path.insert` + `import profile_engine` vérifié).
2. **Suppression des 58 erreurs `AUD-02-01` sans ouvrir `run_command` :** `review_pipeline.py` pré-collecte en pur Python l'arborescence bornée des fichiers et `BUILD_SCHEMA` porte `validation_summary`.
3. **3 profils clairs, 100 % exécutés (W1) :** `quick` / `standard` / `deep` (alias rétrocompatibles `low`/`medium`/`high`/`ultra`), suppression de l'axe `slow`/`fast`, `unsafe` strictement éphémère (`1` tâche), `caveman` `lite` par défaut, zéro clé morte + **protocole d'expérimentation A/B sur l'attribution des modèles par rôle**.
4. **Stockage 100 % centralisé & `evo` consultatif (W2) :** état runtime migré sous `$GRAVITY_HOME/workflow/workspaces/<hash>/` (`profile.json`, `live_state.json`, `runs.jsonl`, `last_verified.patch`), actif partout sans `init`, et `evo` purement comportemental consultatif (`standard ↔ deep`, jamais de chute `flash_lite`).
5. **Prérequis Phase 3 :** débloque l'intégration sûre de [`2026-11-23-optimisation-tokens-metrics-workflow.md`](../2026-11-23-optimisation-tokens-metrics-workflow.md).

---

## 2. Résultat du micro-test empirique `run_workflow` (`2026-11-23`)

Exécuté en lecture seule sur Antigravity `App v2.34.0+` / Python embarqué `3.13.18` :
- `"has_dunder_file": false` (`__file__` indisponible dans `run_workflow`) ; `os.environ` refusé par `safety_policy.py` en inline.
- **`sys.path.insert(0, str(obs_dir))` + `import profile_engine` réussit à 100 %** dès que `PLUGIN_ROOT` est résolu sans `__file__` ni `os.environ` :
  `Path(__file__).resolve().parent.parent` (si `__file__` existe) → `Path(args["plugin_root"])` → `WS_ROOT / "plugin"` → `WS_ROOT / ".agents/plugins/gravity-workflow"` → `Path.home() / ".gemini/config/plugins/gravity-workflow"`.

---

## 3. Options & Arbitrage (décisions W1–W2)

| Axe | Décision retenue | Alternatives écartées |
|---|---|---|
| **W1. Presets & axes** | **3 profils 100 % exécutés (`quick` / `standard` / `deep`)** + alias `low`/`medium`/`high`/`ultra`, suppression `slow`/`fast`, `unsafe` éphémère 1 tâche, `caveman` `lite` par défaut + **protocole A/B modèles par rôle**. | Conserver 4 paliers + `slow`/`fast` et 14 clés mortes ; supprimer totalement `quick`. |
| **W2. Stockage & `evo`** | **État runtime 100 % sous `$GRAVITY_HOME/workflow/workspaces/<hash>/`** (repli RO sur `.agents/gravity-workflow/profile.json`) + **`evo` comportemental consultatif** (`standard ↔ deep`, zéro mutation silencieuse ni `flash_lite`). | Garder l'état runtime dans `.agents/` des dépôts ; conserver `evo` auto-mutant ou le seuil `< 80` fichiers. |

---

## 4. Architecture retenue

### 4.1 Correctif P0 `review_pipeline.py` & `run_suite.py` + anti-erreurs `AUD-02-01`
1. **Résolution `PLUGIN_ROOT` & journalisation :** appliquer la chaîne déterministe sans `__file__` ni `os.environ` dans `review_pipeline.py` et `run_suite.py` ; si le chargement échoue malgré tout, logger explicitement l'erreur dans `log()` (zéro fallback silencieux).
2. **Saut automatique du `Planner` sur plan fourni :** dès que `args.get("plan")` est non vide (ex. handoff déjà cadré), sauter le `Planner` séparé même en `standard` ou `deep` (sauf demande explicite).
3. **Pré-collecte d'arborescence & `validation_summary` (`AUD-02-01`) :**
   - Avant de lancer `Planner`/`Reviewer`, `review_pipeline.py` collecte en pur Python une liste bornée des chemins suivis/pertinents du dépôt (excluant `.git`, `__pycache__`, `node_modules`, `.venv`) et l'injecte dans leurs prompts → zéro devinette `read_file`, tout en préservant strictement `FORBIDDEN_READONLY_TOOLS` (aucun `run_command` ajouté aux agents lecture seule).
   - Ajouter `validation_summary` dans `BUILD_SCHEMA` pour transmettre au `Reviewer` les commandes et sorties exactes déjà exécutées par le `Builder` (évite les exécutions redondantes), et fournir un résumé diff sûr si `Non-Workspace File Access` restreint l'accès au worktree.

### 4.2 Les 3 profils effectifs & expérimentation A/B des modèles (W1)

| Profil | Alias acceptés | Déclenchement / Pipeline | Modèles par défaut *(si `allow_pro`)* | Remédiations |
|---|---|---|---|---|
| **`quick`** | `low` | Exécution directe mono-fil (zéro `review_pipeline`). Si pipeline forcé : `Builder` seul sans `Planner`. | `build="flash"` *(fini `flash_lite` imposé sur le code)* | `0–1` |
| **`standard`** *(défaut)* | `medium` | Direct sur tâche triviale ; `review_pipeline` sur lot significatif **sans `Planner` si `plan`/handoff fourni** (`Planner` `"flash"` sinon). | `plan="flash"`, `build="flash"`, `review="pro"` *(repli `"flash"` si `allow_pro=False`)* | `1` |
| **`deep`** | `high`, `ultra` | `Planner` (si non cadré) → `Builder` → `Reviewer`. Suggestion `/plan /grill-me` / `/boost` / `/swarm` à l'initiative utilisateur uniquement. | `plan="pro"`, `build="flash"` (`"pro"` sur override explicite), `review="pro"` | `2` |

- **Axes & garde-fous :**
  - Suppression de l'axe `slow`/`fast` (paramètre CLI toléré en alias déprécié sans crash ; documenté comme retiré).
  - **`unsafe` / `--no-verify` éphémère :** applicable uniquement sur une invocation ponctuelle (`Args` ou flag one-shot), **jamais persisté** dans `profile.json`.
  - **`caveman` :** `"lite"` par défaut sur les 3 profils (`"full"` automatique réservé au signal mesuré Phase 3 de contexte/coût élevé sans erreur).
  - **Nettoyage `get_active_preset()` :** suppression des 14 clés mortes (notamment `swarm_cross_model`, `use_swarm`, `parallelize_aggressively`, `workflow_strategy`, `review_style`, etc.) et lecture réelle de chaque clé conservée (`skip_verification` dérivée proprement). Retrait de `Carbon (/effort xhigh)` des descriptions.
- **Protocole expérimental A/B modèles par rôle :**
  - Conserver/exposer `--plan-model`, `--build-model`, `--review-model` (`inherit` | `flash_lite` | `flash` | `pro`, CLI `profile_engine.py`, `profile.json` `model_overrides`, et `Args` de `review_pipeline.py`).
  - Journaliser systématiquement `preset_profile` et `role_models` effectifs dans `runs.jsonl` et `live_state.json` (et les exposer dans le transcript/notes pour corrélation directe avec le comparateur A vs B de `gravity-metrics v0.5.0`).
  - Documenter dans `docs/modes-and-routing.md` un protocole A/B simple (même type de handoff, mesure coût USD, latence, erreurs et rejets Reviewer) avant tout nouvel ajustement des défauts.

### 4.3 Stockage centralisé `$GRAVITY_HOME/workflow/` & `evo` comportemental consultatif (W2)

- **Stockage runtime centralisé :**
  - Calculer un identifiant déterministe de workspace `<slug>-<sha256_8>` sous `resolve_workflow_home() / "workspaces" / <id>/` (`$GRAVITY_WORKFLOW_HOME` > `$GRAVITY_HOME/workflow` > `~/.gemini/gravity/workflow/`).
  - Y stocker `profile.json`, `live_state.json`, `runs.jsonl` et `last_verified.patch` ; enregistrer `workspace_path` + `state_path` dans `live_workspaces.json`.
  - Repli lecture seule sur `<ws>/.agents/gravity-workflow/profile.json` si le store centralisé n'a pas encore de `profile.json` pour ce workspace (rétrocompatibilité sans écriture dans le workspace cible).
  - `.agents/` du workspace redevient strictement optionnel (uniquement règles projet et `evals/cases.json` versionnables). Conséquence directe : `SessionStart` Caveman, `Stop`, `Live` et `gravity_profile` fonctionnent sur **100 % des dépôts** dès l'installation du plugin.
- **`evo` comportemental consultatif :**
  - Supprimer la pénalité taille `< 80` fichiers et toute possibilité de rétrograder vers `low`/`flash_lite`.
  - Calculer l'indicateur consultatif uniquement sur des signaux qualité/friction réels : taux d'échec `Reviewer`, erreurs outils/tests récentes, `guard_deny_recent`, `eval_pass_rate`, et (en Phase 3) signaux `history.jsonl` archivés.
  - Exposer `suggested_profile` (`"standard"` | `"deep"`), score et `recommendation_reason` dans `/gravity-workflow status` et `live_state.json`, **sans jamais écraser silencieusement le profil choisi par l'utilisateur**.

---

## 5. Impacts & Invariants vérifiés

Contrôle effectué contre [`tracking/projects/gravity-workflow.md`](../../tracking/projects/gravity-workflow.md) :
- **Fichiers impactés :** `plugin/observability/{profile_engine.py,caveman_protocol.py,hook_runtime.py,state_writer.py}`, `plugin/workflows/review_pipeline.py`, `plugin/evals/run_suite.py`, `plugin/hooks/{session_start_caveman.py,stop_session_logger.py}`, `plugin/scripts/{init_workspace.py,validate.py,validators/*}`, `plugin/skills/{gravity-workflow,caveman}/SKILL.md`, `plugin/agents/{planner,builder,reviewer}.md`, `docs/`, `README.md`, `CHANGELOG.md`.
- **Invariants respectés :** branche `dev`, 100 % stdlib Python 3, UTF-8 sans BOM, LF strict, préservation du plugin Core `gravity`, `"python3"` dans `hooks.json` et `sidecar.json`, zéro `Module XX` dans `plugin/skills/` et `docs/`, `FORBIDDEN_READONLY_TOOLS` intact (`planner.md`/`reviewer.md` sans `run_command`).
- **Tests (`tests/` + `plugin/scripts/test_unit.py`) :** tests isolés `TemporaryDirectory` (zéro accès `~/.gemini/`) sur résolution `PLUGIN_ROOT` sans `__file__`, 3 profils + alias rétrocompatibles, `unsafe` éphémère, `model_overrides`, stockage `$GRAVITY_HOME/workflow/workspaces/<hash>/`, `evo` consultatif sans chute `flash_lite`, pré-collecte arborescence + `validation_summary`.

---

## 6. Découpage en handoffs
1. [`2026-11-23-gravity-workflow-presets-and-pipeline-v0.3.md`](../../handoffs/archive/2026-11-23-gravity-workflow-presets-and-pipeline-v0.3.md) (`done`) — Lot unique structuré (`review_pipeline`/`run_suite` P0 + `AUD-02-01` + 3 profils & protocole A/B + stockage centralisé + `evo` consultatif + tests & docs).
