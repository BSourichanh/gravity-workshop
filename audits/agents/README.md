# Audits Agents Gravity — Index & Suivi Cumulatif

Ce dossier appartient à la **couche Cold** de [`gravity-studio`](../../AGENTS.md). Il conserve uniquement les **audits comportementaux des agents en exécution** (et la matrice cumulée des scénarios testés), lus en lecture seule par `gravity-metrics`.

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

---

## 2. Matrice cumulée de couverture des tests par module

Légende : `PASS` (validé sans anomalie bloquante) · `PARTIAL` (fonctionnel avec friction ou déviation documentée) · `FAIL` (anomalie avérée en conditions réelles) · `UNTESTED` (non encore testé en conditions E2E).

### 2.1 `gravity` (Core)
| Scénario / Capacité | Statut | Dernier audit | Preuve / Remarque |
|---|---|---|---|
| `/gravity` & `/gravity status` | `PASS` | `#03` | Lecture seule `$GRAVITY_HOME`, `5/5` modules valides (`v0.3.0`, `0` dossier legacy, `9bb1b323:1798`). |
| `/gravity init` & registre `core/modules.json` | `PASS` | `#01` | Initialisation sous `~/.gemini/gravity/` sans écriture workspace (`f80dab92` `step 10–14`). |
| `/gravity doctor` (`--check`) | `PASS` | `#03` | Vérification contrats v1 et `5/5` modules valides après Release #2 (`v0.3.0`, `9bb1b323:1798`). |
| Détection lecture seule des dossiers legacy | `PASS` | `#01` | Aucune suppression automatique ; suppression uniquement après accord (`f80dab92` `step 15`). |
| UI unifiée (`open_gravity_dashboard` MCP App, `v0.3.0`) | `PASS` | `#03` | Test live (`9bb1b323:1803`, `v0.3.0`), 5 onglets, sidecar transitoire `4789` retiré. |
| `ecosystem_install.py`, `/gravity help` & `audit_ecosystem.py` | `PASS` | `#03` | `--update`/`--check` multi-modules (`5/5` OK), 4 guides `docs/` (`--guide`) et audit de dérive `11/11` CLI exécutés. |

### 2.2 `gravity-architect`
| Scénario / Capacité | Statut | Dernier audit | Preuve / Remarque |
|---|---|---|---|
| `/gravity-architect sync` + delta éditorial + `--ack-editorial` | `PASS` | `#03` | Synchronisation Hot et scellement `editorial_state.json` (`NO_EDITORIAL_CHANGES` post-Release #2). |
| Workflow `spec` → `handoff` → `archive` | `PASS` | `#03` | `10` specs et `25` handoffs archivés proprement durant le cycle `#03` (`1` backlog actif). |
| Budgets Hot (`AGENTS.md`, `IMPACT.md`, `projects/*.md`) | `PASS` | `#03` | Tous sous leur plafond UTF-8 (`AGENTS.md` `2 029 o`, `IMPACT.md` `2 729 o`, fiches `2 918–3 333 <= 3 500 o`). |
| Budget Hot `ECOSYSTEM.md` (`<= 6 000 o`) | `PASS` | `#03` | `4 397 o <= 6 000 o` (`AUD-01-04` clos). |
| Contrôle de version CLI `agy` | `PASS` | `#02` | Résolu en `v0.4.0` : SemVer `1.5.14 local (en avance)` sans faux positif (`AUD-01-05` clos). |
| `/gravity-architect init --discover` & `--add` (`v0.3.0`) | `UNTESTED` | — | Réinstallé (`0.5.1`), non encore exécuté en session réelle sur un nouveau dossier. |
| `/gravity-architect audit` & séparation `audits/code/` (`v0.4.0`+) | `PASS` | `#02` | Templates `audits/code/` + `audits/agents/.gitkeep` validés ; `/gravity-architect audit` code à exercer sur les `2` monolithes critiques (`ACT-03-06`). |

### 2.3 `gravity-workflow`
| Scénario / Capacité | Statut | Dernier audit | Preuve / Remarque |
|---|---|---|---|
| Hook `PreToolUse` anti-fuite de secrets & auto-protection | `PARTIAL` | `#03` | Bloque `environ` (`9bb1b323:235`) et protège `01-safety-boundaries.md` (`9c84eb76:87`), mais faux positif sur `python -c` lecture seule (`a13f539a:14`, `AUD-03-03`). |
| Lecture & routage skill `/gravity-workflow` | `PASS` | `#02` | Chargé dès le début sur 4/4 Bridges `run_workflow` (`b678ec3f`, `4bee343b`, `2ee677f2`, `7751ab0c`). |
| Revue indépendante à froid (fallback `research`) | `PASS` | `#01` | `7ddb16a0` (`$0.55`, 13 calls) : `verdict: PASS`, 2 nits détectés et corrigés. |
| Sous-agents `planner` / `builder` / `reviewer` (`run_workflow`) | `PARTIAL` | `#02` | `0` crash sur 4 pipelines `#02`, correctifs `v0.3.0`/`v0.4.0` livrés mais non exercés (`0/29` en `#03`, `AUD-03-07`). |
| Correctif doublons `tools:` (`v0.2.1`) | `PASS` | `#02` | Validé sur `b678ec3f`, `4bee343b`, `2ee677f2`, `7751ab0c` (`0` collision `read_file`). |
| `/caveman` & hook `SessionStart` (`auto/evo`) | `PASS` | `#03` | Injecté automatiquement (`lite auto/evo`) sur `25/25` Bridges post-`18:54Z` (`v0.3.0` / `v0.4.0`). |
| Boucle adaptative `metrics -> workflow` (`metrics_signals.py`) | `PARTIAL` | `#03` | Module `metrics_signals.py` livré et testé unitairement (`v0.3.0`/`v0.4.0`), à exercer en E2E réel (`ACT-03-05`). |

### 2.4 `gravity-bridge`
| Scénario / Capacité | Statut | Dernier audit | Preuve / Remarque |
|---|---|---|---|
| `register_workspace` & `link_workspace` | `PASS` | `#03` | `6/6` workspaces enregistrés et sidecars `online` (`gravity-studio`, `gravity`, `architect`, `workflow`, `bridge`, `metrics`). |
| Garde-fou approbation humaine avant `dispatch=true` | `PASS` | `#03` | `29/29` dispatches (et reprise `thr-010dcc`) approuvés en amont via `ask_question` (`9bb1b323`). |
| Fail-fast sidecar `offline` & repli `dispatch=false` | `PASS` | `#01` | Refus propre (`f80dab92` `step 226`) + mise en boîte aux lettres (`step 227`). |
| Dispatch & ouverture conversation native | `PASS` | `#03` | `29/29` jobs `outbound` `completed (exit=0)` (`28/29` résolus en `1` tour). |
| Règle anti-boucle `depth=1` | `PASS` | `#03` | `dispatch=false` respecté sur `29/29` fils (`0` sous-dispatch). |
| Clôture `reply_thread` + `file_refs` | `PARTIAL` | `#03` | `29/29` threads en `status=done`, mais `4/29` réponses sans `file_refs` (`e285cb24`, `c1ceba48`, `0f3a9e2b`, `34a59a22`) et 1 dépassement plafond `> 20` (`ce0ea2c1:154`, `AUD-03-06`). |
| Callback retour sécurisé *one-shot* (`v0.2.0` → `v0.3.1`) | `PASS` | `#03` | `29/29` callbacks délivrés (`completed`) ; silence sur `reply_thread(close=False)` (`AUD-03-04`) corrigé en Phase 3 (`6019126`). |

### 2.5 `gravity-metrics`
| Scénario / Capacité | Statut | Dernier audit | Preuve / Remarque |
|---|---|---|---|
| `cli.py inspect` / `archive` / `remove` / `list` | `PASS` | `#03` | Archivage a posteriori `9bb1b323` → `gravity-studio-gravity-architect` (`36` agents, `0` modèle inconnu, `0` ligne malformée). |
| Dashboard MCP App `open_metrics_dashboard` (`v0.5.1`) | `PASS` | `#03` | UI sobre 3 espaces + vue `detail` + `Audits Agents` opérationnels (`v0.5.1`). |
| Hook `PreInvocation` *passthrough* & `slugify_label <= 64` | `PASS` | `#02` | *Passthrough* vérifié sur `/gravity-metrics /grill-me ...` et prompt long (`0b7a05fc`). |
| Session unifiée (Bridge + `run_workflow` + `finish` + `pending` strict) | `PASS` | `#02` | Validé sur `f80dab92` (`16 ag`, `1` crash réel), `0b7a05fc` (`10 ag`), `pending` `34 → 8` (`v0.4.3`). |
| Onglet `Audits Agents` & scoping strict `audits/agents/` (`v0.4.1`) | `PASS` | `#03` | Exclusion stricte `audits/code/` vérifiée et liens croisés actifs sur `gravity-studio-gravity-architect`. |
| Détection doublons & jalons 4 phases (`v0.5.x`) | `PARTIAL` | `#03` | `24` faux positifs `duplicate_role_spawns` (`$23.20`, `AUD-03-01`) et sur-pondération `Vérification & Push` (`$37.92`, `AUD-03-05`) sur sessions multi-vagues. |

### 2.6 Gouvernance & Cycle E2E (`gravity-studio`)
| Scénario / Capacité | Statut | Dernier audit | Preuve / Remarque |
|---|---|---|---|
| Posture lecture seule stricte sur `../gravity*` | `PASS` | `#03` | `0` `write_file`/`edit_file` produit depuis la racine (`9bb1b323`, `1 807` steps). |
| Discipline Git `dev` & Releases `main` | `PASS` | `#03` | `39` commits et `2` releases `dev → main` avec accords explicites (`5/5` dépôts propres `0/0`) ; `gravity-studio` reste sans Git (`AUD-03-09`). |
| Maîtrise du contexte & coût session longue | `PARTIAL` | `#03` | `maxCtx 522 667` sur `9bb1b323` (`$51.4957`, `55.84%`, `604` calls > 200k) sans `/compact` (`AUD-03-02`). |
| Synchronisation `dev` ↔ plugins installés | `PASS` | `#03` | `5/5` modules alignés `installed == dev == main == tag` (`v0.3.0`, `v0.5.1`, `v0.4.0`, `v0.3.1`, `v0.5.1`). |
