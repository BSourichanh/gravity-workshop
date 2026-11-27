# 04 — Arbitrage sur l'architecture cible des dépôts (`DEC-ARCH-01`)

> **Document :** `docs/conception/04-arbitrage-architecture-depots.md` · **Statut :** Décision actée (Milestone M1)  
> **Portée :** `gravity`, `gravity-workflow`, `gravity-metrics`, `gravity-architect`, `gravity-workshop`  
> **Exigences couvertes :** `R1`, `R2`, `R3`, `R4`, `AC-1`, `AC-2`, `AC-3`, `AC-4`, `AC-5`, `AC-6`

---

## 1. Contexte et contraintes factuelles de l'arbitrage

L'écosystème Gravity se compose aujourd'hui de **5 dépôts Git distincts** sous `<WORKSPACE_ROOT>/` :

| Dépôt | Rôle | Base `main` | Avance `dev` (`archive/pre-refonte-dev`) | WIP préservé (`archive/pre-refonte-wip`) | Visibilité / Statut |
|---|---|---|---|---|---|
| `gravity` | Core (`$GRAVITY_HOME`, registre, MCP `gravity_dashboard`, `ecosystem_install.py`, `audit_ecosystem.py`) | `v0.3.0` (`b7995a4`) | `+22` commits (`854114e`) | Propre (`0`) | Public (`BSourichanh/gravity`) |
| `gravity-workflow` | Harnais sécurité `PreToolUse`, `PostToolUse`, `/caveman`, `Stop`/`evo`, `swarm_wave.py`, `wave_runner.py`, `evals/` | `v0.4.0` (`658d8b9`) | `+13` commits (`cab1056`) | Propre (`0`) | Public (`BSourichanh/gravity-workflow`) |
| `gravity-metrics` | Télémétrie sessions, arbre subagents, coûts USD, signaux, `audits_reader.py`, `cli.py` | `v0.5.1` (`773f4c6`) | `+16` commits (`94bf14c`) | Propre (`0`) | Public (`BSourichanh/gravity-metrics`) |
| `gravity-architect` | Atelier Hot/Warm/Cold, `init_workspace.py`, `sync_tracking.py`, `waves.py`, `atelier_status.py` | `v0.5.1` (`d1dc3c9`) | `+14` commits (`673a582`) | `12` fichiers (`ed9e78e`) | Public (`BSourichanh/gravity-architect`) |
| `gravity-workshop` | Plan de contrôle conception/gouvernance (`projects.json`, `specs/`, `tasks/`, `tracking/`, `audits/`) | `c8ece1b` (`archive/pre-refonte-main`) | N/A (`origin/main` `6dfabb1`) | `40` chemins (`83a8a7e`) | **Privé** (`ec8792e`, `public_mode: false`) |

Six contraintes techniques vérifiées sur le code existant conditionnent l'arbitrage :

1. **R4 — Zéro dépendance externe (Python 3.10+ stdlib uniquement) :** aucun `pip install -e`, aucun `pyproject.toml`, aucun package PyPI. Toute brique partagée (`gravity_shared`) doit être importable directement en stdlib pure sous Linux et Windows.
2. **Modèle de copie autonome Antigravity (`agy plugin validate ./plugin --strict`) :** `install.py` installe chaque plugin par copie isolée (`shutil.copytree`) vers `~/.gemini/config/plugins/<name>/` (portée `global`) ou `<workspace>/.agents/plugins/<name>/` (portée `workspace`). À l'exécution (hooks et serveur MCP), un plugin installé n'a aucune garantie que les autres dépôts sources ou que `gravity` soient présents dans le même répertoire.
3. **Dette de duplication et couplage inversé mesurée :**
   - `4 × install.py` (`4 196` LOC) et `4 × validate.py` (`4 487` LOC) soit `~8 683` LOC dupliquées, avec régression de parité Windows déjà avérée (`gravity-metrics/install.py` et `gravity-architect/install.py` omettent `_is_symlink_or_junction` et `_is_lock_oserror` présents dans `gravity` et `gravity-workflow`).
   - `hook_runtime` dupliqué (`550` LOC sur 4 dépôts), verrous fichiers (`exclusive_file_lock` / `history_lock` / `state_file_lock`) dupliqués 3 fois avec bug de déverrouillage silencieux sous Windows dans `gravity-metrics`, `82` appels `sys.path.insert` répartis dans `72` fichiers.
   - `gravity/plugin/dashboard/providers/` embarque `~3 900` LOC de logique métier des 3 compagnons et duplique le parsing `transcript.jsonl` de `gravity-metrics/plugin/metrics/collector.py`.
4. **Outillage existant couplé à la topologie des dépôts :** `gravity/scripts/ecosystem_install.py`, `gravity/scripts/audit_ecosystem.py`, `gravity/plugin/core/updater.py` (`$GRAVITY_HOME/core/sources.json`), `gravity-architect/projects.json` et les 4 `plugin.json` (`repository`, `version` SemVer indépendante).
5. **Frontière public / privé (`gravity-workshop`) :** le commit `ec8792e` qualifie explicitement `gravity-workshop` de dépôt **privé** (`public_mode: false` dans `projects.json`). Il héberge les audits d'agents (`audits/agents/`), notes d'architecture internes et données de session qui ne doivent jamais fuiter dans les dépôts publics des plugins.
6. **R2 & R3 — Continuité Git et anti-dérive IA :** la refonte doit repartir d'une base propre (`main` ou branche dédiée) en conservant intactes les références `archive/pre-refonte-dev` (`+65` commits) et `archive/pre-refonte-wip`, tout en maintenant l'isolation de travail par dépôt (`<= 1` tâche/dépôt/vague, worktree dédié par dépôt dans `swarm_wave.py`, posture lecture seule stricte de l'atelier).

---

## 2. Options évaluées

### Option A — Monorepo complet (5 projets fusionnés dans 1 dépôt + staging plugin)

- **Topologie :** fusion des 5 dépôts (`gravity`, `gravity-workflow`, `gravity-metrics`, `gravity-architect`, `gravity-workshop`) dans un dépôt unique `gravity-ecosystem/` :
  - `packages/gravity_shared/`
  - `plugins/{gravity,gravity-workflow,gravity-metrics,gravity-architect}/`
  - `workshop/`
  - `scripts/{ecosystem_install.py,audit_ecosystem.py}`
- **Mécanisme de partage :** `install.py` copie `packages/gravity_shared/` dans le répertoire cible du plugin lors de l'installation (`~/.gemini/config/plugins/<name>/_shared/`).
- **Forces :**
  - Source unique de vérité native dans un arbre Git unique ; un seul commit atomique peut modifier `gravity_shared`, plusieurs plugins et une spec/task.
- **Faiblesses et ruptures :**
  - **Rupture de confidentialité (`R1` / `projects.json`) :** mélange le dépôt privé `gravity-workshop` avec les 4 plugins publics, interdisant la publication séparée des plugins ou imposant un filtrage d'export fragile.
  - **Rupture `agy plugin validate ./plugin --strict` :** tant que `_shared/` n'est pas stagé physiquement dans chaque `plugins/<name>/plugin/`, `agy plugin validate ./plugin --strict` exécuté dans le dépôt échoue sur import manquant, obligeant soit un build préalable, soit le maintien d'une copie vendue dans `plugin/` (ce qui ramène au besoin de synchronisation).
  - **Rupture Git et SemVer (`R3`) :** exige une migration/fusion d'historiques Git (`git filter-repo` / subtree) sur 5 dépôts, casse les remotes `BSourichanh/gravity*`, casse le rattachement natif des branches `archive/pre-refonte-*`, détruit l'indépendance des tags SemVer (`v0.3.0`, `v0.4.0`, `v0.5.1`) et impose une réécriture complète de `updater.py`, `sources.json`, `ecosystem_install.py` et `projects.json`.
  - **Risque de dérive IA (`R2`) :** expose simultanément les règles RO de `workshop/` et le code des 4 plugins dans le même workspace racine, augmentant le bruit de recherche et la surface de modification accidentelle.

### Option B — Maintien des 5 dépôts avec distribution runtime ou vendoring ad hoc

Deux sous-variantes existent dans une approche purement « 5 dépôts sans contrat de synchronisation fort » :

- **Variante B1 — Import croisé runtime depuis `gravity` installé (`~/.gemini/config/plugins/gravity`) :**
  - Les plugins compagnons ajoutent `~/.gemini/config/plugins/gravity/...` à `sys.path` au démarrage.
  - **Verdict : INVALIDE.** Échoue dès qu'un plugin compagnon est installé en portée `workspace` (`.agents/plugins/<name>/`) sans `gravity` global, échoue lors d'un `agy plugin validate ./plugin --strict` dans un environnement nu ou en bac à sable temporaire (confinement Snap `/snap/bin/agy`), et crée un couplage de version runtime incontrôlable entre plugins.
- **Variante B2 — Vendoring manuel / script léger sans vérification SHA-256 :**
  - Chaque dépôt garde sa copie de utilitaires partagés synchronisée ponctuellement par un script d'aide.
  - **Verdict : FRAGILE.** Sans contrainte fail-closed automatique dans `audit_ecosystem.py` et `validate.py`, la dérive observée aujourd'hui (`install.py` Windows sans `_is_symlink_or_junction` dans 2 dépôts sur 4) réapparaît mécaniquement.

### Option C — Architecture Hybride (évaluation explicite des variantes C1 et C2)

#### Variante C1 — Monorepo code unifié (4 plugins + `packages/gravity_shared/`) + `gravity-workshop` privé séparé

- **Topologie :**
  - Dépôt 1 (public) : `gravity-plugins/` contenant `packages/gravity_shared/`, `plugins/{gravity,gravity-workflow,gravity-metrics,gravity-architect}/`, `scripts/`.
  - Dépôt 2 (privé) : `gravity-workshop/` inchangé en plan de contrôle RO.
- **Forces :**
  - Préserve la frontière public/privé de `gravity-workshop`.
  - Offre des commits atomiques entre `gravity_shared/` et les 4 plugins.
- **Faiblesses :**
  - Exige tout de même d'archiver/remplacer les 4 dépôts GitHub publics existants (`BSourichanh/gravity`, `gravity-workflow`, `gravity-metrics`, `gravity-architect`), rompt la continuité Git R3 par dépôt (les branches `archive/pre-refonte-dev` et `main` tags `v0.3.0`/`v0.4.0`/`v0.5.1` sont dispersées dans 4 anciens dépôts), couple les releases SemVer des 4 plugins, oblige à refactorer `core/updater.py` (`sources.json`) pour gérer des sous-dossiers d'un même clone, et nécessite quand même une étape de staging de `packages/gravity_shared/` pour que `agy plugin validate ./plugin --strict` passe sur chaque `plugin/` autonome.
  - Augmente le rayon d'action d'un worker `/swarm` (un worktree du monorepo expose le code des 4 plugins à la fois).

#### Variante C2 — 5 dépôts conservés + Socle partagé Source Unique de Vérité (`gravity/shared/gravity_shared/`) synchronisé et vérifié par SHA-256

- **Topologie :**
  - Les **5 dépôts existants** (`gravity`, `gravity-workflow`, `gravity-metrics`, `gravity-architect`, `gravity-workshop`) sont conservés tels quels sous `<WORKSPACE_ROOT>/`, sur base propre issue de `main` + `archive/pre-refonte-*` intégrés dans chaque dépôt.
  - **`gravity`** héberge la **Source Unique de Vérité (SSOT)** éditable du socle partagé dans `gravity/shared/gravity_shared/` (hors `gravity/plugin/` afin de garantir une symétrie totale).
  - Chaque plugin (`gravity`, `gravity-workflow`, `gravity-metrics`, `gravity-architect`) contient une projection vendue en lecture seule `plugin/_shared/` accompagnée d'un manifeste d'intégrité `plugin/.shared_manifest.json` (`SHA-256` de chaque fichier + métadonnées SSOT).
  - Un outil dédié 100 % stdlib dans `gravity/scripts/sync_shared.py` (`--apply` / `--check`) propage `gravity/shared/gravity_shared/` vers les 4 `plugin/_shared/` et vérifie la parité octet par octet.
  - `audit_ecosystem.py` (`--verify-parallel --strict` et `--check-installed`) et `ecosystem_install.py` imposent **fail-closed** l'égalité SHA-256 entre `gravity/shared/gravity_shared/` et les 4 `plugin/_shared/`.
- **Forces :**
  - **Zéro dérive silencieuse :** toute édition manuelle directe dans `<repo>/plugin/_shared/` ou oubli de synchronisation après édition de `gravity/shared/gravity_shared/` bloque `sync_shared.py --check`, `ecosystem_install.py` et `audit_ecosystem.py`.
  - **Autonomie native 100 % Antigravity :** chaque `<repo>/plugin/` contient déjà `_shared/`, donc `agy plugin validate ./plugin --strict`, l'installation portée `workspace`, le mode `--offline` et les exécutions sans `gravity` fonctionnent nativement sans étape de build cachée.
  - **Continuité Git R3 & SemVer R1 intactes :** zéro réécriture d'historique, 5 remotes GitHub préservés, `archive/pre-refonte-dev` / `archive/pre-refonte-wip` natifs dans chaque dépôt, releases et `CHANGELOG.md` indépendants.
  - **Isolation maximale R2 :** `gravity-workshop` reste privé et RO ; un worktree `/swarm` sur `gravity-metrics` ne peut jamais toucher `gravity-workflow` ou `gravity-workshop` ; un `AGENTS.md` ciblé par dépôt évite le gonflement de contexte.
  - **Stabilité outillage :** `updater.py` (`sources.json`), `ecosystem_install.py`, `projects.json` conservent leur modèle 1-dépôt = 1-module sans rupture.

---

## 3. Matrice de scoring pondérée

Échelle de `1` (rupture / inacceptable) à `5` (optimal sans compromis bloquant).

| Critère d'arbitrage | Poids | Option A (Monorepo 5 projets) | Option B (5 dépôts + import/sync ad hoc) | Option C1 (Monorepo 4 plugins + Workshop privé) | Option C2 (5 dépôts + SSOT `gravity_shared` sync SHA-256) |
|---|---|---|---|---|---|
| **1. R4 — Élimination duplication (~8 683 LOC) & SSOT stdlib Python 3.10+** | **20 %** | `5.0` (SSOT direct) | `2.0` (import runtime KO en standalone ; sync manuel dérive) | `5.0` (SSOT direct dans `packages/`) | **`4.5`** (SSOT unique + projection SHA-256 fail-closed) |
| **2. Autonomie plugin (`agy plugin validate --strict`, copie `~/.gemini/config/plugins/`)** | **15 %** | `3.0` (nécessite staging préalable) | `2.5` (B1 casse ; B2 OK) | `3.5` (nécessite staging ou copie dans `plugin/`) | **`5.0`** (natif dans chaque `plugin/`) |
| **3. R3 — Continuité Git (`archive/pre-refonte-*`), base propre & SemVer indépendant** | **15 %** | `1.0` (fusion historique, casse remotes/tags) | `5.0` (5 dépôts préservés) | `2.0` (archive 4 dépôts publics, couple SemVer) | **`5.0`** (zéro migration historique, tags/remotes intacts) |
| **4. Frontière public / privé (`gravity-workshop` privé `ec8792e` vs 4 plugins publics)** | **15 %** | `1.0` (mélange public/privé) | `5.0` (séparation native) | `5.0` (séparation native) | **`5.0`** (séparation native) |
| **5. Stabilité outillage (`updater.py`/`sources.json`, `ecosystem_install.py`, `audit_ecosystem.py`, `projects.json`)** | **15 %** | `1.5` (refonte lourde de toute la chaîne) | `4.5` (quasi inchangé) | `2.0` (refonte `updater.py`, `sources.json`, `projects.json`) | **`5.0`** (ajout incrémental de `check_shared_sync` uniquement) |
| **6. R2 — Traçabilité `Spec -> Task -> Code`, isolation `/swarm` & parité Linux/Windows** | **20 %** | `3.0` (contexte mixte RO/code, gros rayon d'action) | `3.5` (dépôts isolés, mais dérive Windows possible) | `4.0` (workshop isolé, mais 4 plugins exposés par worktree) | **`5.0`** (1 tâche = 1 dépôt = 1 worktree, parité garantie par SHA-256) |
| **Score pondéré total (/ 5.00)** | **100 %** | **`2.58` (51.5 %)** | **`3.65` (73.0 %)** *(B2)* | **`3.68` (73.5 %)** | **`4.90` (98.0 %)** |

---

## 4. Décision contraignante (`DEC-ARCH-01`)

> **DÉCISION `DEC-ARCH-01` — Adoption de l'Option C2 : Architecture Hybride à 5 Dépôts Conservés + Socle Partagé SSOT `gravity_shared` Synchronisé et Vérifié par SHA-256.**

### 4.1 Règles normatives de `DEC-ARCH-01`

1. **Topologie conservée :** les 5 dépôts (`gravity`, `gravity-workflow`, `gravity-metrics`, `gravity-architect`, `gravity-workshop`) restent des dépôts Git distincts sous `<WORKSPACE_ROOT>/`. `gravity-workshop` reste strictement privé (`public_mode: false`) et en lecture seule sur les 4 dépôts produits.
2. **Source Unique de Vérité (`gravity_shared`) :** tout code partagé transverse (`atomic_io`, `file_lock`, `path_safety`, `hook_runtime`, `installer_core`, `validator_core`, `transcript_reader`, `signal_bus`) réside exclusivement dans `gravity/shared/gravity_shared/` (100 % stdlib Python 3.10+, zéro dépendance externe).
3. **Projection vendue en lecture seule (`plugin/_shared/`) :** chaque plugin (`gravity`, `gravity-workflow`, `gravity-metrics`, `gravity-architect`) embarque une copie synchronisée dans `plugin/_shared/` accompagnée de `plugin/.shared_manifest.json`. Toute modification manuelle directe d'un fichier sous `*/plugin/_shared/` est **strictement interdite** et rejetée automatiquement.
4. **Suppression du socle dupliqué hors `plugin/` :** les 4 `install.py` à la racine deviennent des lanceurs déclaratifs minces (`~60–100` L) qui ajoutent `<repo>/plugin` à `sys.path` une unique fois et délèguent à `_shared.installer_core.run_cli(...)`. `gravity-workflow/uninstall.py` délègue de même (`~40` L). Les 4 `plugin/scripts/validate.py` délèguent les contrôles génériques à `_shared.validator_core` (`< 350` L chacun).
5. **Contrôle fail-closed :** `gravity/scripts/sync_shared.py --check` et `gravity/scripts/audit_ecosystem.py` (`--verify-parallel --strict` et `--check-installed`) calculent et comparent les empreintes SHA-256 de `gravity/shared/gravity_shared/*.py` contre les 4 `*/plugin/_shared/` et contre les copies installées dans `~/.gemini/config/plugins/`. Le moindre écart retourne `FAIL` (code de sortie `1`).

### 4.2 Arborescence cible complète du workspace

```text
<WORKSPACE_ROOT>/
├── gravity/                              # Public — Core, UI unifiée, outillage écosystème & SSOT partagé
│   ├── shared/
│   │   └── gravity_shared/               # SSOT UNIQUE éditable (100 % stdlib Python 3.10+)
│   │       ├── __init__.py
│   │       ├── atomic_io.py              # write_bytes/text/json atomiques (UTF-8 no-BOM, LF, fsync, os.replace)
│   │       ├── file_lock.py              # exclusive_file_lock unifié (fcntl.flock / msvcrt.locking, fail-closed)
│   │       ├── path_safety.py            # is_symlink_or_junction (3.10+), ensure_safe_dir, is_within_root
│   │       ├── hook_runtime.py           # UTF-8 stdio reconfigure, stdin timeout, JSON stdout, bare cmd parser
│   │       ├── installer_core.py         # Moteur 11 flags, rollback, _is_lock_oserror, sources.json
│   │       ├── validator_core.py         # plugin.json (9 champs), module.json v1, SKILL.md <= 160c, --fix-python-cmd, BOM/LF/liens/stdlib AST
│   │       ├── transcript_reader.py      # Parseur incrémental transcript.jsonl + normalisation worktrees
│   │       └── signal_bus.py             # Enveloppe signal_v1 ($GRAVITY_HOME/signals/)
│   ├── plugin/
│   │   ├── _shared/                      # Projection vendue RO (synchronisée depuis shared/gravity_shared/)
│   │   │   └── *.py
│   │   ├── .shared_manifest.json         # SHA-256 + version SSOT
│   │   ├── config/module.json            # module.json v1 (+ SPI-1 / SPI-2 / SPI-3)
│   │   ├── core/                         # registry.py, updater.py, bundle.py, doctor.py, overview.py
│   │   ├── dashboard/                    # api.py, live_progress.py, providers/{spi,core,live,generic}_provider.py
│   │   ├── hooks/pre_invocation_gravity.py
│   │   ├── mcp/                          # server.py, tools_schema.py, widget_html.py, ui/*.py
│   │   └── scripts/                      # init_env.py (<500L), validate.py (<350L)
│   ├── scripts/
│   │   ├── sync_shared.py                # --apply / --check / --json (synchronisation & hash SHA-256)
│   │   ├── ecosystem_install.py          # Orchestrateur topologique (+ check_shared_sync préalable)
│   │   ├── audit_ecosystem.py            # Auditeur transverse (<800L)
│   │   └── audit_checks.py               # Contrôles unitaires + check_shared_sync + check_spi + check_r2
│   ├── tests/                            # test_shared_*.py + tests Core/MCP/SPI
│   ├── install.py                        # Lanceur déclaratif mince (~70L -> _shared.installer_core)
│   ├── AGENTS.md                         # <= 1 600 B (standard plugin)
│   └── CHANGELOG.md
│
├── gravity-workflow/                     # Public — Harnais hooks, /caveman, /swarm, wave_runner, evals
│   ├── plugin/
│   │   ├── _shared/                      # Projection vendue RO vérifiée SHA-256
│   │   ├── config/module.json            # Déclare SPI-1 dashboard provider + signals
│   │   ├── hooks/                        # pre_tool_guard.py, post_tool_format.py, session_start_caveman.py (hooks.json enabled: false), stop_session_logger.py
│   │   │   └── policy/                   # evaluator.py, python_ast*.py (8 modules <650L), inline_scripts.py + js_eval.py + stdin_inspect.py
│   │   ├── observability/                # profile_engine.py (<650L), evo_engine.py (<450L), state_writer.py, metrics_signals.py (SPI-3)
│   │   ├── workflows/                    # swarm_wave.py, wave_runner.py, review_pipeline.py, patch_apply.py (<550L), worktree_ops.py (<350L)
│   │   ├── scripts/                      # validate.py (<300L), init_workspace.py, dashboard_provider.py (SPI-1)
│   │   └── evals/                        # run_suite.py (frontière runtime Antigravity), eval_checks.py, cases.json
│   ├── tests/
│   ├── install.py & uninstall.py         # Lanceurs minces -> _shared.installer_core
│   └── AGENTS.md / CHANGELOG.md
│
├── gravity-metrics/                      # Public — Collecteur télémétrie, pricing, signaux, audits/agents RO
│   ├── plugin/
│   │   ├── _shared/                      # Projection vendue RO vérifiée SHA-256
│   │   ├── config/module.json            # Déclare SPI-1 provider + produces session-metrics (SPI-3)
│   │   ├── hooks/                        # session_start_metrics.py (hooks.json enabled: false), pre_invocation_metrics.py (lit SPI-2 capture_policy)
│   │   ├── metrics/                      # collector.py (facade <650L), prompt_classifier.py, transcript_index.py, agent_tree.py, milestone_analyzer.py, history.py (atomique + verrou fail-closed), lifecycle.py, audits_reader.py, workspace_resolver.py, pricing.py
│   │   └── scripts/                      # cli.py (10 sous-commandes), validate.py (<300L), dashboard_provider.py (SPI-1)
│   ├── tests/
│   ├── install.py                        # Lanceur mince -> _shared.installer_core
│   └── AGENTS.md / CHANGELOG.md
│
├── gravity-architect/                    # Public — Conception atelier, waves DAG, tracking RO
│   ├── plugin/
│   │   ├── _shared/                      # Projection vendue RO vérifiée SHA-256
│   │   ├── config/module.json            # Déclare SPI-1 provider + SPI-2 capture_policy
│   │   ├── hooks/pre_invocation_architect.py
│   │   ├── core/                         # io_utils.py (parse Spec ID/Spec source), waves.py (DAG + wave_name + Spec source fail-closed), git_collector.py, delta.py, watches.py, renderers.py
│   │   └── scripts/                      # atelier_status.py, init_workspace.py, sync_tracking.py, validate.py (<300L), dashboard_provider.py (SPI-1)
│   ├── tests/
│   ├── install.py                        # Lanceur mince -> _shared.installer_core
│   └── AGENTS.md / CHANGELOG.md
│
└── gravity-workshop/                     # Privé — Plan de contrôle gouvernance PM & conception (RO sur ../gravity*)
    ├── AGENTS.md                         # <= 2 500 B (posture RO stricte sur ../gravity*)
    ├── ECOSYSTEM.md                      # <= 6 000 B
    ├── ROADMAP.md
    ├── projects.json                     # v5/v6 (incluant sync_shared.py --check et verify_commands)
    ├── docs/
    │   ├── INDEX.md                      # Index Warm (<= 4 000 B/fiche)
    │   ├── conception/                   # Dossier de conception M1 (00..05)
    │   ├── architecture/ contracts/ workflows/ reference/
    ├── specs/ (+ specs/archive/)         # SPEC-<DOMAINE>-<NN>
    ├── tasks/ (+ tasks/archive/)         # TASK-<DOMAINE>-<NN>
    ├── tracking/                         # projects/*.md (<= 3 500 B), antigravity/IMPACT.md (<= 6 000 B), snapshots/
    └── audits/                           # code/ (Architect RO) isolé de agents/ (Metrics RO)
```

### 4.3 Mécanisme de synchronisation et de packaging (`100 %` Python 3.10+ stdlib)

1. **`gravity/scripts/sync_shared.py`** (exécutable en Python 3.10+ nu sans aucune dépendance) :
   - **Mode `--apply` :** lit tous les modules `.py` de `gravity/shared/gravity_shared/`, normalise en UTF-8 sans BOM + fins de ligne LF (`\n`), calcule `hashlib.sha256(content_bytes).hexdigest()` par fichier, écrit atomiquement (`temp + fsync + os.replace`, rejet des symlinks/jonctions NTFS) dans chacun des 4 répertoires `<repo>/plugin/_shared/`, supprime les fichiers obsolètes éventuels dans `_shared/`, et génère `<repo>/plugin/.shared_manifest.json` :
     ```json
     {
       "schema_version": 1,
       "source_repo": "gravity",
       "source_path": "shared/gravity_shared",
       "generated_at": "2026-11-26T00:00:00Z",
       "files": {
         "__init__.py": "<sha256>",
         "atomic_io.py": "<sha256>"
       }
     }
     ```
   - **Mode `--check` (lecture seule) :** compare chaque fichier de `gravity/shared/gravity_shared/` contre les 4 `<repo>/plugin/_shared/` et contre `.shared_manifest.json`. Vérifie aussi l'absence de fichiers non déclarés ou de symlinks/jonctions. Retourne `0` uniquement si les 4 dépôts sont à parité stricte ; sinon retourne `1` avec diagnostic par fichier (`MISSING`, `HASH_MISMATCH`, `EXTRA_FILE`, `MANIFEST_STALE`).
   - **Mode `--json` :** émet le rapport structuré pour intégration CI/`audit_ecosystem.py`.

### 4.4 Impact exact sur les scripts, registres et configuration existants

| Composant existant | Impact sous `DEC-ARCH-01` | Détail de l'adaptation requise (M2–M4) |
|---|---|---|
| **`gravity/scripts/audit_ecosystem.py` & `audit_checks.py`** | **Ajout incrémental (zéro rupture CLI)** | Conserve `--verify-parallel`, `--check-installed`, `--strict`, `--json`, `--repos-root`, `--repos`, `--plugins-dir`. Ajoute : (1) `check_shared_sync` (parité SHA-256 `shared/gravity_shared` == `*/plugin/_shared` + copie installée) ; (2) validation `SPI-1..SPI-3` dans `module.json` ; (3) contrôle propreté R2 (absence de tâches `ready` orphelines / `gravity-studio` actif). Aucune exception pour `python_ast.py`/`collector.py` : tous les fichiers `plugin/` (hors `plugin/mcp/ui/*.py` documenté) doivent passer `< 800` L (`0 ERROR`, objectif `0 WARN`). |
| **`gravity/scripts/ecosystem_install.py`** | **Durcissement préalable** | Conserve l'ordre topologique (`gravity -> gravity-workflow -> gravity-metrics -> gravity-architect`, inversé sur `--uninstall`) et toutes les options CLI. Avant d'installer, appelle `sync_shared.check_shared_sync()` (sauf si `--modules` cible un seul module sans `gravity` présent, auquel cas il vérifie la cohérence interne de `plugin/.shared_manifest.json`). |
| **`gravity/plugin/core/updater.py` & `sources.json`** | **Zéro rupture** | Le modèle `sources.json` (`repo_dir`, `repository`, `git_branch`, `git_sha`, `installed_version`) reste 100 % compatible. Lors d'un `/gravity update`, `core` puis les compagnons disposent déjà de leur `_shared/` vérifié ; si seul `gravity` est mis à jour en local avec des compagnons locaux, `updater.py` signale un avertissement si `_shared` d'un compagnon diverge de `gravity/shared/gravity_shared`. |
| **`gravity-workshop/projects.json`** | **Mise à jour mineure (v5 -> v6)** | Conserve les 4 entrées `../gravity*` et leurs `verify_commands`. Ajoute sur `gravity` l'exécution de `python scripts/sync_shared.py --check` et la référence à `shared/gravity_shared/` dans la couverture `audit_ecosystem.py`. |
| **Suites unitaires (`tests/`)** | **Extension ciblée** | `gravity/tests/` accueille les tests unitaires complets de `gravity_shared/*` (`test_shared_atomic_io.py`, `test_shared_locks.py`, `test_shared_path_safety.py`, `test_shared_installer_validator.py`, `test_shared_transcript_signals.py`). Chaque compagnon conserve sa suite `tests/test_*.py` autonome en Python 3.10+ nu. |

### 4.5 Plan de transition Git et organisationnelle vers M2 (`R3`)

La préservation M1 Part A a déjà figé l'état antérieur sur tous les dépôts (`archive/pre-refonte-dev`, `archive/pre-refonte-wip`, `archive/pre-refonte-main`) et basculé les 4 dépôts de code sur `main` propre et `gravity-workshop` sur `refonte/conception`. La transition M2 s'exécute selon la séquence suivante :

1. **Clôture M1 sur `gravity-workshop` :** validation indépendante (reviewer, challenger, auditeur) du dossier `docs/conception/00..05` sur `refonte/conception`, puis fusion sur `main` après accord explicite.
2. **Ouverture des branches propres de refonte (M2) :**
   - Créer une branche dédiée `refonte/socle` à partir de `main` propre sur chacun des 4 dépôts de code (`gravity`, `gravity-workflow`, `gravity-metrics`, `gravity-architect`).
   - Ne jamais toucher ni réécrire `archive/pre-refonte-dev` (`854114e`, `cab1056`, `94bf14c`, `673a582`), `archive/pre-refonte-wip` (`ed9e78e` sur `gravity-architect`, `83a8a7e` sur `gravity-workshop`) ni `archive/pre-refonte-main` (`c8ece1b`).
3. **Réintégration contrôlée des acquis de `archive/pre-refonte-dev` :**
   - Les 30 groupes de fonctionnalités et correctifs validés introduits entre `main` et `archive/pre-refonte-dev` (ex. `core/waves.py`, `swarm_wave.py`, `core/updater.py`, `core/bundle.py`, hooks `PreInvocation` 0-token, `gravity_dashboard` 10 outils, `cli.py record`) sont portés explicitement par vagues tracées (`M3 -> M4 -> M5`) sur la nouvelle architecture modulaire (`gravity_shared` + `SPI-1..SPI-4` + décomposition `< 800` L), et **non** par merge aveugle de `dev`.
   - Les 12 fichiers WIP de `gravity-architect` (`archive/pre-refonte-wip` @ `ed9e78e` : liens directs `CHANGELOG.md`, retrait `archives-readme.md`) et les 9 fiches Warm `docs/` + specs/tasks valides de `gravity-workshop` (`archive/pre-refonte-wip` @ `83a8a7e`) sont inspectés et réintégrés sélectivement sous leurs `SPEC-*` et `TASK-*` respectifs.
4. **Bascules fin de refonte (M6) :** après passage à `100 %` des tests unitaires, des tiers E2E 1–5 et de `audit_ecosystem.py --verify-parallel --strict` + `--check-installed`, fusion de `refonte/socle` dans `dev` puis (sur accord humain explicite uniquement) `main` + tags SemVer cibles.
