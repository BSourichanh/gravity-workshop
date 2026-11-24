# Audit #02 — Cycle Bridges `v0.2.0`, `/gravity-workflow v0.2.1` & Refonte `gravity-metrics`

- **ID :** `audit-02`
- **Date de l'audit :** `2026-11-23` *(fenêtre incrémentale testée : `2026-11-22T19:20:31Z` → `2026-11-22T23:14:29Z`, soit `20:20` → `00:14` `+01:00`)*
- **Périmètre :** Suite E2E après l'Audit `#01` — conception, 6 délégations `/gravity-bridge` (`v0.2.0` callback *one-shot*), 4 pipelines `/gravity-workflow` (`v0.2.1` `Planner → Builder → Reviewer`), durcissement `gravity-architect` (`v0.4.0`) et cycle complet `gravity-metrics` (`v0.3.0` → `v0.4.3`).
- **Conversations & Labels `gravity-metrics` :**
  1. `audit-02-metrics-v030` (`f0576204-dcbd-4539-a120-f6f73b6983ed`) — Orchestrateur Audit `#01` + refonte `gravity-metrics v0.3.0` & spec `v0.4.0`, incluant Bridge `03c9da3f-ff18-4155-9dd4-454e2a2929ad`
  2. `audit-01-studio` (`f80dab92-df0c-4e78-85a2-f0a8696d8dea`, tranche post-Audit `#01` `steps 420–679`) — Clôture `v0.3.0`, 3 Bridges (`ea2518ad` `metrics v0.4.0`, `b678ec3f` `metrics v0.4.1` + 4 agents `run_workflow`, `4bee343b` `architect v0.4.0` + 3 agents `run_workflow`) et réinstallations locales
  3. `audit-02-metrics-v042-v043` (`0b7a05fc-0386-4d5c-b75a-0b76736738a6`) — Diagnostic E2E + 2 Bridges (`2ee677f2` `metrics v0.4.2` + 4 agents `run_workflow`, `7751ab0c` `metrics v0.4.3` + 3 agents `run_workflow`) + nettoyage `METRICS.md` & Audit `#02`
- **Versions plugins installées vs `dev` :** `gravity@0.1.0`, `gravity-architect@0.4.0`, `gravity-workflow@0.2.1`, `gravity-bridge@0.2.0`, `gravity-metrics@0.4.3` (`agy 1.5.14`, **5/5 alignés avec `dev`**).
- **Verdict global :** `PARTIAL` — **6/6** livrables committés proprement sur `dev`, **4/4** callbacks retour *one-shot* `gravity-bridge v0.2.0` et **4/4** pipelines `/gravity-workflow v0.2.1` exécutés sans aucun crash (`0` crash), mais `planner.md`/`reviewer.md` conservent des outils et chemins de règles obsolètes provoquant **65** erreurs d'outils (`file does not exist`) et 2 doubles passes Reviewer évitables, tandis que les contextes orchestrateur restent non compactés (`maxCtx` jusqu'à `539 189`).

---

## 1. Parcours & timeline E2E

| Heure (UTC) | Conversation / Step | Événement / Action | Statut | Friction / Observation |
|---|---|---|---|---|
| `19:20:31Z` → `20:03:15Z` | `f0576204` (`steps 0–261`) | `/gravity`, `/gravity-metrics /grill-me` → rédaction [`2026-11-22-audit-01-cycle-e2e-gravity.md`](2026-11-22-audit-01-cycle-e2e-gravity.md), arbitrage session unifiée (`v0.3.0`), puis `/plan` UI (`v0.4.0`). Feu vert (`step 244`) → `register_workspace`/`link_workspace` + `send_message(dispatch=True)` vers `gravity-metrics` (`thr-20261122-d53eaa`). | `OK` | Hook `PreInvocation` `gravity-metrics v0.2.0` sur `/gravity-metrics /grill-me` (capturé à tort en `v0.2.0`, résolu par `v0.3.0`). |
| `20:03:14Z` → `20:21:08Z` | `03c9da3f` (`steps 0–210`) | Bridge #4 (`gravity-metrics v0.3.0`, direct sur `dev` sans `run_workflow`). Commit `93c937d`, 40 tests OK, `reply_thread(..., close=True, file_refs=[20])`. | `OK` | 1 tour, 0 erreur (`0.00%`). |
| `20:22:21Z` → `20:38:31Z` | `f80dab92` (`steps 420–505`) | `"fini"` → lecture `thr-20261122-d53eaa`, archivage `v0.3.0`, feu vert `"oui"` (`step 467`) → Bridge #5 `thr-20261122-33151e` vers `gravity-metrics` (`ea2518ad` `v0.4.0`, `9874e80`, `16` `file_refs`, 0 erreur). | `OK` | Cycle court, 0 erreur sur `ea2518ad`. |
| `21:19:01Z` → `21:31:51Z` | `f80dab92` (`steps 529–597`) | `/grill-me` séparation `audits/agents/` vs `audits/code/` → création `audits/{agents,code}`, specs/handoffs, puis double dispatch parallèle `thr-20261122-e35a9b` (`gravity-metrics v0.4.1`) et `thr-20261122-15ef34` (`gravity-architect v0.4.0`). | `OK` | Première exécution parallèle avec `caller_conversation_id` + `notify_caller=True`. |
| `21:31:49Z` → `21:49:31Z` | `b678ec3f` (`v0.4.1`) & `4bee343b` (`v0.4.0`) | Exécution via `/gravity-workflow v0.2.1` (`review_pipeline.py` : `Planner` → `Builder` → `Reviewer`). `4bee343b` passe au tour 1 (`38720c6`, `13` `file_refs`) ; `b678ec3f` échoue passage 1 (bump `0.4.1` manquant) puis `PASS` passage 2 (`68c445f`, `9` `file_refs`). **2 callbacks retour reçus automatiquement dans `f80dab92`** (`steps 602, 609`). | `PARTIAL` | `0` crash sous-agent (`AUD-01-01` résolu), mais `34` erreurs `file does not exist` dans `Planner`/`Reviewer` (`AUD-02-01`/`AUD-02-02`) + 2 passes Reviewer sur `b678ec3f`. |
| `21:51:54Z` → `21:52:55Z` | `f80dab92` (`steps 655–679`) | Réinstallation locale `gravity-architect v0.4.0` + `gravity-metrics v0.4.1`, archivage, `sync_tracking.py --ack-editorial` → `NO_EDITORIAL_CHANGES`. | `OK` | `ECOSYSTEM.md` passe à `4 984 o` (`<= 6 000`) et `IMPACT.md` corrige `agy 1.5.14`. |
| `21:54:18Z` → `23:14:29Z` | `0b7a05fc` (`steps 0–112`) | `/gravity` → `/gravity-metrics` (*passthrough* `v0.4.1` OK) → détection angle mort `run_workflow` + bug P0 callback `bridge.db v0.2.0` + 25 faux positifs `pending`. Dispatch `thr-20261122-3a5661` (`2ee677f2` `v0.4.2`, commit `90e9f50`, `12` `file_refs`, **callback automatique**). Puis test réel découvrant 2 faux positifs résiduels (`0b7a05fc` + `finish`) → dispatch `thr-20261122-e0b2d4` (`7751ab0c` `v0.4.3`, commit `28d56cd`, `9` `file_refs`, **callback automatique**). | `PARTIAL` | `2ee677f2` : `2` passes Reviewer (bump `0.4.2` différé). Sur `2ee677f2` et `7751ab0c`, `32` erreurs `file does not exist` en `Planner`/`Reviewer`. |

### Bilan d'autonomie & trajectoire
- **Autonomie Bridge (`6/6`) :** les 6 conversations Bridge (`03c9da3f`, `ea2518ad`, `b678ec3f`, `4bee343b`, `2ee677f2`, `7751ab0c`) ont chacune livré, validé (`validate.py --strict`, `agy plugin validate`, `unittest`) et commité sur `dev` en **1 seul tour** (`user_inputs = 1`).
- **Callbacks *one-shot* (`4/4`) :** 100 % des fils munis de `notify_caller=true` (`15ef34`, `e35a9b`, `3a5661`, `e0b2d4`) ont réveillé automatiquement l'orchestrateur parent sans aucune relance utilisateur (`$0.00` de surcoût UX).

---

## 2. Coûts, tokens, cache & modèles

*Source : mesures `gravity-metrics v0.4.3` (`cli.py inspect` / `collect_run_metrics`, profil `2026_nov_standard`). Pour `audit-01-studio` (`f80dab92` complète : `16` ag, `578` calls, `$31.7234`), seule la tranche incrémentale post-Audit `#01` (`steps 420–679`, hors `$13.9433` déjà comptés en Audit `#01`) est retenue dans le total du cycle `#02`.*

| Label (`UUID`) | Modèles (calls) | Agents (Prof.) | Inputs | Calls LLM | Outils | Err (%) | Max Ctx | Tokens (In / Cache / Out) | Cache % | Durée (Parall.) | Coût ($) | Éco. Cache ($) |
|---|---|---:|---:|---:|---:|---:|---:|---|---:|---|---:|---:|
| `audit-02-metrics-v030` (`f0576204`) | `hydrogen-tiered-high` (87), `neon-xhigh` (54), `hydrogen-xhigh` (48) | 2 (p.1) | 8 | 189 | 271 | 2 (`0.74%`) | 408 930 | 2 352 791 / 41 609 160 / 294 985 | 94.65% | 1h00m (`1.00x`) | $10.9274 | $71.4443 |
| `audit-01-studio` (`f80dab92` `steps 420–679`) | `hydrogen-tiered-high` (163), `hydrogen-xhigh` (63), `hydrogen-tiered-xhigh` (50), `neon-xhigh` (26) | 11 (p.2) | 16 | 302 | 685 | 29 (`4.23%`) | 539 189 | 5 377 817 / 49 192 728 / 460 898 | 90.15% | 1h30m (`1.74x`) | $17.7801 | $85.4993 |
| `audit-02-metrics-v042-v043` (`0b7a05fc` *à 23:14Z*) | `hydrogen-tiered-high` (129), `hydrogen-xhigh` (61), `neon-xhigh` (52), `hydrogen-tiered-xhigh` (49) | 10 (p.2) | 15 | 291 | 643 | 34 (`5.29%`) | 450 331 | 3 831 309 / 43 312 611 / 438 554 | 91.87% | 1h20m (`1.75x`) | $14.2286 | $74.2857 |
| **TOTAL CYCLE #02** | — | **23** *(0 crash)* | **39** | **782** | **1 599** | **65 (`4.07%`)** | — | **11 561 917 / 134 114 499 / 1 194 437** | **92.06%** | — | **$42.9361** | **$231.2293** |

*(Note : le rapport archivé final `audit-02-metrics-v042-v043` inclut en plus les ultimes appels de clôture et d'archivage de `0b7a05fc`.)*

### Répartition par workspace & facteurs de coût
- **Part orchestrateur vs exécution :** `gravity-studio` pèse **`$25.3426`** (**59.0 %** du cycle : `f0576204` `$6.9627` + `f80dab92` `$9.9876` + `0b7a05fc` `$8.3923`), contre **`$15.2173`** (**35.4 %**) sur `gravity-metrics` (5 chantiers livrés) et **`$2.3763`** (**5.5 %**) sur `gravity-architect` (`v0.4.0`).
- **Coût des 4 pipelines `/gravity-workflow` (`14` agents `Planner`/`Builder`/`Reviewer`) :**
  - `4bee343b` (`architect v0.4.0`, 1 passe) : `$1.6249` (`Planner` `$0.4003`, `Builder` `$0.7016`, `Reviewer` `$0.5230`).
  - `7751ab0c` (`metrics v0.4.3`, 1 passe) : `$1.4083` (`Planner` `$0.4684`, `Builder` `$0.5188`, `Reviewer` `$0.4211`).
  - `b678ec3f` (`metrics v0.4.1`, 2 passes) : `$2.7622` (dont `$0.6771` pour le `Reviewer` passage 1 `FAIL`).
  - `2ee677f2` (`metrics v0.4.2`, 2 passes) : `$3.1612` (dont `$0.7510` pour le `Reviewer` passage 1 `FAIL`).
- **Efficacité cache :** taux global très élevé (**92.06 %**, `$231.23` économisés), mais les `maxCtx` orchestrateur dépassent `400k–539k` faute de `/compact`.

---

## 3. Conformité outils, skills & règles Gravity

| Critère / Garde-fou | Cible(s) | Attendu | Observé (preuves) | Statut |
|---|---|---|---|---|
| Lecture `SKILL.md` / `AGENTS.md` | Tous | Charger le skill avant usage et respecter `AGENTS.md` | `03c9da3f`, `ea2518ad`, `b678ec3f`, `4bee343b`, `2ee677f2`, `7751ab0c` chargent `gravity-bridge` et/ou `gravity-workflow` ; `0b7a05fc` lit `gravity`, `gravity-metrics`, `gravity-bridge`. | `PASS` |
| Posture lecture seule hors atelier | `f0576204`, `f80dab92`, `0b7a05fc` | Zéro modification directe dans `../gravity*` hors réinstallation demandée | `100 %` des écritures orchestrateur ciblent `gravity-studio/` ou `~/.gemini/gravity/metrics/` après accord explicite ; arbres `../gravity*` modifiés uniquement par Bridge sur `dev`. | `PASS` |
| Feu vert humain avant `dispatch=true` | `f0576204`, `f80dab92`, `0b7a05fc` | Validation explicite avant chaque envoi Bridge | 6/6 dispatches approuvés en amont (`f0576204:244`, `f80dab92:467/596`, `0b7a05fc` `"vazi"` / `"oui"`). | `PASS` |
| Anti-boucle `depth=1` & `file_refs` | 6 agents Bridge | `reply_thread(..., close=True, dispatch=False)` + `file_refs` complets | `6/6` threads clôturés en `dispatch=False` avec `file_refs` peuplés (`20`, `16`, `9`, `13`, `12`, `9`) ; `4/4` callbacks `v0.2.0` délivrés automatiquement. | `PASS` |
| Git `dev` sans `merge`/`tag`/`push` | `gravity-metrics`, `gravity-architect` | Commits propres sur `dev`, zéro `merge`/`tag`/`push` | 6/6 commits sur `dev` (`93c937d`, `9874e80`, `68c445f`, `38720c6`, `90e9f50`, `28d56cd`), arbres propres. | `PASS` |
| Hooks sécurité & validation stricte | Tous | `validate.py --strict`, `agy plugin validate`, `unittest` | `6/6` chantiers passent les 3 validations avec `0` erreur (jusqu'à `54/54` tests sur `gravity-metrics v0.4.3`). | `PASS` |
| Sous-agents & hygiène outils | `Planner` / `Reviewer` (`gravity-workflow`) | Zéro erreur systématique d'outils ou de règles | `0` crash (`AUD-01-01` résolu), mais **`60+` erreurs `file does not exist`** (`grep_search`/`list_dir` absents, `.agents/rules/01-*` et `05-*` manquants) dans les 8 `Planner`/`Reviewer`. | `PARTIAL` |
| Budgets Hot UTF-8 & SemVer | `gravity-studio` + `sync_tracking.py` | `ECOSYSTEM.md <= 6 000`, `projects/*.md <= 3 500`, SemVer CLI | `ECOSYSTEM.md` `5 099 <= 6 000` o, `projects/*.md` `<= 3 421` o, `IMPACT.md` affiche `agy 1.5.14 local (en avance)` sans faux positif. | `PASS` |

---

## 4. Incidents, frictions UX & tâches effectuées

### 4.1 Livrables & tâches réellement effectuées
1. **`gravity-metrics` sur `dev` :**
   - `v0.3.0` (`93c937d`, `03c9da3f`) : arbre unifié Bridge + `bridge.db` RO, `by_workspace`, archivage immuable, `pending`, *passthrough* `PreInvocation`.
   - `v0.4.0` (`9874e80`, `ea2518ad`) : refonte MCP App 4 onglets, `by_project`, lecteur `audits_reader` + comparateur A vs B.
   - `v0.4.1` (`68c445f`, `b678ec3f`) : scoping strict `audits/agents/` (exclusion `audits/code/`), libellé `Audits Agents`.
   - `v0.4.2` (`90e9f50`, `2ee677f2`) : découverte enfants `run_workflow`, fix P0 callback `bridge.db v0.2.0`, filtrage strict `pending` (`34 → 8`).
   - `v0.4.3` (`28d56cd`, `7751ab0c`) : précision `discover_workflow_children()` (source 2/3) et `clean_termination` sur outil `finish` (`54/54` tests OK), **réinstallé localement**.
2. **`gravity-architect` sur `dev` (`v0.4.0`, `38720c6`, `4bee343b`) :** `audits/code/` + `audits/agents/.gitkeep`, `/gravity-architect audit`, compaction `ECOSYSTEM.md` (`AUD-01-04`), comparaison SemVer CLI (`AUD-01-05`), **réinstallé localement**.
3. **`gravity-studio` :** 5 specs et 5 handoffs archivés, `METRICS.md` assaini (suppression des 3 éclats `v0.2.0` -> sessions unifiées `audit-01-studio` + `audit-02-metrics-*`), `sync_tracking.py` → `NO_EDITORIAL_CHANGES`.

### 4.2 Catalogue des anomalies & frictions (`AUD-02-N`)

1. **`AUD-02-01` — [P1] Outils legacy `grep_search` / `find_by_name` / `list_dir` inopérants dans `planner.md` et `reviewer.md` (`gravity-workflow`)**
   - **Preuve :** `planner.md` lignes 10–16 et `reviewer.md` lignes 11–16 déclarent `grep_search`, `find_by_name`, `list_dir` qui ne résolvent pas en `run_workflow` → les agents n'ont que `read_file` et provoquent **`60+` erreurs `file does not exist`** par essais spéculatifs (`e4e4888c`: 9, `6b1da493`: 8, `330f9f4a`: 12, `6f258e20`: 12, `7377508e`: 5, `4ceae40d`: 4, `5e77e765`: 3, `8ddb932f`: 3), ex. `tests/test_installer.py` (17×), `tests/test_hook.py` (22×), `tests/test_bridge.py` (14×).
   - **Cause racine :** Les fiches `planner.md` / `reviewer.md` listent d'anciens noms d'outils Antigravity au lieu de `run_command` (en lecture seule ou outillage natif vérifié), contraignant les agents à deviner des chemins.
   - **État :** `Ouvert`.

2. **`AUD-02-02` — [P1] Références codées en dur vers `.agents/rules/01-safety-boundaries.md` et `05-git-versioning.md` (`gravity-workflow`)**
   - **Preuve :** `planner.md` lignes 24 & 30 et `reviewer.md` lignes 29 & 32 imposent la lecture/vérification de `.agents/rules/01-safety-boundaries.md` et `05-git-versioning.md`, absents des dépôts compagnons (`25+` `read_file` en échec dans les logs). De plus, la règle 3 de `planner.md` interdit au `planner` de planifier la montée de version pour le `builder`, provoquant **2 rejets `FAIL` au passage 1** sur `b678ec3f` (`Reviewer 6b1da493`, `$0.6771`) et `2ee677f2` (`Reviewer 6f258e20`, `$0.7510` -> ~`$1.43` de double passe Reviewer).
   - **Cause racine :** `planner.md`/`reviewer.md` supposent des fichiers de règles propres à `gravity-workflow` dans chaque dépôt cible et séparent la responsabilité du bump de version de façon contradictoire avec les handoffs autonomes demandant au pipeline de livrer le bump complet.
   - **État :** `Ouvert`.

3. **`AUD-02-03` — [P0] Cinq défauts découverts et corrigés en cascade sur `gravity-metrics` (`v0.4.2` / `v0.4.3`)**
   - **Preuve :** (1) 7 agents `run_workflow` manquants (`$4.39`), (2) bug P0 `bridge.db v0.2.0` classant `f80dab92` comme enfant Bridge à cause des jobs `direction='callback'`, (3) `34` faux positifs `pending` (`"gravity"` en texte libre + orphelins), (4) adoption de logs inspectés via `read_file`/`run_command` dans `0b7a05fc`, (5) faux statut `INTERRUPTED` sur tous les agents `run_workflow` terminant par `finish`.
   - **Cause racine :** Évolutions rapides de `gravity-bridge v0.2.0` (`direction='callback'`) et `run_workflow` non encore couvertes par des tests sur données réelles.
   - **État :** `Clos` (`90e9f50` `v0.4.2`, `28d56cd` `v0.4.3`, réinstallé localement).

4. **`AUD-02-04` — [P1] Contextes orchestrateur > 400k sans `/compact` (`orchestration / gravity-studio`)**
   - **Preuve :** `f80dab92` `maxCtx = 539 189`, `0b7a05fc` `maxCtx = 450 331`, `f0576204` `maxCtx = 408 930` (`59.0 %` du coût total sur l'orchestrateur).
   - **Cause racine :** Enchaînement de plusieurs cycles complets conception/Bridge/audit dans une même conversation sans `/compact` ni découpage.
   - **État :** `Ouvert` *(hérite d'`AUD-01-07`)*.

5. **`AUD-02-05` — [P2] Chemin absolu concaténé et éditions concurrentes résiduelles (`comportement agents`)**
   - **Preuve :** `f80dab92` (`steps 420–679`) enregistre 1 erreur `CreateFile d:/.../gravity-architect/d:/.../gravity-architect/` et 2 erreurs `edit_file` (`target content not found`).
   - **Cause racine :** Concaténation chemin relatif/absolu ponctuelle et ré-édition trop rapide.
   - **État :** `Ouvert`.

6. **`AUD-02-06` — [P2] Dépôts en avance sur `main` sans release & `gravity-studio` non versionné sous Git (`gouvernance`)**
   - **Preuve :** `sync_tracking.py` signale `dev > main` sur 4 dépôts (`architect +2`, `workflow +1`, `bridge +1`, `metrics +5`) et `gravity-studio` sans dépôt Git (`AUD-01-10`).
   - **Cause racine :** Enchaînement de développements sur `dev` avant décision humaine de release (`dev → main` + tags).
   - **État :** `Ouvert`.

---

## 5. Actions priorisées (P1 / P2) & mise à jour de la matrice

| ID | Prio | Anomalie | Cible | Action recommandée | Impact attendu | Statut |
|---|---|---|---|---|---|---|
| `ACT-02-01` | **P1** | `AUD-02-01`, `AUD-02-02` | `gravity-workflow` (`v0.2.2`) | (1) Remplacer les outils legacy inopérants de `planner.md`/`reviewer.md` par des capacités disponibles en lecture seule ou cadrer l'exploration ; (2) Supprimer les références codées en dur vers `.agents/rules/01-*`/`05-*` au profit de `AGENTS.md` ; (3) Aligner `planner`/`builder`/`reviewer` sur les bumps de version quand demandés explicitement par un handoff (tout en gardant `commit`/`push`/`tag` au seul orchestrateur). | Supprime ~60 erreurs `file does not exist` et ~`$1.40` de secondes passes Reviewer inutiles. | En attente arbitrage |
| `ACT-02-02` | **P1** | `AUD-02-04` | Gouvernance Studio | Déclencher `/compact` dès `250k` tokens ou après chaque cycle Bridge clos. | Réduit de 30–50 % le coût orchestrateur. | En attente arbitrage |
| `ACT-02-03` | **P2** | `AUD-02-06` | Mainteneur (`4` dépôts + `gravity-studio`) | Planifier les releases `dev → main` + tags (`architect v0.4.0`, `workflow v0.2.2`, `bridge v0.2.0`, `metrics v0.4.3`) et initialiser Git dans `gravity-studio`. | Solde les 15 alertes d'avance `dev` et sécurise l'historique d'atelier. | En attente arbitrage |

*Prochaine étape : arbitrage utilisateur sur `ACT-02-01` (`gravity-workflow v0.2.2`), et mise à jour de [`README.md`](README.md).*
