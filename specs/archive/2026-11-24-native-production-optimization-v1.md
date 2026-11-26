# Optimisation Production 100 % Native & Retrait Gravity Bridge (v1)

- **Date :** 2026-11-24
- **Statut :** `done`
- **Projets impactés :** `gravity-workflow` | `gravity-architect` | `gravity` | `gravity-metrics` *(et `gravity-studio` + archivage `gravity-bridge` en Phase 4)*
- **Tasks :**
  - Vague 1 : [`2026-11-24-w1-workflow-native-wave-and-fast-tests.md`](../../tasks/archive/2026-11-24-w1-workflow-native-wave-and-fast-tests.md), [`2026-11-24-w1-architect-native-workflow.md`](../../tasks/archive/2026-11-24-w1-architect-native-workflow.md), [`2026-11-24-w1-gravity-core-retire-bridge-scripts.md`](../../tasks/archive/2026-11-24-w1-gravity-core-retire-bridge-scripts.md), [`2026-11-24-w1-metrics-fixes-and-retire-live-bridge.md`](../../tasks/archive/2026-11-24-w1-metrics-fixes-and-retire-live-bridge.md)
  - Vague 2 : [`2026-11-24-w2-gravity-dashboard-providers.md`](../../tasks/archive/2026-11-24-w2-gravity-dashboard-providers.md), [`2026-11-24-w2-metrics-mcp-ui-and-docs.md`](../../tasks/archive/2026-11-24-w2-metrics-mcp-ui-and-docs.md)
  - Vague 3 : [`2026-11-24-w3-gravity-mcp-ui-and-docs.md`](../../tasks/archive/2026-11-24-w3-gravity-mcp-ui-and-docs.md)

---

## 1. Problème & Critères de succès

### Constats chiffrés ([Audit #04](../../audits/agents/2026-11-24-audit-04-cycle-userflow-v1-perf-production.md), `d97e0bc8-5ebf-4133-8c99-c62ec2e7a64a`)
- La phase **Production** a consommé **`173 min`** (`61.1%` du wall-clock total, `~83 min` hors deadlock) et **`$54.75`** (`78.82%` du coût total `$69.47`).
- Le transport SQLite/sidecar `gravity-bridge` est quasi nul (`0–2.0s` de mise en file), mais l'empilement **Root → Bridge (`$18.92`, `99.2m` actives) → `run_workflow` → Builder (`$18.18`) + Reviewer (`$9.64`)** génère `69.1%` de `read_file` redondants (`1 127 / 1 630`) et `3` `Planner` doublons (`$2.30`).
- La suite `unittest` de `gravity-workflow` dure **`473–689s` (`8–11.5 min`)** contre `33.8–66.2s` sur les autres dépôts, imposant `+19 min` d'attente sur la barrière de vague W1 et `~38 min` cumulées.
- `apply_on_pass=False` impose **3 exécutions complètes** des suites de tests par lot (`Builder` → `Bridge` post-apply → `Root` Validation séquentielle `15m48s`).
- Absence de watchdog dur sur `review_pipeline.py` (deadlock silencieux de `74m48s` sur `99b494d1`), `100` polls `manage_task(status)` (`48` tours purs gaspillés = `9.63M` cache), `62` micro-erreurs Windows/chemins (`33` `&&` PowerShell, `23` `file_does_not_exist`, `5` `StartLine > EndLine`), et `2` faux positifs `gravity-metrics` (`AUD-04-09` : `Interrompu` sur auto-archivage racine + remédiation `Reviewer` comptée en doublon).

### Critères de succès mesurables
1. **Durée Production :** vague parallèle de `4` dépôts **`<= 15 min`** (`-65% à -75%` vs `48m` W1).
2. **Tests `gravity-workflow` :** `python -m unittest discover -s tests -p "test_*.py"` **`< 45–60s`** (`-88%` vs `480s`).
3. **Validation finale (`audit_ecosystem.py --verify-parallel`) :** vérifs `4/4` dépôts exécutées en parallèle en **`~60–75s`** au lieu de `~16 min`.
4. **Coût Production :** **`-50% à -60%`** à périmètre équivalent (suppression de la couche coordinateur Bridge et des `Planner` redondants, routage risque `quick`/`standard`).
5. **Simplification & hygiène :** **`0` dépendance ou sidecar `gravity-bridge` actif**, `0` deadlock silencieux `> 15 min`, et **`0` faux positif** `Interrompu` / `duplicate_spawns` sur remédiation `Reviewer`.

---

## 2. Capacités existantes & 3 contrôles avant spec

1. **Contrôle ROI / KISS / YAGNI / Natif d'abord :**
   - Antigravity fournit nativement `run_workflow` (`parallel`, `pipeline`, `agent`, `phase`) et `/swarm` (`swarm`, panneau Swarm Overview), déjà intégrés et tracés à 100 % par `gravity-metrics` sans sidecar externe.
   - `gravity-workflow/plugin/workflows/patch_apply.py` gère déjà l'extraction/application de `.gravity_verified.patch` (`apply_verified_patch`, `cleanup_worktree_best_effort`).
   - Étendre `review_pipeline.py` + ajouter `wave_runner.py` et paralléliser `audit_ecosystem.py` supprime un dépôt complet (`gravity-bridge`) et toute sa chaîne de sidecars au lieu de rajouter une couche de contournement.
2. **Contrôle Compatibilité Antigravity ([`IMPACT.md`](../../tracking/antigravity/IMPACT.md)) :**
   - `run_workflow` exécute top-level `await` et `asyncio.wait_for`. Attention critique documentée dans le skill `run-workflow` : si une coroutine lève une exception non interceptée dans `parallel(items, fn)`, **tous les autres appels parallèles sont annulés** → `wave_runner.py` doit encapsuler chaque tâche dans un `try/except` *fail-isolated*.
   - `agent(workspace="branch")` clone le workspace racine (`gravity-studio`) et non les dépôts frères `../<repo>` → `wave_runner.py` crée et nettoie des `git worktree` temporaires dédiés sur chaque `../<repo>` sous `$GRAVITY_HOME/workflow/worktrees/`.
   - Cockpit unifié `gravity` MCP App (`App v2.34.0+`) : passe proprement de `5` à `4` onglets (`overview`, `workflow`, `metrics`, `architect` + modules OCP).
3. **Contrôle Standard ([`repo-standard.md`](../../templates/repo-standard.md) & [`tracking/projects/`](../../tracking/projects/)) :**
   - 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF `\n`, `"python3"` conservé dans les manifests source, aucun fichier workspace parasite, `plugin/templates/` ↔ `workspace-template/` synchronisés octet par octet (`gravity-workflow`), découverte dynamique `config/module.json` (`gravity` Core).
   - Budgets Hot préservés (`AGENTS.md <= 2 500 o`, `ECOSYSTEM.md <= 6 000 o`, `SKILL.md <= 6 000 o`) et découpage strict `<= 5` fichiers code par task (`waves.py`).

---

## 3. Options & Arbitrage (`/grill-me`, 8 décisions actées)

| Décision | Option retenue | Alternatives rejetées | Motivation |
|---|---|---|---|
| **D1 — Transport / Bridge** | **100 % natif Antigravity + retrait/archivage complet de `gravity-bridge`** (`4` dépôts actifs). | Bridge *thin dispatcher* ; retrait en 2 temps. | KISS maximal : supprime sidecars, `bridge.db` et double orchestration (`-$18.92`). |
| **D2 — Moteur Production** | **Hybride :** `run_workflow` (`wave_runner.py`, `parallel`) par défaut ; `/swarm` natif si chantier exploratoire/couplé. | 100 % `/swarm` pour tout ; 100 % `run_workflow` sans `/swarm`. | Déterminisme & coût minimal sur `tasks/*.md`, souplesse `/swarm` conservée. |
| **D3 — Isolation & écriture** | **Racine RO + `git worktree` temporaire géré en Python par `run_workflow` sur `../<repo>`** (`apply_on_pass=True`, `try/finally`). | Édition directe `dev` sans worktree ; workspace multi-dossiers. | Préserve la propreté de `dev` en cas de `FAIL`/timeout tout en parallélisant. |
| **D4 — `Planner` & `Reviewer`** | **`Planner` sauté à 100 % si `plan_file` fourni** ; `standard` (`Reviewer pro`) sur sécurité/hooks/AST/install/core, `quick` (`Reviewer flash` à froid) sur docs/templates/UI/CLI. | Tout `quick` ; tout `pro` systématique. | Garde les garde-fous sécurité AST (`4` blockers en `#04`) tout en coupant `50%` du coût/latence sur lots simples. |
| **D5 — Tests & Validation** | **Accélérer `gravity-workflow` (`<45s`)** + `Builder` teste dans worktree + Phase 4 exécute **`4` dépôts en parallèle (`~60s`)** + `audit_ecosystem.py --strict`. | Sauter `unittest` en Phase 4 ; garder vérifs séquentielles. | Filet `fail-closed` intact sans triple exécution ni goulot `16 min`. |
| **D6 — Watchdog & hygiène** | **Vague *fail-isolated* par dépôt** + watchdog `asyncio.wait_for` (`Builder 15m`, `Reviewer 6m`) + anti-polling & hygiène PS/`EndLine`. | Vague *fail-fast* ; seuils `25m/10m`. | Un dépôt bloqué ne fait pas perdre le travail sain des `3` autres dépôts. |
| **D7 — Rétrocompatibilité Metrics** | Retrait complet du live Bridge sur `4` dépôts + studio (désinstall + `--unlink` en Phase 4) ; **lecture RO des anciens rapports `#01–#04` conservée dans `gravity-metrics`**. | Purge totale cassant les anciens JSON/rapports. | Permet de mesurer objectivement le gain avant/après optimisation dans l'UI. |
| **D8 — `AUD-04-09` & Contexte** | Fix `Interrompu` auto-archivage + `duplicate_spawns` `Reviewer` post-`FAIL` inclus ; **retour JSON compact (`<= 10` lignes/dépôt)** + `/compact` racine (`> 250k`) ; **dogfooding 100 % natif dès W1**. | Chantier séparé pour `AUD-04-09` ; attendre un cycle futur pour dogfooding. | Fiabilise la mesure dès la clôture de ce chantier. |

---

## 4. Architecture retenue

### 4.1 Flux Production & Validation 100 % natif
```text
Root (gravity-studio, RO sur ../gravity*)
  └─ feu vert humain unique (ask_question)
  └─ run_workflow(wave_runner.py, Args={tasks: [...], apply_on_pass: true})
       └─ lit tasks/*.md + ../<repo>/AGENTS.md en Python (0 token LLM)
       └─ parallel(tasks, _run_isolated)  [try/except par dépôt = fail-isolated]
            ├─ create_repo_worktree(../<repo>, $GRAVITY_HOME/workflow/worktrees/<repo>-<id>)
            ├─ review_pipeline(plan_file=task_path, level=task_profile, apply_on_pass=false)
            │    ├─ skip_separate_planner = True (100% si plan_file)
            │    ├─ asyncio.wait_for(Builder(flash, worktree), 900s) -> edit + tests locaux
            │    └─ asyncio.wait_for(Reviewer(pro|flash, RO), 360s) -> verdict [+1 reméd. si FAIL]
            ├─ si PASS : apply_verified_patch(repo_root, saved_patch, cleanup_worktree=True)
            └─ try/finally : cleanup_worktree_best_effort() garanti (dev intact si FAIL/TIMEOUT)
       └─ retourne résumé JSON compact (<= 10 lignes/dépôt, changed_files 1..20)
  └─ Phase 4 Validation (Root)
       ├─ python ../gravity/scripts/audit_ecosystem.py --verify-parallel --strict  (~60-75s)
       ├─ commit + push dev sur les 4 dépôts modifiés
       ├─ désinstallation locale gravity-bridge + --unlink sidecars (clôture unique)
       ├─ ecosystem_install.py --update --modules gravity,gravity-architect,gravity-workflow,gravity-metrics --strict
       └─ sync_tracking.py + archivage gravity-metrics (sans faux positif Interrompu)
```

### 4.2 Détails par composant & garde-fous
- **`gravity-workflow` (`wave_runner.py` + `review_pipeline.py` + `patch_apply.py`) :**
  - `create_repo_worktree` crée une branche/HEAD détachée sous `$GRAVITY_HOME/workflow/worktrees/<repo>-<run_id>` (jamais dans `../<repo>` ni `.gemini/antigravity/` hors `worktrees/`).
  - Si `Builder` ou `Reviewer` dépasse `builder_timeout_s=900` / `reviewer_timeout_s=360` via `asyncio.wait_for`, `wave_runner.py` capture `asyncio.TimeoutError`, enregistre `status="TIMEOUT"`, jette le worktree dans `finally` et laisse les autres dépôts finir.
  - Directives Builder intégrées au prompt court : `WaitMsBeforeAsync=10000` + `NotificationTimeoutSeconds=120..300` sur les commandes longues, interdiction d'appeler `manage_task(status)` avant notification, PowerShell `;` (zéro `&&`), `EndLine` absolu (jamais la taille de fenêtre), chemin exact `plugin/skills/gravity-workflow/references/05-workflows-and-routing.md`.
  - **Tests rapides (`tests/test_install.py`, `tests/test_uninstall.py`) :** conserver `test_fresh_install_and_strict_validation` et `test_rollback_on_validation_failure` en vrai E2E non mocké (couverture intégrale de `validate.py`) ; passer `--skip-validate` (ou mock `run_plugin_validation`/`run_fix_python_cmd`) dans les autres tests unitaires répétitifs de flags/nettoyage. Cible : `< 45–60s` pour toute la suite `tests/`.
- **`gravity` Core (`ecosystem_install.py`, `audit_ecosystem.py`, `registry.py`, `bundle.py`, `init_env.py`, `dashboard/`, `mcp/`) :**
  - Passage propre à `4` modules actifs (`gravity`, `gravity-architect`, `gravity-workflow`, `gravity-metrics`).
  - `audit_ecosystem.py --verify-parallel` exécute en parallèle (`ThreadPoolExecutor(max_workers=4)`) les `3` commandes de validation sur chaque dépôt actif, consolide les sorties et retourne `0` uniquement si `4/4` passent.
  - Découpage en **3 vagues** (`W1` CLI/scripts sans toucher `dashboard/` ni `mcp/`, `W2` `dashboard/providers/` tout en gardant `bridge_provider.py` jusqu'en W3, `W3` `mcp/` + UI + suppression `bridge_provider.py` + docs) garantissant `unittest` vert à 100 % à chaque fin de vague.
- **`gravity-architect` (`atelier_status.py`, templates & skills) :**
  - Suppression du sondage `bridge.db` dans `atelier_status.py` ; alignement `plugin/templates/AGENTS.md` et `SKILL.md` / `workflows-and-hygiene.md` sur le flux natif `run_workflow` / `/swarm`, le routage par risque et la règle `/compact` racine (`> 250k`).
- **`gravity-metrics` (`collector.py`, `store.py`, `cli.py`, `pre_invocation_metrics.py`, `audits_reader.py`, `mcp/`, `app_js.py`) :**
  - **`AUD-04-09a` (`clean_termination`) :** détecter si le dernier step actif avant `collect_run_metrics` est la commande d'auto-archivage (`cli.py archive` / `cli.py add`) ou exposer `self_archiving=True` depuis `cli.py` pour ne pas classer la session racine en `Interrompu`.
  - **`AUD-04-09b` (`duplicate_role_spawns`) :** exclure de `dup_groups_map` les secondes passes `Reviewer` (`source == "workflow"`, `type_name == "reviewer"`) précédées d'un `Reviewer` ayant retourné `verdict: FAIL` ou des `blockers`/`majors`.
  - Retrait de toute lecture SQLite live `bridge.db` et de `PendingBridgeJobsError` en `2` vagues (`W1` garde temporairement la classe stub `PendingBridgeJobsError` dans `store.py` pour garder `mcp/server.py` vert, `W2` supprime `PendingBridgeJobsError` + adapte `mcp/server.py`, `app_js.py`, `bridge_links.py`). Préserver l'affichage RO des rapports archivés `#01–#04`.

---

## 5. Impacts & Invariants vérifiés (`tracking/projects/`)

- Contrôle effectué contre [`gravity.md`](../../tracking/projects/gravity.md), [`gravity-architect.md`](../../tracking/projects/gravity-architect.md), [`gravity-workflow.md`](../../tracking/projects/gravity-workflow.md) et [`gravity-metrics.md`](../../tracking/projects/gravity-metrics.md) :
  - Tous les `4` dépôts restent sur branche **`dev`**, **100 % stdlib Python 3.10+**, UTF-8 sans BOM / LF, `"python3"` dans les manifests source, `9` champs `plugin.json` + `module.json` v1, zéro fichier déposé dans les workspaces cibles.
  - Zéro `ImportError` ou test cassé entre vagues grâce au séquencement `W1 → W2 → W3` sur `gravity` et `gravity-metrics`.
- **Mise à jour atelier `gravity-studio` (exécutée par la racine uniquement en Phase 4 après validation des 4 dépôts) :**
  - Retirer `gravity-bridge` de `projects.json`, mettre à jour `AGENTS.md` (budget `<= 2 500 o`), `ECOSYSTEM.md` (budget `<= 6 000 o`), archiver `archives/gravity-bridge.md` vers `archives/`, et mettre à jour `archives/README.md`.
  - Désinstaller le plugin local `gravity-bridge` (`--uninstall`) et dissocier les sidecars (`--unlink`) en clôture Phase 4 (conserver `../gravity-bridge` sur disque sans suppression).

---

## 6. Découpage en tasks (`3` vagues, `7` tasks, `<= 5` fichiers code/task)

| Vague | Task | Dépôt | Profil | Code (`<= 5`) | Dépendances |
|---|---|---|---|---:|---|
| **1** | [`2026-11-24-w1-workflow-native-wave-and-fast-tests.md`](../../tasks/archive/2026-11-24-w1-workflow-native-wave-and-fast-tests.md) | `gravity-workflow` | `standard` | `4` | `aucune` |
| **1** | [`2026-11-24-w1-architect-native-workflow.md`](../../tasks/archive/2026-11-24-w1-architect-native-workflow.md) | `gravity-architect` | `quick` | `1` | `aucune` |
| **1** | [`2026-11-24-w1-gravity-core-retire-bridge-scripts.md`](../../tasks/archive/2026-11-24-w1-gravity-core-retire-bridge-scripts.md) | `gravity` | `standard` | `5` | `aucune` |
| **1** | [`2026-11-24-w1-metrics-fixes-and-retire-live-bridge.md`](../../tasks/archive/2026-11-24-w1-metrics-fixes-and-retire-live-bridge.md) | `gravity-metrics` | `standard` | `5` | `aucune` |
| **2** | [`2026-11-24-w2-gravity-dashboard-providers.md`](../../tasks/archive/2026-11-24-w2-gravity-dashboard-providers.md) | `gravity` | `quick` | `5` | `w1-gravity-core-retire-bridge-scripts` |
| **2** | [`2026-11-24-w2-metrics-mcp-ui-and-docs.md`](../../tasks/archive/2026-11-24-w2-metrics-mcp-ui-and-docs.md) | `gravity-metrics` | `quick` | `5` | `w1-metrics-fixes-and-retire-live-bridge` |
| **3** | [`2026-11-24-w3-gravity-mcp-ui-and-docs.md`](../../tasks/archive/2026-11-24-w3-gravity-mcp-ui-and-docs.md) | `gravity` | `quick` | `4` | `w2-gravity-dashboard-providers` |
