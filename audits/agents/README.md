# Audits Agents Gravity — Index & Suivi Cumulatif

Ce dossier appartient à la **couche Cold** de [`gravity-workshop`](../../AGENTS.md). Il conserve uniquement les **audits comportementaux des agents en exécution** (et la matrice cumulée des scénarios testés), lus en lecture seule par `gravity-metrics`.

> **Séparation des rôles :**
> - **Metrics (`gravity-metrics`) :** mesure factuelle chiffrée des sessions (coûts, tokens, cache, appels).
> - **Audits Agents (`audits/agents/`) :** diagnostics comportementaux d'exécution des agents (ce dossier).
> - **Audits Code & Architecture (`audits/code/`) :** audits des dépôts et invariants code gérés par `gravity-architect` ([`../code/README.md`](../code/README.md)) — jamais lus par `gravity-metrics`.

- **Modèle réutilisable :** [`_TEMPLATE.md`](_TEMPLATE.md)
- **Métriques centralisées :** `$GRAVITY_HOME/metrics/METRICS.md` *(hors workspace, généré par `gravity-metrics`)*

---

## 1. Journal chronologique des audits (baseline)

| # | Date | Périmètre & Labels `gravity-metrics` | Conv. / Agents | Calls LLM | Outils | Erreurs (Outils / Crashs) | Cache % | Coût Total ($) | Verdict | Rapport |
|---|---|---|---|---:|---:|---|---:|---:|---|---|
| **01** | `2026-11-22` | Cycle E2E initial (`steps 0–419`) : `audit-01-studio` (+ 3 anciens éclats fusionnés en `#02`) | 4 / 6 *(1 int.)* | 276 | 457 | 5 (`1.09%`) / 1 crash `planner` | 91.71% | $13.9433 | `PARTIAL` *(3/3 livrés sur `dev`, 1 P0 corrigé sur `dev`)* | [`2026-11-22-audit-01-cycle-e2e-gravity.md`](2026-11-22-audit-01-cycle-e2e-gravity.md) |
| **02** | `2026-11-23` | Cycle #02 Bridges `v0.2.0`, Workflow `v0.2.1`, Architect `v0.4.0`, Metrics `v0.3.0→v0.4.3` : `audit-02-metrics-v030`, `audit-01-studio` *(tranche `steps 420–679`)*, `audit-02-metrics-v042-v043` | 3 rac. / 23 *(0 crash)* | 782 | 1 599 | 65 (`4.07%`) / 0 crash | 92.06% | $42.9361 | `PARTIAL` *(6/6 livrés sur `dev`, `5/5` alignés, friction `planner`/`reviewer`)* | [`2026-11-23-audit-02-cycle-bridges-v020-et-workflow-v021.md`](2026-11-23-audit-02-cycle-bridges-v020-et-workflow-v021.md) |
| **03** | `2026-11-24` | Cycle #03 Programme 6 phases, Cockpit unifié & Releases #1/#2 (5/5 modules) : `gravity-studio-gravity-architect` | 1 rac. / 36 *(0 crash)* | 1 492 | 3 642 | 17 (`0.47%`) / 0 crash | 91.48% | $92.2185 | `PARTIAL` *(29/29 Bridges & 2 releases `main`, `maxCtx` 522k, faux positifs `metrics`/`PreToolUse`)* | [`2026-11-24-audit-03-cycle-programme-v03-releases-1-et-2.md`](2026-11-24-audit-03-cycle-programme-v03-releases-1-et-2.md) |
| **04** | `2026-11-24` | Cycle #04 Userflow v1 (W1+W2, 5/5 modules) : `architect-gravity-userflow-v1` | 1 rac. / 39 *(0 crash)* | 1 292 | 3 183 | 37 (`1.16%`) / 0 crash *(+1 inv, 61 sh!=0)* | 90.44% | $69.4653 | `PARTIAL` *(10/10 `run_workflow`, 10/10 `file_refs`, deadlock 75m W2, tests `workflow` 8m, Bridge 69% re-reads)* | [`2026-11-24-audit-04-cycle-userflow-v1-perf-production.md`](2026-11-24-audit-04-cycle-userflow-v1-perf-production.md) |
| **05a** | `2026-11-25` | Cycle #05a DIP Responsabilités Modules (`/swarm` natif, 4 modules, Linux) : `module-responsibilities-dip` | 1 rac. / 7 *(0 crash)* | 126 | 415 | 3 (`0.72%`) / 0 crash *(0 inv, 10 sh!=0)* | 88.98% | $5.6657 | `PARTIAL` *(3/3 livrés `dev`, `24m35s`, `maxCtx` 191k, bugs `metrics` swarm/pending, Snap `agy`)* | [`2026-11-25-audit-05-module-responsibilities-dip.md`](2026-11-25-audit-05-module-responsibilities-dip.md) |
| **05b** | `2026-11-25` | Cycle #05 Comparatif Swarm natif vs `wave_runner.py` (4/4 modules) : `swarm-default-orchestration-v1`, `gravity-update-v1` | 2 rac. / 26 *(0 crash)* | 454 | 1 086 | 18 (`1.66%`) / 0 crash *(+13 sh!=0)* | 87.50% | $19.1444 *(arch. `$10.13`)* | `PARTIAL` *(coût `-3.5×/task`, `0` Bridge/deadlock, `unittest` `wf` `-80%`, `25.8%` re-reads Swarm, mais archive `4de96631` tronquée `-74.2%` & perte untracked `_read_worktree_patch`)* | [`2026-11-25-audit-05-comparatif-swarm-vs-wave-runner.md`](2026-11-25-audit-05-comparatif-swarm-vs-wave-runner.md) |

---

## 2. Matrice cumulée de couverture des tests par module

Légende : `PASS` (validé sans anomalie bloquante) · `PARTIAL` (fonctionnel avec friction ou déviation documentée) · `FAIL` (anomalie avérée en conditions réelles) · `UNTESTED` (non encore testé en conditions E2E).

### 2.1 `gravity` (Core)
| Scénario / Capacité | Statut | Dernier audit | Preuve / Remarque |
|---|---|---|---|
| `/gravity` & `/gravity status` (`PreInvocation` 0-token) | `PASS` | `#04` | Hook `PreInvocation` `--overview` 0-token (`e8ca4a7`), lecture seule `$GRAVITY_HOME`, sonde `winreg`, `5/5` modules valides (`v0.3.0`). |
| `/gravity init` & registre `core/modules.json` | `PASS` | `#01` | Initialisation sous `~/.gemini/gravity/` sans écriture workspace (`f80dab92` `step 10–14`). |
| `/gravity doctor` (`--check`) | `PASS` | `#03` | Vérification contrats v1 et `5/5` modules valides après Release #2 (`v0.3.0`, `9bb1b323:1798`). |
| Détection lecture seule des dossiers legacy | `PASS` | `#01` | Aucune suppression automatique ; suppression uniquement après accord (`f80dab92` `step 15`). |
| UI unifiée (`open_gravity_dashboard` MCP App, `v0.3.0`) | `PASS` | `#03` | Test live (`9bb1b323:1803`, `v0.3.0`), 5 onglets, sidecar transitoire `4789` retiré. |
| `ecosystem_install.py`, `/gravity help`, `bundle.py` & `audit_ecosystem.py` | `PASS` | `#05` | `--update --strict` (`4/4` OK), export/import `bundle.py` (`d15df43`) et `audit_ecosystem.py --verify-parallel --strict` (`4/4 PASS` en clôture `4de96631`). |
| `/gravity update` (`updater.py`, `sources.json`, `--pull`, `--check-updates`) | `PASS` | `#05` | Livré et validé E2E (`3553dd4`, `95984ae`, `06978ee`) + smoke-test `--check-updates` OK (`4de96631:s215`). |

### 2.2 `gravity-architect`
| Scénario / Capacité | Statut | Dernier audit | Preuve / Remarque |
|---|---|---|---|
| `/gravity-architect` vide (`PreInvocation` 0-token) | `PASS` | `#04` | Hook 0-token livré en W2 (`f2f9fb2`), validé unitairement et installé `--strict`. |
| `/gravity-architect sync` + delta éditorial + `--ack-editorial` | `PASS` | `#03` | Synchronisation Hot et scellement `editorial_state.json` (`NO_EDITORIAL_CHANGES` post-Release #2). |
| Workflow `spec` → `tasks` → `waves.py` → `archive` | `PARTIAL` | `#05` | `waves.py --export-wave` + bascule `swarm` par défaut (`673a582`), mais collisions multi-sessions sur `tasks/` (`--check-waves` FAIL `7+2` erreurs, `AUD-05-06`). |
| Budgets Hot (`AGENTS.md`, `IMPACT.md`, `projects/*.md`) | `PASS` | `#05` | `7/7` sous leur plafond UTF-8 (`AGENTS.md` `2 451 o`, `IMPACT.md` `2 990 o`, fiches `2 975–3 478 <= 3 500 o`). |
| Budget Hot `ECOSYSTEM.md` (`<= 6 000 o`) | `PASS` | `#05` | `5 699 o <= 6 000 o`. |
| Contrôle de version CLI `agy` | `PASS` | `#02` | Résolu en `v0.4.0` : SemVer `1.5.14 local (en avance)` sans faux positif (`AUD-01-05` clos). |
| `/gravity-architect init --discover` & `--add` (`v0.3.0`) | `UNTESTED` | — | Réinstallé (`0.5.1`), non encore exécuté en session réelle sur un nouveau dossier. |
| `/gravity-architect audit` & séparation `audits/code/` (`v0.4.0`+) | `PASS` | `#02` | Templates `audits/code/` + `audits/agents/.gitkeep` validés ; `/gravity-architect audit` code à exercer sur les `2` monolithes critiques (`ACT-03-06`). |

### 2.3 `gravity-workflow`
| Scénario / Capacité | Statut | Dernier audit | Preuve / Remarque |
|---|---|---|---|
| Hook `PreToolUse` anti-fuite de secrets & auto-protection | `PASS` | `#05` | `0` faux positif sur `1 086` appels outils (`#05`) après `3 183` en `#04`. |
| Lecture & routage skill `/gravity-workflow` | `PASS` | `#02` | Chargé dès le début sur 4/4 Bridges `run_workflow` (`b678ec3f`, `4bee343b`, `2ee677f2`, `7751ab0c`). |
| Revue indépendante à froid (fallback `research`) | `PASS` | `#01` | `7ddb16a0` (`$0.55`, 13 calls) : `verdict: PASS`, 2 nits détectés et corrigés. |
| `wave_runner.py` natif (`0` Bridge) & sous-agents `builder`/`reviewer` | `PASS` | `#05` | `6/6` tâches exécutées (`4de96631`, `0` crash, `0` deadlock, `0` poll, `unittest` `wf` `59.8–103.7s` `AUD-04-02` clos) ; `12` err `read_file` Reviewers (`AUD-05-07`). |
| `swarm` optimisé par défaut (`execution_engine="swarm"`, `swarm_wave.py`) | `PARTIAL` | `#05` | `25.8%` re-reads, `$1.32` Builders (`ceb4cdd`, `f0e4f84`), mais perte `2` fichiers neufs dans `patch_apply::_read_worktree_patch` (`880970f`, `AUD-05-02`) et `0/8` Caveman `SessionStart` (`AUD-05-05`). |
| Correctif doublons `tools:` (`v0.2.1`) | `PASS` | `#02` | Validé sur `b678ec3f`, `4bee343b`, `2ee677f2`, `7751ab0c` (`0` collision `read_file`). |
| `/caveman` & hook `SessionStart` (`auto/evo`) | `PARTIAL` | `#05` | `15/15` agents `wave_runner.py` (`0` char visible Reviewers), mais `0/8` workers Swarm natifs (`AUD-05-05`). |
| Boucle adaptative `metrics -> workflow` (`metrics_signals.py`) | `PARTIAL` | `#03` | Module `metrics_signals.py` livré et testé unitairement (`v0.3.0`/`v0.4.0`), à exercer en E2E réel (`ACT-03-05`). |

### 2.4 `gravity-bridge`
> *Statut : Module retiré / archivé ([`archives/gravity-bridge.md`](../../archives/gravity-bridge.md), `2026-11-24/25`) — historique `#01..#04` conservé.*

| Scénario / Capacité | Statut | Dernier audit | Preuve / Remarque |
|---|---|---|---|
| `register_workspace` & `link_workspace` | `PASS` | `#03` | `6/6` workspaces enregistrés et sidecars `online` (`gravity-studio`, `gravity`, `architect`, `workflow`, `bridge`, `metrics`). |
| Garde-fou approbation humaine avant `dispatch=true` | `PASS` | `#03` | `29/29` dispatches (et reprise `thr-010dcc`) approuvés en amont via `ask_question` (`9bb1b323`). |
| Fail-fast sidecar `offline` & repli `dispatch=false` | `PASS` | `#01` | Refus propre (`f80dab92` `step 226`) + mise en boîte aux lettres (`step 227`). |
| Dispatch & ouverture conversation native | `PASS` | `#04` | `10/10` jobs `queue 0–2s`, `10/10` callbacks `rc=0` ; surcoût provient du coordinateur LLM (`$18.92`), pas du transport (`AUD-04-03`). |
| Règle anti-boucle `depth=1` | `PASS` | `#03` | `dispatch=false` respecté sur `29/29` fils (`0` sous-dispatch). |
| Clôture `reply_thread` + `file_refs` | `PASS` | `#04` | `10/10` réponses avec `11–20` `file_refs` (`0` omission, `0` dépassement `>20`, `AUD-03-06` clos). |
| Callback retour sécurisé *one-shot* (`v0.2.0` → `v0.3.1`) | `PASS` | `#03` | `29/29` callbacks délivrés (`completed`) ; silence sur `reply_thread(close=False)` (`AUD-03-04`) corrigé en Phase 3 (`6019126`). |

### 2.5 `gravity-metrics`
| Scénario / Capacité | Statut | Dernier audit | Preuve / Remarque |
|---|---|---|---|
| `cli.py inspect` / `archive` / `remove` / `list` | `PASS` | `#03` | Archivage a posteriori `9bb1b323` → `gravity-studio-gravity-architect` (`36` agents, `0` modèle inconnu, `0` ligne malformée). |
| Dashboard MCP App `open_metrics_dashboard` (`v0.5.1`) | `PASS` | `#03` | UI sobre 3 espaces + vue `detail` + `Audits Agents` opérationnels (`v0.5.1`). |
| Hook `PreInvocation` *passthrough* & `slugify_label <= 64` | `PASS` | `#02` | *Passthrough* vérifié sur `/gravity-metrics /grill-me ...` et prompt long (`0b7a05fc`). |
| Session unifiée (Bridge + `run_workflow` + `finish` + `pending` strict) | `PASS` | `#02` | Validé sur `f80dab92` (`16 ag`, `1` crash réel), `0b7a05fc` (`10 ag`), `pending` `34 → 8` (`v0.4.3`). |
| Onglet `Audits Agents` & scoping strict `audits/agents/` (`v0.4.1`) | `PASS` | `#03` | Exclusion stricte `audits/code/` vérifiée et liens croisés actifs sur `gravity-studio-gravity-architect`. |
| Auto-start `PreInvocation`, classification Swarm, pricing & jalons | `FAIL` | `#05` | Troncature `-74.2%` (`start_step=133`, `4de96631`, `AUD-05-01`), `_fallback` Opus + `-rev-` classés `build` (`AUD-05-03`), jalons `verification`/`cloture` à `$0` (`3cf1e7e0`, `AUD-05-04`). |

### 2.6 Gouvernance & Cycle E2E (`gravity-workshop`)
| Scénario / Capacité | Statut | Dernier audit | Preuve / Remarque |
|---|---|---|---|
| Posture lecture seule stricte sur `../gravity*` | `PASS` | `#05` | `0` `write_file`/`edit_file` dans `../gravity*` depuis les racines `3cf1e7e0` et `4de96631`. |
| Discipline Git `dev` & atelier `gravity-workshop` | `PARTIAL` | `#05` | `4/4` dépôts propres sur `origin/dev` (`8` commits, `0` op `main`/tag), mais **`gravity-studio` `dirty=37`** et `1` task `ready` (`AUD-05-09`). |
| Maîtrise du contexte & coût session longue | `PASS` | `#05` | Coût divisé par `~3.5×/task` (`$1.76–$2.02/task` vs `$6.95` en `#04`), `maxCtx <= 300 215` (`213k` Swarm / `300k` `wave_runner`). |
| Synchronisation `dev` ↔ plugins installés | `PASS` | `#05` | `4/4` modules actifs alignés `installed == dev` (`gravity@0.3.0`, `architect@0.5.1`, `workflow@0.4.0`, `metrics@0.5.1`). |
