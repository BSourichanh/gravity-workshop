# Audit #03 — Cycle Programme 6 Phases, Cockpit Unifié & Releases #1/#2

- **ID :** `audit-03`
- **Date de l'audit :** `2026-11-24` *(fenêtre testée : `2026-11-23T16:39:58Z` → `2026-11-23T23:54:33Z`, durée `7h14m35s`, soit `17:39` → `00:54` `+01:00`)*
- **Périmètre :** Cycle E2E complet sur les 5 dépôts Gravity depuis `gravity-studio` — conception (`/grill-me`, `/boost`, `6` sous-agents `depth 1–2`), `29` délégations `/gravity-bridge` en 6 phases (CLI commun, Principes/init DRY, Optimisation tokens/signaux, Cockpit unifié MCP App `gravity v0.3.0`, Docs UX & retrait sidecar `4789`, SRP/DRY + `audit_ecosystem.py`), et 2 paliers Release sur `main` (`#1` puis `#2`) avec tags annotés et réinstallations locales `ecosystem_install.py --update`.
- **Conversations & Labels `gravity-metrics` :**
  1. `gravity-studio-gravity-architect` (`9bb1b323-f46d-476d-a887-62752ceab271`) — Session unifiée complète : `1` racine (`gravity-studio`), `6` sous-agents de conception (`depth 1–2`), `29` enfants Bridge (`depth 1`) sur les 5 dépôts (`36` agents au total).
- **Versions plugins installées vs `dev` / `main` :** `gravity@0.3.0`, `gravity-architect@0.5.1`, `gravity-workflow@0.4.0`, `gravity-bridge@0.3.1`, `gravity-metrics@0.5.1` (`agy 1.5.14`, **5/5 alignés `installed == dev == main == tags`**, `0` dossier legacy).
- **Verdict global :** `PARTIAL` — **29/29** handoffs Bridge livrés, validés (`validate.py`, `agy plugin validate`, tests) et fusionnés sur `main` en 2 releases propres (**0 crash**, taux d'erreur divisé par **8.6×** vs `#02` : `4.07% → 0.47%`, **29/29** callbacks *one-shot*, `0` écriture hors atelier depuis la racine), mais plusieurs anomalies comportementales et métriques restent ouvertes : contexte racine non compacté (`maxCtx 522 667`, `55.84%` du coût de `$92.2185`), `24` faux positifs `duplicate_role_spawns` (`$23.1977`) et découpage `milestones` biaisé dans `gravity-metrics`, faux positif `PreToolUse` sur `python -c` lecture seule (`a13f539a`) et auto-blocage template `01-safety-boundaries.md` (`9c84eb76`), `4/29` réponses Bridge sans `file_refs`, et `0/29` exécution du pipeline `run_workflow` (`Planner`/`Builder`/`Reviewer`).

---

## 1. Parcours & timeline E2E

| Heure (UTC) | Conversation / Step | Événement / Action | Statut | Friction / Observation |
|---|---|---|---|---|
| `16:39:58Z` → `17:14:56Z` | `9bb1b323` (`steps 0–193`) | `/gravity /gravity-architect`, `init_env.py --status`, `sync_tracking.py`, puis `/grill-me /boost` (`steps 53–73`) sur le pivot cockpit MCP App native unifiée vs sidecar `4790` et ventilation des notes d'onboarding. | `OK` | `2` micro-erreurs (`edit_file` `step 137`) ; passage manuel `Neon XHigh → High` (`step 22`). |
| `17:14:56Z` → `18:01:18Z` | `9bb1b323` (`steps 194–283`) + 6 sous-agents (`21f9a80b`, `5a47e420`, `c34903a6`, `92dec96d`, `ddd19860`, `8e7b2292`) | `/boost` UX Metrics + refonte presets Workflow 3 profils (`low`/`standard`/`deep`), micro-test `run_workflow` bloqué par `PreToolUse` (`step 235`, `environ`), rédaction specs/handoffs Phase 1. | `OK` | `6/6` sous-agents de conception sans erreur ; micro-test `run_workflow` bloqué comme attendu sur `environ`, `file does not exist` (`step 231`). |
| `18:11:54Z` → `18:55:00Z` | `9bb1b323` (`steps 284–373`) + 4 Bridges Vague 1 (`15daa41a`, `aa62eef5`, `ef7f9b9c`, `3f908201`) | Feu vert `ask_question` (`step 285`) ; dispatch `gravity-bridge`, `gravity-metrics` (`v0.5.0`), `gravity-workflow` (`v0.3.0`) ; enregistrement/liaison `gravity` (`steps 312–336`), puis dispatch `thr-20261123-0dfd97` (`step 346`). `4/4` callbacks reçus, `ecosystem_install.py --update` (`5/5` `[OK]`). | `PARTIAL` | Relance utilisateur `"pas compris"` (`step 337`) avant dispatch auto `gravity`, puis `"workflow est pas a jour ?"` (`step 374`) et redémarrage (`step 378`, `Neon High → XHigh`). |
| `19:05:40Z` → `19:29:42Z` | `9bb1b323` (`steps 381–455`) + Bridge `c0b0da44` (`thr-20261123-d0c18b`) | Feu vert commits Vague 1 sur `dev` + Phase 1 Vague 2 (`gravity-workflow` unification `install.py`/`uninstall.py`) ; callback reçu à `19:19:37Z`. | `OK` | `0` erreur sur `c0b0da44`. *(Note : `9bb1b323` masquée dans `ignored.json` à `19:37:28Z` lors de tests UX hors session).* |
| `19:29:42Z` → `20:39:32Z` | `9bb1b323` (`steps 456–695`) + 3 Bridges Phase 2 (`9c84eb76`, `0f4e6737`, `e79de6e6`) | Arbitrages utilisateur sur auto-push `dev` et auto-update studio (`steps 532, 582`). Dispatch Phase 2 (Principes/init DRY, garde-fous Architect, D4 Core). | `PARTIAL` | **Incident `19:40Z`–`20:28Z` (`AUD-03-03`/`AUD-03-04`) :** `9c84eb76` bloqué par `PreToolUse` (`steps 83, 87` sur `01-safety-boundaries.md`) répond en `close=False` à `19:47:01Z` sans callback → `18 min` d'attente silencieuse jusqu'à `"je vois aucun agents travailler la tu attends quoi ?"` (`step 607`), arbitrage `.tmpl` (`step 620`), reprise `20:08:16Z` → clôture `20:28:33Z`. |
| `20:40:01Z` → `21:20:33Z` | `9bb1b323` (`steps 701–889`) + 5 Bridges Phase 3 (`b8e74ab9`, `e19f6bf5`, `c01381db`, `60d26a00`, `54da1573`) | Feu vert Phase 3 (`step 701`) : cure `SKILL.md`/règles D4, `metrics_signals.py`, et correctif `gravity-bridge` callback sur `close=False` (`6019126`). `5/5` callbacks reçus, push `origin/dev` + `--update`. | `OK` | `2` micro-erreurs `edit_file` (`b8e74ab9:120`, `60d26a00:46`) et `1` sur spec (`9bb1b323:743`). |
| `21:21:15Z` → `21:28:32Z` | `9bb1b323` (`steps 890–965`) | Feu vert Release #1 (`ask_question` `step 895`) : bumps SemVer, `CHANGELOG.md`, `validate.py --strict`, `agy plugin validate --strict`, tests, merge `--ff-only dev → main`, tags (`v0.2.0`/`v0.5.0`/`v0.3.0`), push et `--update`. | `OK` | Redémarrage IDE (`step 966`, `"il reste combien de phase ?"`). |
| `21:38:17Z` → `22:03:01Z` | `9bb1b323` (`steps 969–1103`) + 2 Bridges Phase 4 (`accad16b` Lot 1A, `ce0ea2c1` Lot 1B) | Socle `plugin/dashboard/` lecture seule + serveur MCP App `gravity_dashboard` + UI HTML. | `OK` | `ce0ea2c1` heurte le plafond `file_refs > 20` (`step 154`) puis corrige (`step 155`). |
| `22:01:32Z` → `23:37:52Z` | `9bb1b323` (`steps 1100–1722`) + 14 Bridges en vagues parallèles (`e285cb24`, `53895757`, `350beef0`, `89da745a`, `c1ceba48`, `0afdf37b`, `94331ca5`, `a13f539a`, `0d0d619c`, `0f3a9e2b`, `2caa2c7c`, `260a1da7`, `2048e0cf`, `34a59a22`) | `/grill-me` parallélisation par dépôt indépendant (`steps 1104–1129`) → Dashboard Lot 2, Docs UX Hub (`/gravity help`, 4 guides), découpage SRP/DRY (`sync_tracking`, `test_unit`, `safety_policy`, `audit_ecosystem.py`), retrait sidecar `4789`, et parité CLI `11/11` (`--strict`/`--no-fix-python`, feu vert `step 1608`). | `PARTIAL` | Faux positif `PreToolUse` sur `python -c` lecture seule (`a13f539a:14`) ; `4/14` réponses avec `file_refs=[]`. |
| `23:37:52Z` → `23:54:33Z` | `9bb1b323` (`steps 1723–1806`) | Feu vert Release #2 (`step 1723`) → bumps, validations, merge `dev → main`, tags (`v0.3.0`/`v0.5.1`/`v0.4.0`/`v0.3.1`), push, `--update`, `sync_tracking --ack-editorial` (`NO_EDITORIAL_CHANGES`), redémarrage (`step 1796`) et test live `open_gravity_dashboard` (`step 1803`). | `OK` | `5/5` modules valides, `0` dossier legacy, `6/6` sidecars Bridge online. |

### Bilan d'autonomie & trajectoire
- **Autonomie Bridge (`28/29` en 1 tour) :** `28` fils Bridge sur `29` ont livré, validé (`validate.py`, `agy plugin validate`, tests) et répondu en `1` seul aller-retour (`user_inputs = 1`). Seul `thr-20261123-010dcc` (`9c84eb76`) a requis un 2e tour suite au blocage `PreToolUse` sur `01-safety-boundaries.md`.
- **Callbacks *one-shot* (`29/29`) :** 100 % des fils ont déclenché un job `callback` `completed (exit=0)` vers `9bb1b323` (y compris sur réponse ouverte après le correctif `gravity-bridge` `6019126`).
- **Pilotage orchestrateur :** `29` inputs utilisateur dans la racine sur `7h14m` (dont `4` redémarrages IDE, `1` relance sur silence `close=False` à `step 607`, arbitrages `/grill-me` et validations groupées de vagues/releases). Aucune interruption ni crash d'agent (`0` crash).

---

## 2. Coûts, tokens, cache & modèles

*Source : `gravity-metrics v0.5.1` (`reports/gravity-studio-gravity-architect.json`, profil `2026_nov_standard`, fenêtre `gravity_session` identique à `full_conversation`, `0` ligne malformée, `0` modèle inconnu).*

| Label / Rôle (`UUID`) | Modèles (calls) | Agents (Prof.) | Inputs | Calls LLM | Outils | Err (%) | Max Ctx | Tokens (In / Cache / Out) | Cache % | Durée (Parall.) | Coût ($) | Éco. Cache ($) |
|---|---|---:|---:|---:|---:|---:|---:|---|---:|---|---:|---:|
| Orchestrateur racine (`9bb1b323`, `gravity-studio`) | `hydrogen-xhigh` (314), `neon-xhigh` (147), `neon-high` (58) | 1 (`p.0`) | 29 | 519 | 1 121 | 4 (`0.36%`) | 522 667 | 14 723 131 / 127 286 820 / 770 085 | 89.63% | 7h14m35s | $51.4957 | $247.1266 |
| Conception `L1` Metrics UX (`21f9a80b`) + Presets (`5a47e420`) | `neon-high` (12) | 2 (`p.1`) | 0 | 12 | 6 | 0 (`0.00%`) | 44 903 | 93 484 / 208 252 / 34 900 | 69.02% | 13m38s / 19m02s | $0.8352 | $0.5935 |
| Conception `L2` Investigations (`c34903a6`, `92dec96d`, `ddd19860`, `8e7b2292`) | `neon-high` (87) | 4 (`p.2`) | 0 | 87 | 267 | 0 (`0.00%`) | 305 931 | 1 102 454 / 14 740 675 / 129 683 | 93.04% | 5m00s–9m30s | $7.4636 | $42.0109 |
| Bridge `gravity-workflow` (`7` fils : `ef7f9b9c`, `9c84eb76`, `0d0d619c`, `b8e74ab9`, `0f3a9e2b`, `c0b0da44`, `350beef0`) | `hydrogen-tiered-high` (306) | 7 (`p.1`) | 7 | 306 | 803 | 5 (`0.62%`) | 405 004 | 3 481 631 / 53 141 514 / 547 268 | 93.85% | 11m31s–50m15s | $13.3126 | $75.7267 |
| Bridge `gravity` (`9` fils : `e285cb24`, `ce0ea2c1`, `accad16b`, `3f908201`, `0afdf37b`, `a13f539a`, `c01381db`, `e79de6e6`, `2caa2c7c`) | `hydrogen-tiered-high` (235) | 9 (`p.1`) | 9 | 235 | 654 | 4 (`0.61%`) | 266 222 | 1 898 247 / 27 824 804 / 384 462 | 93.61% | 2m01s–10m34s | $7.8177 | $39.6503 |
| Bridge `gravity-metrics` (`4` fils : `aa62eef5`, `60d26a00`, `260a1da7`, `89da745a`) | `hydrogen-tiered-high` (145) | 4 (`p.1`) | 4 | 145 | 349 | 2 (`0.57%`) | 508 305 | 1 103 527 / 20 987 448 / 255 912 | 95.00% | 3m03s–22m18s | $5.1487 | $29.9071 |
| Bridge `gravity-architect` (`5` fils : `53895757`, `0f4e6737`, `54da1573`, `2048e0cf`, `94331ca5`) | `hydrogen-tiered-high` (110) | 5 (`p.1`) | 5 | 110 | 272 | 2 (`0.74%`) | 283 790 | 1 217 658 / 10 815 358 / 216 509 | 89.88% | 1m59s–11m06s | $4.2615 | $15.4119 |
| Bridge `gravity-bridge` (`4` fils : `e19f6bf5`, `15daa41a`, `34a59a22`, `c1ceba48`) | `hydrogen-tiered-high` (78) | 4 (`p.1`) | 4 | 78 | 170 | 0 (`0.00%`) | 122 138 | 587 638 / 4 902 529 / 84 576 | 89.30% | 1m43s–5m37s | $1.8835 | $6.9861 |
| **TOTAL (`gravity-studio-gravity-architect`)** | `hydrogen-tiered-high` (874), `hydrogen-xhigh` (314), `neon-high` (157), `neon-xhigh` (147) | **36** (`p.2`, `0` crash) | **58** | **1 492** | **3 642** | **17 (`0.47%`)** | **522 667** | **24 207 770 / 259 907 400 / 2 423 395** | **91.48%** | **7h14m35s (`1.80x`)** | **$92.2185** | **$457.4132** |

### Répartition & facteurs de coût
- **Part orchestrateur vs exécution :** `gravity-studio` représente **`$59.7946`** (**64.84%**) — dont **`$51.4957`** (**55.84%**) pour la seule racine `9bb1b323` et `$8.2989` (`9.00%`) pour les 6 sous-agents de conception — contre **`$32.4239`** (**35.16%**) pour les `29` Bridges sur `5` dépôts (soit **`$1.1181` en moyenne** par mission Bridge, de `$0.1442` sur `c1ceba48` à `$3.8932` sur `aa62eef5`).
- **Répartition par modèle :** `gemini-4-hydrogen-tiered-high` porte la totalité des 29 Bridges (`874` calls, `$32.4239`, `35.16%`), `gemini-4-hydrogen-xhigh` (`314` calls, `$23.3180`, `25.29%`) et `gemini-4-neon-xhigh` (`147` calls, `$21.9794`, `23.83%`) l'essentiel de la racine, et `gemini-4-neon-high` (`157` calls, `$14.4973`, `15.72%`) les 6 sous-agents de conception plus une tranche de la racine.
- **Bloat contexte (`AUD-03-02`) :** sur `1 492` calls LLM, **`1 073`** dépassent `100k` tokens de contexte, **`933`** dépassent `128k` et **`604`** dépassent `200k` (`maxCtx 522 667` sur `9bb1b323`, `508 305` sur `aa62eef5`, `405 004` sur `ef7f9b9c`). Le cache (`91.48%`, `$457.4132` économisés) amortit la facture mais n'empêche pas le gonflement faute de `/compact` entre phases.
- **Biais de mesures `gravity-metrics` (`AUD-03-01` / `AUD-03-05`) :** l'agrégateur signale `24` doublons (`644` calls, `$23.1977`) en regroupant tous les Bridges d'un même workspace sous un même rôle, et impute `$37.9203` (`41.12%`, `399` calls) à `Vérification & Push` dès le premier retour post-Bridge initial (`18:35Z`) alors que `5` autres phases suivent.

---

## 3. Conformité outils, skills & règles Gravity

| Critère / Garde-fou | Cible(s) | Attendu | Observé (preuves) | Statut |
|---|---|---|---|---|
| Lecture `SKILL.md` / `AGENTS.md` | Racine + `29` Bridges + `6` sous-agents | Charger le skill/règle applicable avant action | La racine et les Bridges lisent les `AGENTS.md`/`SKILL.md` ciblés (les skills `gravity-*` et `caveman` sont injectés selon la phase) ; `25/25` Bridges après `18:54Z` reçoivent le hook `SessionStart` Caveman `lite (auto/evo)`. | `PASS` |
| Posture lecture seule hors atelier | `9bb1b323` (`gravity-studio`) | Zéro `write_file`/`edit_file` dans `../gravity*` depuis la racine | `0` appel `write_file` ou `edit_file` hors `gravity-studio/` sur `1 807` steps de la racine ; commits/pushs `dev`, releases `main` et `--update` exécutés par commande Git/CLI après validation explicite (`AGENTS.md`). | `PASS` |
| Feu vert humain avant `dispatch=true` | `9bb1b323` | Validation explicite avant chaque vague Bridge et release `main` | `29/29` dispatches (et la reprise `thr-010dcc`) sont précédés d'un `ask_question` ou accord explicite (`steps 285, 382, 457, 620, 701, 1104–1129, 1608`), idem pour Release #1 (`step 895`) et Release #2 (`step 1723`). | `PASS` |
| Anti-boucle `depth=1` & `file_refs` | `29` Bridges | `reply_thread(..., close=True, dispatch=False)` + `1..20` `file_refs` | `29/29` respectent `dispatch=false`, terminent en `status=done` et déclenchent `29/29` callbacks ; mais `4/29` réponses ont `file_refs=[]` (`e285cb24`, `c1ceba48`, `0f3a9e2b`, `34a59a22`) et `ce0ea2c1:154` dépasse `20` entrées. | `PARTIAL` |
| Git `dev` / `main` & Releases | `5` dépôts + `29` Bridges | Zéro commit/push/tag par les Bridges ; `dev == main` propre après release | `0` commande `git commit`/`push`/`merge`/`tag` exécutée par les `29` Bridges ; `39` commits et `2` releases (`#1` et `#2`) propres sur les `5` dépôts (`dirty=0`, `dev == main == tag`). `gravity-studio` reste sans Git. | `PASS` |
| Hooks sécurité & validation stricte | Tous | `validate.py`, `agy plugin validate`, tests ; `PreToolUse` sans faux positif | `29/29` Bridges passent `validate.py`, `agy plugin validate` et les tests ; `PreToolUse` bloque `environ` (`9bb1b323:235`) et protège `01-safety-boundaries.md` (`9c84eb76:87`), mais produit 1 faux positif `python -c` lecture seule (`a13f539a:14`). | `PARTIAL` |
| Sous-agents & hygiène outils | Tous (`36` agents) | Zéro crash, taux d'erreur faible, `run_workflow` exercé | `0` crash, taux d'erreur divisé par `8.6×` (`4.07% → 0.47%`, `17/3 642` dont `6` `edit_file` et `4` `file does not exist`) ; mais `0/29` exécution du pipeline `run_workflow` (`Planner`/`Builder`/`Reviewer`). | `PARTIAL` |
| Budgets Hot UTF-8 & SemVer | `gravity-studio` + `5` plugins | Budgets sous plafond + `NO_EDITORIAL_CHANGES` + `5/5` valides | `AGENTS.md` `2 029 <= 2 500 o`, `ECOSYSTEM.md` `4 397 <= 6 000 o`, `IMPACT.md` `2 729 <= 6 000 o`, `projects/*.md` `2 918–3 333 <= 3 500 o` ; `sync_tracking --offline --check` → `NO_EDITORIAL_CHANGES` ; `init_env.py --check` → `5/5` OK, `0` legacy. | `PASS` |

---

## 4. Incidents, frictions UX & tâches effectuées

### 4.1 Livrables & tâches réellement effectuées
1. **`gravity` (`v0.1.0 → v0.3.0`, 11 commits `a84e03c..b7995a4`) :** `ecosystem_install.py` + plan de migration legacy RO, garde-fous D4 `AGENTS.md`, note 6 compaction `SKILL.md`/`rules`, cockpit natif MCP App `gravity_dashboard` (Lots 1A, 1B, 2 : 5 onglets, providers Bridge SQLite & Architect RO), 4 guides `docs/` + `/gravity help` (`--guide`), détecteur de dérive `scripts/audit_ecosystem.py`, drapeau `install.py --strict` (`11/11` parité CLI).
2. **`gravity-architect` (`v0.4.0 → v0.5.1`, 7 commits `011e904..d1dc3c9`) :** garde-fou anti-écriture dépôt produit, Notes 2/7, compaction `SKILL.md`/`rules`, découpage SRP `plugin/core/`, harmonisation `suggestedPrompts` & encarts README, `install.py --strict --no-fix-python`.
3. **`gravity-workflow` (`v0.2.1 → v0.4.0`, 9 commits `ae6c50c..658d8b9`) :** refonte 3 profils (`quick`/`standard`/`deep`), mode `evo`, stockage centralisé, unification `install.py`/`uninstall.py`, templates DRY avec `.agents/rules/01-safety-boundaries.md.tmpl` + règle `06-engineering-principles.md`, `metrics_signals.py`, éclatement `tests/` + `plugin/hooks/policy/`, retrait sidecar transitoire `4789`.
4. **`gravity-bridge` (`v0.2.0 → v0.3.1`, 6 commits `92abac9..bdcd9f7`) :** contrat CLI 11 flags (`--no-fix-python`), compaction `SKILL.md`/`rules`, correctif notification callback même sur réponse ouverte (`close=False`, `6019126`), harmonisation UX/README.
5. **`gravity-metrics` (`v0.4.3 → v0.5.1`, 6 commits `6c93e9b..773f4c6`) :** UI sobre 3 espaces, cycle capture hybride `start`/`stop`/`archive`/`pending`, compaction `rules/AGENTS.md` + D4, harmonisation UX/README, `install.py --strict`.
6. **`gravity-studio` :** `10` specs et `25` handoffs archivés sous `specs/archive/` et `handoffs/archive/` (`1` backlog actif `specs/2026-11-23-backlog-idees-v0.3.md`), `sync_tracking.py` → `NO_EDITORIAL_CHANGES`.

### 4.2 Catalogue des anomalies & frictions (`AUD-03-N`)

1. **`AUD-03-01` — [P1] Faux positifs `duplicate_role_spawns` sur sessions multi-Bridges (`gravity-metrics`)**
   - **Preuve :** `gravity-studio-gravity-architect.json` (`collector.py:2523-2527`) rapporte `24` agents doublons, `644` calls et `$23.1977` (`25.16%` du coût total) en regroupant par `(parent_id, "bridge_handoff", "bridge:<workspace>")` : `bridge:gravity` (`9` → `8` doublons, `$7.03`), `bridge:gravity-workflow` (`7` → `6`, `$10.43`), `bridge:gravity-architect` (`5` → `4`, `$3.16`), `bridge:gravity-bridge` (`4` → `3`, `$1.33`), `bridge:gravity-metrics` (`4` → `3`, `$1.26`).
   - **Symptôme :** Toute session orchestrant plusieurs lots successifs ou parallèles sur un même dépôt reçoit une fausse alerte de gaspillage par spawn dupliqué.
   - **Cause racine :** `dup_groups_map` ne distingue pas les missions Bridge distinctes (`bridge_thread_id` différent / `source == "bridge"`).
   - **État à la date de l'audit :** `Ouvert`.

2. **`AUD-03-02` — [P1] Contexte orchestrateur non compacté (`maxCtx 522 667`, `55.84%` du coût) (`orchestration / gravity-studio`)**
   - **Preuve :** `9bb1b323` atteint `maxCtx = 522 667`, `$51.4957` (`55.84%` du coût total) ; sur l'ensemble de la session, `604` calls LLM dépassent `200k` de contexte (dont `aa62eef5` `maxCtx 508 305`, `ef7f9b9c` `maxCtx 405 004`).
   - **Symptôme :** Coût racine supérieur à la somme des `29` Bridges et `6` sous-agents réunis (`$51.50` vs `$40.72`).
   - **Cause racine :** Programme complet de 6 phases et 2 releases déroulé dans une seule conversation continue sans `/compact` ni rotation de conversation entre paliers *(hérite d'`AUD-01-07`/`AUD-02-04`)*.
   - **État à la date de l'audit :** `Ouvert`.

3. **`AUD-03-03` — [P1] Auto-blocage `PreToolUse` sur template sécurité & faux positif `python -c` lecture seule (`gravity-workflow`)**
   - **Preuve :** `9c84eb76` (`steps 83, 87`) bloqué lors de l'écriture de `plugin/templates/.agents/rules/01-safety-boundaries.md` ; `a13f539a` (`step 14`, `22:39:34Z`) bloqué par `Script python -c ciblant les garde-fous Gravity bloqué` sur un script strictement lecture seule inspectant `AGENTS.md`/`plugin.json` ; `9bb1b323` (`step 235`) bloqué comme prévu sur `environ` dans `run_workflow`.
   - **Symptôme :** Échec de création du template sécurité et blocage d'audits/inspections Python inline pourtant en lecture seule.
   - **Cause racine :** L'auto-protection cible tout chemin se terminant par `01-safety-boundaries.md` (contourné via suffixe `.tmpl`), et `policy/inline_scripts.py` bloque tout `python -c` mentionnant les fichiers/chemins de garde-fous sans distinguer lecture et écriture.
   - **État à la date de l'audit :** `Ouvert` *(contournement `.tmpl` livré en Phase 2, faux positif lecture seule toujours ouvert)*.

4. **`AUD-03-04` — [P1] Attente silencieuse de `18 min` faute de callback sur `reply_thread(close=False)` (`gravity-bridge`)**
   - **Preuve :** `thr-20261123-010dcc` (`9c84eb76`) bloqué répond à `19:47:01Z` sans clôturer le thread (`close=False`) ; `9bb1b323` reste en attente jusqu'à la relance utilisateur `"je vois aucun agents travailler la tu attends quoi ?"` (`step 607`, `20:05:40Z`).
   - **Symptôme :** Silence complet côté orchestrateur lorsqu'un agent Bridge remonte un blocage en cours de mission.
   - **Cause racine :** `gravity-bridge v0.2.0` ne déclenchait le callback *one-shot* que sur clôture (`close=True`).
   - **État à la date de l'audit :** `Clos` *(corrigé en Phase 3 par `6019126` et vérifié en `v0.3.1`)*.

5. **`AUD-03-05` — [P1] Découpage 4 jalons (`milestones`) biaisé sur session multi-vagues (`gravity-metrics`)**
   - **Preuve :** `gravity-studio-gravity-architect.json` (`collector.py:2105-2118`) ventile `$15.1474` (`16.43%`) en `Conception`, `$39.1508` (`42.45%`) en `Production`, mais `$37.9203` (`41.12%`, `399` calls, `112M` tokens) en `Vérification & Push`.
   - **Symptôme :** Dès le premier callback/tour post-Bridge initial (`18:35Z`), tout le reste des appels de la racine (`5` phases suivantes de conception et d'orchestration) est classé en `Vérification & Push`.
   - **Cause racine :** `verif_step` est figé au premier retour/tour post-Bridge sans prendre en compte les vagues suivantes de production.
   - **État à la date de l'audit :** `Ouvert`.

6. **`AUD-03-06` — [P2] Omission de `file_refs` sur `4/29` réponses Bridge & 1 dépassement de plafond (`gravity-bridge` / comportement agents)**
   - **Preuve :** `e285cb24` (`step 183`), `c1ceba48` (`step 30`), `0f3a9e2b` (`step 149`) et `34a59a22` (`step 46`) ont répondu avec `file_refs=[]` (`bridge.db` `refs=0`) ; `ce0ea2c1` (`step 154`) a déclenché `file_refs dépasse le plafond de 20 entrées` avant de corriger au step `155`.
   - **Symptôme :** Traçabilité incomplète des fichiers livrés dans 13.8% des fils Bridge et 1 erreur d'appel MCP évitable.
   - **Cause racine :** `file_refs` reste optionnel sur `reply_thread` et la limite `<= 20` n'est pas rappelée aux agents avant l'appel.
   - **État à la date de l'audit :** `Ouvert`.

7. **`AUD-03-07` — [P2] `0/29` exécution du pipeline `run_workflow` en conditions réelles (`gravity-workflow`)**
   - **Preuve :** Sur `29` Bridges et `36` agents, `sub=0`, `wf=0` sur tous les fils Bridge (`verification_to_build_cost_ratio = 0.0`) : aucun pipeline `Planner → Builder → Reviewer` (`review_pipeline.py`) n'a été déclenché durant le cycle `#03`.
   - **Symptôme :** Les correctifs d'`AUD-02-01`/`AUD-02-02` et les nouveaux profils `v0.3.0`/`v0.4.0` + `metrics_signals.py` sont validés unitairement mais pas encore vérifiés en exécution E2E réelle.
   - **Cause racine :** Handoffs Bridge exécutés directement en session mono-agent (avec validation par scripts) afin de maximiser la vitesse sur 29 lots ciblés.
   - **État à la date de l'audit :** `Ouvert`.

8. **`AUD-03-08` — [P2] Micro-erreurs d'outils résiduelles (`12`) & session masquée en cours de route (`comportement agents / UX`)**
   - **Preuve :** `12` erreurs non bloquantes hors hooks/Bridge : `6` `edit_file` target content not found (`9bb1b323:137,743`, `b8e74ab9:120`, `0f3a9e2b:112,122`, `60d26a00:46`), `4` `file does not exist` (`9bb1b323:231`, `53895757:108`, `e285cb24:29`, `ce0ea2c1:36`), `1` `invalid line range` (`53895757:15`), `1` `cannot kill task DONE` (`aa62eef5:246`). En parallèle, `9bb1b323` avait été ajoutée à `ignored.json` (`2026-11-23T19:37:28Z`) durant la session, masquant son statut `pending` jusqu'à son archivage manuel.
   - **Symptôme :** Bruit mineur (taux global très bas à `0.47%`) et risque d'oubli d'archivage pour une session active masquée trop tôt.
   - **Cause racine :** Éditions sans relecture exacte de la cible et action UI de masquage appliquée à une session encore en cours.
   - **État à la date de l'audit :** `Ouvert`.

9. **`AUD-03-09` — [P2] `gravity-studio` sans dépôt Git & dette monolithique détectée par `audit_ecosystem.py` (`gouvernance`)**
   - **Preuve :** `gravity-studio` ne dispose toujours pas de `.git` (les 5 dépôts produits sont désormais propres à `0/0` `dev == main == tag`) ; `audit_ecosystem.py --strict` signale `2` monolithes critiques `> 1 500 L` (`gravity-metrics/plugin/metrics/collector.py` `2 975 L` et `gravity-bridge/plugin/core/store.py` `2 032 L`) et `9` alertes `> 800 L`.
   - **Symptôme :** Absence d'historique versionné pour l'atelier (`specs/`, `audits/`) et complexité concentrée sur deux fichiers cœur.
   - **Cause racine :** Initialisation Git atelier différée *(hérite d'`AUD-01-10`/`AUD-02-06`)* et dette structurelle à traiter via `/gravity-architect audit` code.
   - **État à la date de l'audit :** `Ouvert`.

---

## 5. Actions priorisées (P1 / P2) & mise à jour de la matrice

| ID | Prio | Anomalie | Cible | Action recommandée | Impact attendu | Statut |
|---|---|---|---|---|---|---|
| `ACT-03-01` | **P1** | `AUD-03-01`, `AUD-03-05` | `gravity-metrics` | Exclure `source == "bridge"` (ou intégrer `bridge_thread_id` à la clé de regroupement `dup_groups_map`) et affiner `_compute_session_milestones` pour les sessions multi-vagues (distinguer phases de production successives et clôture finale). | Supprime les `24` faux positifs (`$23.20`) et fiabilise la répartition par phase. | En attente arbitrage |
| `ACT-03-02` | **P1** | `AUD-03-02` | Gouvernance Studio | Déclencher `/compact` (ou ouvrir une nouvelle conversation par palier Release / toutes les `2–3` vagues) dès `250k` tokens de contexte racine. | Réduit de `30–50%` le coût orchestrateur sur les cycles multi-phases. | En attente arbitrage |
| `ACT-03-03` | **P1** | `AUD-03-03` | `gravity-workflow` | Distinguer les commandes `python -c` strictement lecture seule des écritures/mutations dans `plugin/hooks/policy/inline_scripts.py` (et autoriser l'inspection de `AGENTS.md`/`plugin.json`). | Élimine les faux positifs `PreToolUse` sur les audits et diagnostics inline. | En attente arbitrage |
| `ACT-03-04` | **P2** | `AUD-03-06` | `gravity-bridge` | Rappeler le remplissage de `file_refs` (`1..20` entrées) sur `reply_thread(..., close=True)` (et documenter le plafond `<= 20` dans le contrat court / skill). | Garantit `100%` de traçabilité des fichiers sur les clôtures Bridge. | En attente arbitrage |
| `ACT-03-05` | **P2** | `AUD-03-07` | `gravity-workflow` | Exercer un cycle réel `/gravity-workflow standard` (`run_workflow` `Planner → Builder → Reviewer`) et `metrics_signals.py` lors du prochain chantier pour valider `v0.4.0` en E2E. | Clôt `AUD-02-01`/`AUD-02-02` et mesure le ratio réel de vérification. | En attente arbitrage |
| `ACT-03-06` | **P2** | `AUD-03-09` | Mainteneur / `gravity-architect` | Initialiser Git dans `gravity-studio` et lancer `/gravity-architect audit` code ciblant les `2` monolithes critiques (`collector.py`, `store.py`). | Versionne les specs/audits d'atelier et prépare le découpage SRP des 2 monolithes. | En attente arbitrage |

*Prochaine étape : arbitrage utilisateur sur `ACT-03-01`..`ACT-03-06` avant création de `specs/` ou `handoffs/`, journalisation consolidée dans [`README.md`](README.md).*
