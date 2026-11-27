# 00 — Index maître du dossier de conception Gravity (M1)

> **Document :** `docs/conception/00-INDEX.md` · **Statut :** Référentiel maître (`M1–M6 DONE`, `VICTORY CONFIRMED` — fusionné `--ff-only` dans `main`)  
> **Portée :** 5 projets Gravity (`gravity`, `gravity-workflow`, `gravity-metrics`, `gravity-architect`, `gravity-workshop`)  
> **Origine :** `refonte/conception` (`gravity-workshop`, `e36789a`) -> `refonte/socle` -> `main` (`c4e3db5`)

---

## 1. Navigation du dossier complet (`00..05`)

Ordre de lecture recommandé pour tout relecteur, auditeur ou orchestrateur de refonte :

| Ordre | Fichier | Rôle normatif | Couverture principale |
|---|---|---|---|
| **1** | [`00-INDEX.md`](00-INDEX.md) *(ce document)* | Index maître, synthèse exécutive `DEC-ARCH-01`, matrice de traçabilité totale et inventaire Git `R3-prep`. | `R1–R4`, `AC-1..AC-6`, `M1–M6` |
| **2** | [`04-arbitrage-architecture-depots.md`](04-arbitrage-architecture-depots.md) | Arbitrage comparatif pondéré des topologies (Option A, B, C1, **C2 retenue**), arborescence cible et mécanisme `sync_shared.py`. | `R1`, `R3`, `R4`, `DEC-ARCH-01` |
| **3** | [`01-cahier-des-charges.md`](01-cahier-des-charges.md) | Périmètre & exclusions des 5 projets, **30 groupes fonctionnels**, **6 cas limites (`EC-1..6`)**, **12 contrats (`C1–12`)**, **4 SPI (`SPI-1..4`)**, monolithes & bugs à corriger. | `R1`, `R2`, `R4`, `#1–#30`, `EC-1..6`, `C1–12`, `SPI-1..4` |
| **4** | [`02-userflows.md`](02-userflows.md) | Userflows bout-en-bout détaillés sur **6 familles** (distinction 0-token vs LLM, branches d'erreur, hors-ligne, Windows, Snap Linux). | `F1–F6`, `EC-1..6` |
| **5** | [`03-architecture-et-diagrammes.md`](03-architecture-et-diagrammes.md) | Diagrammes Mermaid annotés : topologie `DEC-ARCH-01`, bus `SPI-1..4`, pipeline hooks, vagues/worktrees/Snap/audit, chaîne PM. | `DEC-ARCH-01`, `SPI-1..4`, `C1–12`, `F1–F6` |
| **6** | [`05-gouvernance-pm-et-plan-execution.md`](05-gouvernance-pm-et-plan-execution.md) | Gouvernance PM Hot/Warm/Cold (`R2`), **6 portes anti-dérive IA**, workflow Git propre (`R3`), plan d'exécution traçable `M2–M6` (`SPEC-*` -> `TASK-*`). | `R2`, `R3`, `R4`, `SPEC-*`, `TASK-*`, `M2–M6` |

---

## 2. Synthèse exécutive (`DEC-ARCH-01` & couverture `R1–R4`)

- **Décision d'architecture retenue (`DEC-ARCH-01` — Option C2, score `4.90/5.00`) :** les **5 dépôts Git distincts** sont conservés (`gravity`, `gravity-workflow`, `gravity-metrics`, `gravity-architect`, `gravity-workshop` privé RO). La Source Unique de Vérité du socle transverse Python 3.10+ stdlib est hébergée dans `gravity/shared/gravity_shared/` et projetée en lecture seule dans `*/plugin/_shared/` avec vérification SHA-256 fail-closed (`gravity/scripts/sync_shared.py --check`, `audit_ecosystem.py`, `ecosystem_install.py`).
- **Résorption de la dette structurelle :**
  - Élimination de `~8 683` LOC dupliquées (`4 × install.py`, `4 × validate.py`, `2 × hook_runtime.py` + `2` copies privées, `3 × exclusive_file_lock`, parseurs de transcripts).
  - Élimination des **3 couplages inversés** par les contrats `SPI-1` (Dashboard Provider SPI), `SPI-2` (`capture_policy` dans `module.json`) et `SPI-3` (`$GRAVITY_HOME/signals/session-metrics/` `signal_v1`), complétés par `SPI-4` (`gravity_shared`).
  - Décomposition stricte sous `< 800` L de tous les monolithes `plugin/` (`collector.py` `3 588` L, `python_ast.py` `1 976` L, `init_env.py` `1 420` L, `inline_scripts.py` `1 379` L, `profile_engine.py` `1 278` L, `validate.py` `1 066` L / `876` L, `architect_provider.py` `963` L, `patch_apply.py` `954` L), des installeurs racine (`1 877` L / `826` L -> `~70` L) et de `audit_ecosystem.py` (`1 016` L -> `< 750` L).
  - Correction des bugs avérés : écriture non atomique `history.py:302`, verrous Windows `history_lock`/`state_file_lock` silencieux, asymétrie `_is_symlink_or_junction`/`_is_lock_oserror`, faux compteur `"0/8"` -> `"0/0"`, repli Snap `/snap/bin/agy` (`~/gravity-worktrees`), nettoyage de `108` fichiers (`344` occurrences) `gravity-studio` et `29` hits `gravity-bridge` actifs.
- **Gouvernance PM & anti-dérive (`R2`) :** 3 couches Hot/Warm/Cold à budgets UTF-8 stricts + **6 portes déterministes fail-closed** (`Spec ID`/`Spec source == validated` dans `waves.py`, `<= 5` fichiers code, mono-workspace, garde `AUD-05-09`, reviewer à froid + `audit_ecosystem.py --verify-parallel --strict`, checkpoints humains bornés).
- **Continuité Git & socle technologique (`R3`, `R4`) :** zéro perte des `+65` commits `dev` ni des WIP non commités (figés sur `archive/pre-refonte-*`), base propre `main` / `refonte/socle`, exécution **100 % bibliothèque standard Python 3.10+** sous Linux et Windows.

---

## 3. Matrice de traçabilité complète

### 3.1 Exigences (`R1–R4`) et Critères d'acceptation (`AC-1..AC-6`) <-> Dossier `01..05`

| Exigence / Critère | Intitulé synthétique | Sections du dossier couvrantes | Jalons & Vérification |
|---|---|---|---|
| **`R1` / `AC-1`** | Conception complète 5 projets, userflows, diagrammes, arbitrage dépôts, revue indépendante | [`04 § 1–4`](04-arbitrage-architecture-depots.md), [`01 § 1–5`](01-cahier-des-charges.md), [`02 § F1–F6`](02-userflows.md), [`03 § 1–5`](03-architecture-et-diagrammes.md), [`05 § 4`](05-gouvernance-pm-et-plan-execution.md) | `M1` (vérification Reviewer + Challenger + Auditeur) |
| **`R2` / `AC-2`** | Gouvernance PM conventionnelle, anti-dérive IA et traçabilité 1:1 vers specs/tâches | [`01 § 2, § 6.2`](01-cahier-des-charges.md), [`03 § 5`](03-architecture-et-diagrammes.md), [`05 § 1, § 2, § 4`](05-gouvernance-pm-et-plan-execution.md) | `M2` (`SPEC-GOV-01`, `SPEC-GOV-02`, `waves.py --check-waves`) |
| **`R3` / `AC-3`** | Préservation WIP & `dev` en référence sans destruction + base propre | [`04 § 1, § 4.5`](04-arbitrage-architecture-depots.md), [`01 § 1`](01-cahier-des-charges.md), [`05 § 3`](05-gouvernance-pm-et-plan-execution.md), [`00 § 4`](00-INDEX.md#4-inventaire-des-références-git-archivepre-refonte--r3-prep) | `M1 Part A` (fait) -> `M2` (`TASK-WS-02`) -> `M6` (`TASK-E2E-02`) |
| **`R4` / `AC-4`** | 100 % Python 3.10+ stdlib (0 dépendance) + compatibilité Linux et Windows | [`04 § 1, § 4.3`](04-arbitrage-architecture-depots.md), [`01 § 5.2, § 6.1`](01-cahier-des-charges.md), [`02 § F6`](02-userflows.md), [`03 § 3, § 4`](03-architecture-et-diagrammes.md), [`05 § 4`](05-gouvernance-pm-et-plan-execution.md) | `M3` (`SPEC-SHARED-01..03`) -> `M6` (`TASK-E2E-01`, `TASK-E2E-02`) |
| **`AC-5`** | 100 % des suites unitaires des 5 projets passent après la dernière modification | [`01 § 6.2`](01-cahier-des-charges.md), [`05 § 4, § 5`](05-gouvernance-pm-et-plan-execution.md) | `M3–M6` (`unittest` + E2E Tiers 1–5) |
| **`AC-6`** | `audit_ecosystem.py --verify-parallel --strict` & `--check-installed` (`0 FAIL`, `0` monolithe) | [`04 § 4.4`](04-arbitrage-architecture-depots.md), [`01 § 2.1, § 3, § 5.1`](01-cahier-des-charges.md), [`03 § 4`](03-architecture-et-diagrammes.md), [`05 § 2, § 4`](05-gouvernance-pm-et-plan-execution.md) | `M4` (`TASK-CORE-05`) -> `M6` (`TASK-E2E-02`) |

### 3.2 Matrice 5 Projets, 30 Fonctionnalités, 6 Cas limites, 12 Contrats, 4 SPI, 6 Familles <-> `SPEC-*` / `TASK-*` / `M1–M6`

| Projet / Axe | Éléments couverts (`01` & `02`) | Contrats / Cas limites | `SPEC-*` associés | `TASK-*` associés (`05 § 4.2`) | Jalon(s) |
|---|---|---|---|---|---|
| **`gravity`** *(Core & SSOT)* | `#1`–`#4`, `#6`–`#8` (overview, init, status, doctor, update, bundle, help) ; `#5` (`gravity_dashboard` SPI-1, 10 outils) ; `#9`–`#10` (`ecosystem_install`, `audit_ecosystem`) | `C1–C5`, `C11`, `C12`, `SPI-1`, `EC-1`, `EC-4`, `EC-6`, `F1`, `F2`, `F6` | `SPEC-CORE-01`, `SPEC-CORE-02` | `TASK-CORE-01`, `TASK-CORE-02`, `TASK-CORE-03`, `TASK-CORE-04`, `TASK-CORE-05` | `M4`, `M6` |
| **`gravity-architect`** | `#11` (`/gravity-architect` nu 0-token), `#12` (`atelier_status.py`), `#13` (`init_workspace.py`), `#14` (`sync_tracking.py` + `core/*`), `#15` (`waves.py`), `#16` (workflows skill & `validate.py`) | `C2`, `C3`, `C6`, `C9`, `C10`, `C11`, `C12`, `SPI-1`, `SPI-2`, `EC-3`, `EC-5`, `F3`, `F6` | `SPEC-GOV-02`, `SPEC-ARCH-01` | `TASK-ARCH-01` (`M2`), `TASK-ARCH-02`, `TASK-ARCH-03` (`M4`) | `M2`, `M4`, `M6` |
| **`gravity-workflow`** | `#17` (`PreToolUse` 17 outils, AST), `#18` (`PostToolUse`), `#19` (`SessionStart` désactivé / `/caveman`), `#20` (`Stop`/`profile_engine`/`evo`), `#21` (`swarm_wave.py`), `#22` (`wave_runner`/`review_pipeline`/`patch_apply`), `#23` (`init_workspace`/`evals`/`statusline`) | `C1–C3`, `C8`, `C9`, `C11`, `C12`, `SPI-1`, `SPI-3`, `SPI-4`, `EC-1`, `EC-2`, `EC-6`, `F3`, `F4`, `F6` | `SPEC-WF-01` | `TASK-WF-01`, `TASK-WF-02`, `TASK-WF-03`, `TASK-WF-04` | `M5`, `M6` |
| **`gravity-metrics`** | `#24` (`SessionStart` désactivé), `#25` (`PreInvocation` + `SPI-2`), `#26` (`cli.py` 10 sous-commandes + `collector` + `history`/`lifecycle`/`pricing`/`workspace_resolver`), `#27` (`audits_reader.py` RO) | `C1–C3`, `C7`, `C10`, `C11`, `C12`, `SPI-1`, `SPI-2`, `SPI-3`, `SPI-4`, `EC-1`, `EC-5`, `F5`, `F6` | `SPEC-MET-01` | `TASK-MET-01`, `TASK-MET-02`, `TASK-MET-03` | `M5`, `M6` |
| **`gravity-workshop`** *(Privé)* | `#28` (gouvernance PM Hot/Warm/Cold, `AGENTS.md`, `ECOSYSTEM.md`, `ROADMAP.md`, `projects.json`, `docs/`, `specs/`, `tasks/`, `tracking/`, `audits/`) | `C10`, `F3` | `SPEC-GOV-01`, `SPEC-WS-01` | `TASK-WS-01`, `TASK-WS-02` (`M2`), `TASK-WS-03` (`M4`) | `M1`, `M2`, `M4`, `M6` |
| **Transverse `gravity_shared` (`#29`, `#30`)** | `#29` (`install.py` 11 flags + `validate.py --strict` communs), `#30` (`atomic_io`, `file_lock`, `path_safety`, `hook_runtime`, `transcript_reader`, `signal_bus`, `sync_shared.py`) | `C1–C5`, `C11`, `C12`, `SPI-1..SPI-4`, `EC-2`, `EC-4`, `EC-6`, `F1–F6` | `SPEC-SHARED-01`, `SPEC-SHARED-02`, `SPEC-SHARED-03` | `TASK-SHARED-01`, `TASK-SHARED-02`, `TASK-SHARED-03`, `TASK-SHARED-04`, `TASK-SHARED-05` | `M3`, `M6` |
| **Validation finale & E2E (`R4`, `AC-5`, `AC-6`)** | Suites unitaires 5 dépôts Python 3.10+ nu, Tiers E2E 1–4, Tier 5 adversarial, `audit_ecosystem.py --verify-parallel --strict` & `--check-installed`, parité Linux/Windows | `EC-1..EC-6`, `C1–C12`, `SPI-1..SPI-4`, `F1–F6` | `SPEC-GOV-03` | `TASK-E2E-01`, `TASK-E2E-02` | `M6` |

---

## 4. Inventaire des références Git `archive/pre-refonte-*` (`R3-prep`)

L'étape M1 Part A a figé sans perte l'intégralité des branches `dev` et des modifications WIP non commitées avant l'ouverture des chantiers de refonte sur base propre :

| Dépôt | Branche active post-M1 | Base propre `main` (SHA complet) | `archive/pre-refonte-dev` (SHA complet & avance) | `archive/pre-refonte-main` (SHA complet) | `archive/pre-refonte-wip` (SHA complet & contenu) |
|---|---|---|---|---|---|
| **`gravity`** | `main` | `b7995a4f2aff46af826c4feadcfd9b8665106d3e` (`v0.3.0`) | `854114e7f58c1c7dbd7301a3504a788f70c22ac6` (`+22` commits) | N/A | N/A (`0` fichier WIP) |
| **`gravity-workflow`** | `main` | `658d8b959048f7782f5e016f5966aecca2a66569` (`v0.4.0`) | `cab1056dca9915e2415928fbd487938e151f207b` (`+13` commits) | N/A | N/A (`0` fichier WIP) |
| **`gravity-metrics`** | `main` | `773f4c69da9e62025d0da5b5798e91b5d8031518` (`v0.5.1`) | `94bf14c4d70909a5760dff75f45f6d834ad402a1` (`+16` commits) | N/A | N/A (`0` fichier WIP) |
| **`gravity-architect`** | `main` | `d1dc3c9985954d913b3a8bb93086ee3ef5fa2542` (`v0.5.1`) | `673a582931927d64af669f36027761060d4c7fa4` (`+14` commits) | N/A | `ed9e78ed2946a0a34d1bd5d28e093b972892d3aa` (`12` fichiers : `11 M`, `1 D`) |
| **`gravity-workshop`** | `refonte/conception` | `c8ece1b84528221194a983392a914265f55074ee` *(ancêtre `origin/main`: `6dfabb1`)* | N/A | `c8ece1b84528221194a983392a914265f55074ee` | `83a8a7e8a978777b4731674928da4aadd10a9169` (`40` chemins `--no-renames` : `11 M`, `11 D`, `18 ??` + `tracking/snapshots/` intact) |

> **Garantie de non-destruction (`R3`) :** aucune des branches `archive/pre-refonte-*` ne peut être modifiée ou supprimée pendant les jalons `M2–M6`. Tout portage depuis `dev` ou les WIP vers `refonte/socle` s'effectue par lecture et ré-implémentation contrôlée rattachée aux `SPEC-*` et `TASK-*` du présent dossier.
