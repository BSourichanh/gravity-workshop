# Audit #05 — Cycle DIP Responsabilités Modules (Swarm Natif, 4 Modules, Linux)

- **ID :** `audit-05`
- **Date de l'audit :** `2026-11-25` *(fenêtre mesurée `gravity-metrics` : `2026-11-25T09:24:34Z` → `2026-11-25T09:49:09Z`, `24m35s` muraux, parallélisme `1.74×` ; fenêtre `custom` `start_step_index=73` excluant `73` steps pré-fenêtre `s0–s72` `09:08:56Z→09:24:34Z` dédiés à une vérif écosystème + correctif autorisé `5bf49e2`, ainsi que `2` appels finaux racine `s233–s235` jusqu'à `09:49:16Z` après auto-archivage `s229`)*
- **Périmètre :** Refonte des frontières et responsabilités entre modules via contrat d'interface neutre DIP `wave_plan_v1` (`gravity-architect` exporteur → `gravity-workflow` consommateur `wave_runner.py` générique → `gravity` alignement dashboard/MCP UI `handoffs/` → `tasks/`), cycle 4 phases exécuté **100 % nativement** (`2` `research` RO + `ask_question` cadrage/planification + `/swarm` natif `3` builders en `git worktree` isolés + `1` `dip-reviewer` à froid + Phase 4 Validation `audit_ecosystem.py --verify-parallel --strict`, commit/push `origin/dev`, réinstall `--strict`, archivage atelier et `gravity-metrics`), sur **Linux** (`agy 1.5.16` via `/snap/bin/agy`, `gravity-bridge` retiré).
- **Conversations & Labels `gravity-metrics` :**
  1. `module-responsibilities-dip` (`b5f1b011-e0cf-45fa-9a37-91eedf399800`) — Session unifiée : `1` racine (`gravity-studio`), `2` sous-agents `research` RO (`2397d714` `Module Boundary Researcher`, `fb55a191` `Anchor and Contract Researcher`), `4` workers `/swarm` (`45cfe79b` `architect-builder`, `e0a70e7b` `workflow-builder`, `31751bcd` `core-builder`, `59bea8f3` `dip-reviewer`) = **`7` agents (`max_depth = 1`, `0` crash)**.
- **Versions plugins installées vs `dev` :** `gravity@0.3.0` (`df0479f`), `gravity-architect@0.5.1` (`38a3cb5`), `gravity-workflow@0.4.0` (`0d32b4f`), `gravity-metrics@0.5.1` (`32c5c65`) — **`4/4` alignés `installed == dev` (`dirty=0`, `ecosystem_install.py --check --strict` PASS `4/4` valides)**, `agy 1.5.16` (`/snap/bin/agy`), `gravity-studio` non versionné Git sur ce poste Linux.
- **Verdict global :** `PARTIAL` — **Bond spectaculaire de vélocité et de coût grâce au `/swarm` 100 % natif sans `gravity-bridge`** : `$5.6657` total (`-91.8%` vs `#04` `$69.47`, `$1.89`/dépôt), `24m35s` E2E dont **`7m06s` de Production+Revue** (`4m12s` builders parallèles + `2m40s` `dip-reviewer` à froid vs `173 min` en `#04`), `maxCtx = 191 798` (`0` appel `>200k` vs `484` en `#04`), cache froid tombé à **`8.18%`** (`$0.4636` vs `29.69%` / `$20.62`), `0` poll `manage_task(status)` `RUNNING` (vs `100` en `#04`), `3/3` tasks respectant strictement `<= 5` fichiers code (`2`, `1`, `4`), `0` crash, `0` faux positif `PreToolUse`, `4/4` dépôts verts et alignés ; **mais `4` défauts P1 et `3` frictions P2 subsistent** : (1) bug off-by-one `start_step_index=73` dans `gravity-metrics` `pre_invocation_metrics.py:446` (chute `milestones` en `2_phases`, `first_prompt=""`, et session fantôme bloquée dans `cli.py pending`), (2) `4/4` workers `/swarm` marqués à tort `INTERRUPTED` (`$2.0366` / `35.95%` du coût) + `dip-reviewer` classé en `build` (`verification=0%`), (3) confinement Snap `/snap/bin/agy` bloquant `agy plugin validate` dans `~/.gemini/gravity/workflow/worktrees/` sur `3/3` builders, (4) entorse mineure à la posture RO (`root` `s186` édite `../gravity*/CHANGELOG.md` directement sans passer par worktree ni dérogation explicite), plus `SessionStart` Caveman non injecté sur `0/4` workers `/swarm` et `6× rg: commande introuvable`.

---

## 1. Parcours & timeline E2E

*Note pré-fenêtre (`s0–s72`, `09:08:56Z → 09:24:34Z`, `23` appels LLM, `139 340` in / `601 324` cache / `15 033` out) :* session initiale de vérification (`audit_ecosystem.py --verify-parallel --strict`) détectant un échec Linux sur `WindowsPath` dans `gravity-architect`, suivi d'un `ask_question` (`s34–s35`) accordant une dérogation RO explicite pour corriger `../gravity-architect/tests/test_init_and_install.py` (`5bf49e2`) et archiver la session `ed3bd5fd`. Cette tranche est exclue de la fenêtre `module-responsibilities-dip`.

| Heure (UTC) | Conversation / Step | Événement / Action | Statut | Friction / Observation |
|---|---|---|---|---|
| `09:24:34Z → 09:30:05Z` | `b5f1b011` (`s72–s95`) + `2397d714` (`Module Boundary Researcher`, `2m36s`, `$0.97`, `12` calls) | **Phase 1 Conception :** `/gravity-architect On va retravailler les responsabilité des modules de gravity`, exploration RO frontières des 4 modules, `2` `ask_question` (`s86` périmètre, `s94` architecture DIP `wave_plan_v1`). | `OK` | `s72` (`USER_INPUT` déclencheur) exclu par `start_step_index=73`. |
| `09:30:05Z → 09:37:48Z` | `b5f1b011` (`s96–s122`) + `fb55a191` (`Anchor and Contract Researcher`, `2m26s`, `$0.84`, `8` calls) | **Phase 2 Planification :** ancres exactes (`fb55a191`), `exit_plan_mode` (`s106`), rédaction spec DIP + `3` tasks W1 (`s109`), `waves.py --check-waves` PASS (`s116`), checkpoint unique `ask_question` (`s120`, choix utilisateur `s122` : `/swarm` natif). | `OK` | `4× rg` introuvable (`exit=127`) + `1× grep` `exit=1` dans `fb55a191`. |
| `09:37:48Z → 09:39:21Z` | `b5f1b011` (`s123–s140`) | **Re-planification Phase 3 (`/swarm`) :** `enter_plan_mode` (`s123`), lecture `swarm_pane/SKILL.md` (`s127`), `exit_plan_mode` (`s130`), spawn parallèle des `3` builders + `plan.json` (`s133–s140`). | `OK` | Bascule `neon-high ↔ hydrogen-high` bien amortie. |
| `09:39:18Z → 09:43:30Z` | **Production parallèle (`3` workers `/swarm`)** : `core-builder` `31751bcd` (`2m38s`, `$0.31`, `16c`), `workflow-builder` `e0a70e7b` (`3m45s`, `$0.55`, `16c`), `architect-builder` `45cfe79b` (`4m12s`, `$0.73`, `24c`) | Implémentation en `git worktree` isolés sous `~/.gemini/gravity/workflow/worktrees/*-w1`, `validate.py --strict` + `unittest` verts sur chaque dépôt, export `.patch`. | `PARTIAL` | `3/3` bloqués sur `agy plugin validate` par confinement Snap (`open ./plugin: permission denied` sur `~/.gemini/...`), `2× rg` introuvable, `0/3` hook `SessionStart` Caveman. |
| `09:43:34Z → 09:46:25Z` | **Revue à froid (`dip-reviewer` `59bea8f3`, `2m40s`, `$0.45`, `11c`)** | Audit croisé `wave_plan_v1` + `tasks/` + patchs/worktrees → verdict `PASS (P0:0, P1:0, P2:0)`. | `PARTIAL` | `3` `file does not exist` (`s5–s7`, noms de tasks devinés avant `read_board`), `1` `SyntaxError` `await` hors fonction (`s54`), `1` `manage_task(list)` (`s46`), `0` hook Caveman. |
| `09:46:29Z → 09:49:16Z` | `b5f1b011` (`s175–s235`) | **Phase 4 Validation & Clôture (`2m47s`) :** `git apply` des 3 patchs + `worktree remove` + `swarm kill` (`s175`), édition directe `3× CHANGELOG.md` (`s186`), `waves.py --export-wave 1` + `audit_ecosystem.py --verify-parallel --strict` PASS (`s192`), commit/push `origin/dev` (`s198`), `ecosystem_install.py --update --strict` + archivage spec/3 tasks (`s202`), `sync_tracking` + MAJ Hot + `--ack-editorial` + `cli.py archive` (`s210–s229`), réponse finale (`s233–s235`). | `PARTIAL` | Entorse RO `s186` (`CHANGELOG.md`), `4/4` workers marqués `INTERRUPTED` après `swarm kill`, `2` derniers appels `s233–s235` hors archive par `cli.py archive` à `s229`. |

### Bilan d'autonomie & trajectoire
- **Exécution `/swarm` 100 % native sans Bridge (`4/4` workers autonomes) :** suppression complète de la double couche `gravity-bridge` (`$18.92` en `#04` → `$0.00`). Les `3` builders ont livré leurs patchs en **`4m12s`** (`2m38s` à `4m12s`) et le `dip-reviewer` à froid a audité les `3` dépôts et vérifié la compatibilité de schéma `wave_plan_v1` en **`2m40s`**, soit **`7m06s`** au total pour Production + Revue (vs `173 min` en `#04`).
- **Pilotage orchestrateur (`b5f1b011`) :** `3` interactions humaines ciblées (`s86` périmètre, `s94` architecture DIP, `s120` feu vert `/swarm` ; `0` intervention pendant Production/Revue/Validation). La part racine reste maîtrisée à **32.15%** (`$1.8217`) avec un `maxCtx` de `153 961` tokens (`0` besoin de `/compact`).

---

## 2. Coûts, tokens, cache, modèles & anatomie par rôle

*Source : `gravity-metrics v0.5.1` (`reports/module-responsibilities-dip.json`, profil `2026_nov_standard` == `2027_standard`, `0` ligne malformée, `0` modèle inconnu, `0` crash) + extraction forensique des `7` transcripts.*

### 2.1 Répartition par agent & rôle

| Agent (`UUID`) | Catégorie (réelle) | Calls LLM | Outils | Err / Sh!0 | Max Ctx | Actif / Durée | Coût ($) | Part |
|---|---|---:|---:|---:|---:|---|---:|---:|
| `root` (`b5f1b011`, `p.0`) | `orchestration` | 39 *(41 `s73–s235`)* | 97 | 0 / 0 | 153 961 | `22.1m / 24.6m` | $1.8217 | **32.15%** |
| `Module Boundary Researcher` (`2397d714`, `p.1`) | `discovery` | 12 | 59 | 0 / 0 | 191 798 | `2.6m / 2.6m` | $0.9688 | **17.10%** |
| `Anchor and Contract Researcher` (`fb55a191`, `p.1`) | `discovery` | 8 | 53 | 0 / 5 | 171 521 | `2.4m / 2.4m` | $0.8387 | **14.80%** |
| `architect-builder` (`45cfe79b`, `p.1`) | `build` | 24 | 74 | 0 / 1 | 156 121 | `4.2m / 4.2m` | $0.7254 | **12.80%** |
| `workflow-builder` (`e0a70e7b`, `p.1`) | `build` | 16 | 35 | 0 / 1 | 112 405 | `3.8m / 3.8m` | $0.5541 | **9.78%** |
| `core-builder` (`31751bcd`, `p.1`) | `build` | 16 | 48 | 0 / 2 | 87 005 | `2.6m / 2.6m` | $0.3111 | **5.49%** |
| `dip-reviewer` (`59bea8f3`, `p.1`) | `build` *(→ `verification`)* | 11 | 49 | 3 / 1 | 171 261 | `2.7m / 2.7m` | $0.4460 | **7.87%** |
| **TOTAL (`module-responsibilities-dip`)** | **7 agents (`p.1`)** | **126** | **415** | **3 (`0.72%`) / 10** (`0` inv) | **191 798** | **40.4m (`1.74×` par.) / 24m35s mur.** | **$5.6657** | **100%** |

*Tokens cumulés : `1 397 613` Input · `11 288 775` Cache Read (`88.98%`, `$20.2178` économisés) · `186 913` Output · `67` calls `>100k`, `37` `>128k`, **`0` call `>200k`**.*

### 2.2 Modèles, latences & ratio `thinking` vs `content` + constat Caveman

| Modèle / Rôle | Calls | Avg Out (tok) | Coût / call | Coût total | Part | Latence par step (`avg` / `p50` / `p90` / `max`) |
|---|---:|---:|---:|---:|---:|---|
| `gemini-4-hydrogen-high` (`root` exécution, `4` workers `/swarm`) | 94 | 1 385 | $0.0322 | $3.0242 | **53.38%** | `core-builder` `5.1s / 5s / 10s / 10s` · `architect-builder` `5.7s / 3s / 9s / 33s` · `dip-reviewer` `9.3s / 4s / 20s / 21s` · `workflow-builder` `9.9s / 6s / 23s / 60s` |
| `gemini-4-neon-high` (`root` plan mode, `2` `research`) | 32 | 1 774 | $0.0825 | $2.6415 | **46.62%** | `Module Boundary` `11.9s / 5s / 9s / 78s` · `Anchor Researcher` `16.9s / 7s / 76s / 76s` · `root` global `21.6s / 7s / 48s / 156s` *(inclut attentes `swarm_wait`)* |

- **Ratio `thinking` vs `content` :** `dip-reviewer` `100.0%` `thinking` (`0` char visible), `Module Boundary Researcher` `97.9%`, `Anchor Researcher` `97.8%`, `architect-builder` `97.6%`, `workflow-builder` `94.3%`, `core-builder` `92.5%`, `root` `74.5%`.
- **Découverte clé Caveman (`SessionStart`) :** le hook `Gravity Caveman · niveau=full` a été injecté sur **`3/3`** (`root` `s1`, `2397d714` `s0`, `fb55a191` `s0`) mais sur **`0/4` workers `/swarm`** (`type_name: "worker"`). Les workers restent néanmoins concis dans leurs échanges `post_message` (`92.5%–100%` `thinking`).

### 2.3 Décomposition du cache froid (`6` calls, `$0.4636` / `8.18%`) & lecture croisée `read_file`

- **Cache froid (`$0.4636`, `302 568` in) :**
  - **`2` expirations sur `root` au réveil `swarm_wait` (`77.2%` du froid, `$0.3577`) :** `s145` (`gap=156.0s`, `115 716` in, `cr=0`) et `s172` (`gap=159.0s`, `122 071` in, `cr=0`). *(À noter aussi `root s109` lors de la bascule `neon-high → hydrogen-high` : `46 847` in / `44 624` cache, `48.8%` hit).*
  - **`4` démarrages à froid workers `/swarm` (`22.8%` du froid, `$0.1059`) :** `~16k` tokens d'entrée initiale par worker (`16 057` à `16 279` in, `cr=0`).
- **Relectures `read_file` :** `196` lectures totales pour `118` chemins uniques, soit **`78` relectures (`39.8%` vs `69.1%` en `#04`)**. Le recouvrement inter-agents provient principalement de la vérification croisée légitime entre les `3` builders et `dip-reviewer` (`io_utils.py`, `architect_provider.py`, `server.py`, `patch_apply.py`, `wave_runner.py`, `waves.py`, `spec` lue par `4/4` workers).

---

## 2bis. Bilan comparatif `#04` (Bridge + `run_workflow`) vs `#05` (`/swarm` natif 4 modules)

| Indicateur | Audit `#04` (`Bridge` + `run_workflow`) | Audit `#05` (`/swarm` natif) | Évolution / Impact |
|---|---:|---:|---|
| **Coût total** | `$69.4653` | **`$5.6657`** | **`-91.8%`** |
| **Coût moyen / dépôt livré** | `$6.95 / task` (`10` lots) | **`$1.89 / dépôt`** (`3` lots) | **`3.7×` moins cher** |
| **Durée Production + Revue** | `173m` (`~83m` hors deadlock) | **`7m06s`** (`4m12s` + `2m40s`) | **`11.7×` plus rapide** *(vs nominal)* |
| **Contexte max (`maxCtx`) / `>200k`** | `526 908` / `484` calls | **`191 798` / `0` call** | **Zéro gonflement `>200k`** |
| **Part du cache froid** | `$20.62` (`29.69%`) | **`$0.46` (`8.18%`)** | **`-21.5 pts`** |
| **Relectures `read_file`** | `69.1%` (`1 127 / 1 630`) | **`39.8%` (`78 / 196`)** | **`-29.3 pts`** |
| **Polls `manage_task(status)` `RUNNING`** | `100` (`48` tours gaspillés) | **`0`** (`1` seul `list` bénin) | **Éliminé** |
| **Respect `<= 5` fichiers code/task** | `2/10` | **`3/3`** (`2`, `1`, `4`) | **`100%` conforme** |
| **Faux positifs `PreToolUse`** | `0` (`3 183` outils) | **`0`** (`415` outils) | **Stable `0`** |

*Nuance méthodologique :* le périmètre `#05` est plus ciblé (`1` vague sur `3` dépôts et `23` fichiers modifiés vs `2` vagues sur `5` dépôts et `183` fichiers en `#04`), mais la suppression de la double couche `gravity-bridge` (`$18.92` de coordination redondante en `#04`) et l'accélération de la suite de tests `gravity-workflow` confirment le gain structurel du modèle `/swarm` natif.

---

## 3. Conformité outils, skills & règles Gravity

| Critère / Garde-fou | Cible(s) | Attendu | Observé (preuves) | Statut |
|---|---|---|---|---|
| Cycle 4 phases & checkpoint unique | `b5f1b011` (`root`) | Conception (`ask_question`) → Planification (`waves.py`) → 1 feu vert → Production → Validation | `ask_question` `s86`, `s94`, `s120` ; `waves.py --check-waves` PASS (`s116`) ; archivage spec + `3` tasks (`s202`). | `PASS` |
| Découpage `tasks/` & budgets Hot | `3` tasks W1 + studio | `<= 5` fichiers code/task ; budgets UTF-8 (`AGENTS<=2500`, `ECOSYSTEM<=6000`, `IMPACT<=6000`, `projects<=3500`) | `3/3` tasks `<= 5` code (`2`, `1`, `4`) ; `AGENTS.md 2 386 o`, `ECOSYSTEM.md 5 098 o`, `IMPACT.md 4 414 o`, `projects/*.md 2 951–3 460 o`. | `PASS` |
| Posture lecture seule hors atelier | `b5f1b011` (`root`) | `0` édition dans `../gravity*` sans worktree ni dérogation humaine | `0` code source modifié depuis la racine (`5bf49e2` autorisé en pré-fenêtre `s34–s35`), **mais** `root` `s186` a édité directement `../gravity*/CHANGELOG.md` (`3` fichiers) sans dérogation ni passage par worktree (`AUD-05-04`). | `PARTIAL` |
| Isolation worktree, Git `dev` & réinstall `--strict` | `3` builders + `root` | Patchs via worktrees, `origin/dev` propre, `0` op `main`/tag, `--check --strict` vert | `3/3` worktrees isolés sous `~/.gemini/gravity/workflow/worktrees/*-w1`, patchs appliqués et worktrees supprimés (`s175`), `3` commits poussés `origin/dev` (`dirty=0`), `ecosystem_install.py --check --strict` `4/4` PASS. | `PASS` |
| Hooks sécurité (`PreToolUse`) & Caveman (`SessionStart`) | `7` agents | `0` FP `PreToolUse` ; hook `SessionStart` Caveman sur chaque agent | `0` FP `PreToolUse` sur `415` outils ; Caveman injecté `3/3` sur `root` + `research`, mais **`0/4` sur workers `/swarm`** (`AUD-05-05`). | `PARTIAL` |
| Validation `agy plugin validate` en worktree Linux | `3` builders | `agy plugin validate ./plugin --strict` vert dans le worktree | `3/3` échecs Snap confinement `/snap/bin/agy` (`open ./plugin: permission denied` sous `~/.gemini/...`, `AUD-05-03`) ; compensé en Phase 4 par `audit_ecosystem.py --verify-parallel --strict` sur `../gravity*`. | `PARTIAL` |
| Métriques `gravity-metrics` | `b5f1b011` + `collector.py` | Fenêtre fidèle (`4_phases`), `clean_termination` exact, `pending` vidé | Bug off-by-one `start_step_index=73` → `milestones=2_phases` + session fantôme `pending` (`AUD-05-01`) + `4/4` faux positifs `INTERRUPTED` sur `/swarm` + `dip-reviewer` classé `build` (`AUD-05-02`). | `FAIL` |

---

## 4. Incidents, frictions UX & tâches effectuées

### 4.1 Livrables & tâches réellement effectuées
- **`3` commits sur `origin/dev` (`23` fichiers modifiés, `+829 / -145 L`, `dirty=0`, réinstall `--strict` `4/4`) :**
  1. **`gravity-architect`** (`38a3cb5`, `11` fichiers, `+376/-30 L`, `2` fichiers code : `plugin/core/io_utils.py`, `plugin/core/waves.py`) : export du contrat neutre `wave_plan_v1` (`core/waves.py --export-wave`), découplage docs/templates Phase 3. *(+ pré-fenêtre `5bf49e2` : isolation mock `os.name` Linux dans `tests/test_init_and_install.py`, `+7/-1 L`).*
  2. **`gravity-workflow`** (`0d32b4f`, `6` fichiers, `+366/-86 L`, `1` fichier code : `plugin/workflows/wave_runner.py`) : consommation générique de `wave_plan_v1` sans couplage studio/regex FR, alignement docs profil `quick`.
  3. **`gravity`** (`df0479f`, `6` fichiers, `+87/-29 L`, `4` fichiers code : `api.py`, `architect_provider.py`, `server.py`, `views_js.py`) : alignement dashboard Core et MCP UI sur `tasks/` avec repli lecture `handoffs/`.
- **`gravity-studio` :** spec + `3` tasks archivées (`specs/archive/2026-11-25-module-responsibilities-dip.md`, `tasks/archive/2026-11-25-w1-*.md`), `ECOSYSTEM.md`, `tasks/_TEMPLATE.md` et `tracking/projects/{gravity,gravity-architect,gravity-workflow}.md` synchronisés (`--ack-editorial`, `atelier_status.py` `0` alerte).

### 4.2 Catalogue des anomalies & frictions (`AUD-05-01` .. `AUD-05-07`)

1. **`AUD-05-01` — [P1] Bug off-by-one `start_step_index=73` en auto-start `/gravity-architect` & session fantôme `pending` (`gravity-metrics`)**
   - **Preuve :** `hooks/pre_invocation_metrics.py:446` (`start_step = next_step_index_in_transcript(tpath)` → `73` alors que `/gravity-architect` est au step `s072`) ; `reports/module-responsibilities-dip.json` (`start_step_index: 73`, `first_prompt: ""`, `user_inputs: 0`, `milestones.mode: "2_phases"`) ; `cli.py pending` liste encore `b5f1b011` (`title: "On va retravailler les responsabilité des module"`).
   - **Symptôme :** Le step déclencheur `/gravity-architect` (`s072`) est exclu de la fenêtre archivée ; la détection `has_architect` échoue (repli `2_phases` sans phase `Conception` ni `Vérification & Push`), et `list_pending_sessions` (`collector.py:3225`) compare `(cid, 72) in {(cid, 73)}` → session archivée réapparaissant indéfiniment dans `À archiver`.
   - **Cause racine :** `next_step_index_in_transcript()` retourne `last_step + 1` avant insertion ou exclut le `USER_INPUT` courant, créant un décalage de `1` step entre la capture auto-démarrée (`73`) et l'ancre naturelle (`72`).
   - **État :** `Ouvert`.

2. **`AUD-05-02` — [P1] Faux positifs `INTERRUPTED` sur `100%` des workers `/swarm` (`4/4`) & `dip-reviewer` classé en `build` (`gravity-metrics`)**
   - **Preuve :** `module-responsibilities-dip.json` : `4/4` workers `/swarm` (`45cfe79b`, `e0a70e7b`, `31751bcd`, `59bea8f3`) ont `clean_termination: false` (`$2.0366` / `35.95%` du coût classé en `interrupted_agents`), alors que tous ont posté `[done] PASS` sur le board et appelé `swarm_wait`. Même motif observé dans `cli.py list` sur `native-prod-opt-v1-swarm` (`14/15` `INTERRUPTED`). De plus, `dip-reviewer` est classé `build`, laissant `verification_to_build_cost_ratio: 0.0`.
   - **Cause racine :** `metrics/collector.py:1654,2121` (`_has_finish_tool_call()` ne reconnaît que `finish`, pas `post_message`/`swarm_wait`, et la terminaison `GENERIC` exige un seul step `GENERIC` précédent, or `post_message` + `swarm_wait` produisent `2` steps `GENERIC` finaux ; les noms de rôle `*reviewer*` en worker swarm ne sont pas mappés sur `verification`).
   - **État :** `Ouvert`.

3. **`AUD-05-03` — [P1] Confinement Snap `/snap/bin/agy` bloquant `agy plugin validate` dans `~/.gemini/gravity/workflow/worktrees/` (`gravity-workflow` / environnement Linux)**
   - **Preuve :** `31751bcd` `s48` (`open ./plugin: permission denied`), `45cfe79b` `s86/s99`, `e0a70e7b` `s44` (`Validating ./plugin ... permission denied` / `is not a directory` sous `$HOME/.gemini/...`).
   - **Symptôme :** Impossible de valider le manifeste via `agy plugin validate` depuis les worktrees isolés créés sous `~/.gemini/gravity/workflow/worktrees/`.
   - **Cause racine :** Sur Ubuntu/Linux, le paquet Snap `agy` n'a pas accès en lecture aux dossiers cachés (`dotdirs`) de `$HOME` tels que `~/.gemini/`.
   - **État :** `Ouvert`.

4. **`AUD-05-04` — [P1] Entorse mineure à la posture RO (`root` `s186` édite `../gravity*/CHANGELOG.md` directement) (`gravity-studio` / `gravity-architect`)**
   - **Preuve :** `b5f1b011` `s186` (`edit_file` sur `../gravity-architect/CHANGELOG.md`, `../gravity-workflow/CHANGELOG.md` et `../gravity/CHANGELOG.md` après application des patchs worktrees à `s175`, sans `ask_question` de dérogation).
   - **Symptôme :** Non-respect strict de la règle `0 édition dans ../gravity* depuis la racine` pendant Phase 4.
   - **Cause racine :** Les `CHANGELOG.md` n'étaient pas listés dans les `target_files` des `3` tasks Vague 1 ni produits par les builders en worktree.
   - **État :** `Ouvert`.

5. **`AUD-05-05` — [P2] Hook `SessionStart` Caveman absent sur `0/4` workers `/swarm` (`plateforme Antigravity` / `gravity-workflow`)**
   - **Preuve :** Présence du message système `[Gravity Caveman · niveau=full]` dans `root` (`s1`) et les `2` sous-agents `research` (`s0`), mais absence totale dans les `4` transcripts `type_name="worker"` (`45cfe79b`, `e0a70e7b`, `31751bcd`, `59bea8f3`).
   - **Symptôme :** Si la plateforme n'injecte pas `SessionStart` sur les workers `/swarm`, leur concision dépend uniquement du modèle et du brief coordinateur.
   - **État :** `Ouvert`.

6. **`AUD-05-06` — [P2] Micro-frictions shell & reviewer (`6× rg` introuvable, `3× file does not exist`, `1× SyntaxError` top-level `await`, `1× manage_task(list)`) (`comportement agents` / `gravity-workflow`)**
   - **Preuve :** `fb55a191` `s11–s14` (`4× rg: commande introuvable`), `e0a70e7b` `s14` (`1×`), `31751bcd` `s15` (`1×`) ; `dip-reviewer` `59bea8f3` `s5–s7` (`3× file does not exist` en devinant les noms de tasks avant résultat `read_board`), `s54` (`SyntaxError: 'await' outside function` en important directement `wave_runner.py`), `s46` (`manage_task(list)` superflu).
   - **Symptôme :** `11` micro-erreurs évitables (`3` `error_steps` + `7` `shell!=0`).
   - **État :** `Ouvert`.

7. **`AUD-05-07` — [P2] Troncature fin de clôture auto-archivage (`s233–s235`) & dépôt Git `gravity-studio` absent sur Linux (`gravity-metrics` / `gravity-studio`)**
   - **Preuve :** `b5f1b011` `s229` exécute `cli.py archive` avant les steps finaux `s233–s235` (`2` appels LLM `root` hors archive) ; `git -C gravity-studio branch` échoue (`ni ceci ni aucun de ses répertoires parents n'est un dépôt git`).
   - **État :** `Ouvert`.

---

## 5. Actions d'optimisation priorisées (P1 / P2) & mise à jour de la matrice

| ID | Prio | Anomalie | Cible | Action recommandée | Gain estimé (temps / $) | Statut |
|---|---|---|---|---|---|---|
| `ACT-05-01` | **P1** | `AUD-05-01` | `gravity-metrics` | Dans `pre_invocation_metrics.py`, ancrer `start_step` sur le `step_index` du `USER_INPUT` courant (`/gravity-architect`) au lieu de `next_step_index_in_transcript` (`+1`), et dédupliquer `list_pending_sessions` quand une archive couvre déjà le `cid` depuis `g_pos` ou `g_pos+1`. | Supprime `100%` des fantômes `pending` et restaure `4_phases` | Clos (`1db621f`) |
| `ACT-05-02` | **P1** | `AUD-05-02` | `gravity-metrics` | Dans `collector.py`, reconnaître `post_message` + `swarm_wait` (avec steps `GENERIC` `[DONE]` consécutifs) comme terminaison propre (`clean_termination=True`) et classer les workers `*reviewer*`/`*audit*` dans `verification`. | Zéro faux positif `INTERRUPTED` `/swarm` + ratio `verif/build` exact | Clos (`gravity-metrics`) |
| `ACT-05-03` | **P1** | `AUD-05-03` | `gravity-workflow` / `gravity-architect` | Rendre la base worktree configurable hors dotdir caché sur Linux (ex. `$XDG_CACHE_HOME` ou `~/gravity-worktrees` / `/tmp/gravity-worktrees` via `GRAVITY_WORKTREE_BASE`) ou copier `plugin/` vers `/tmp` pour `agy plugin validate` quand `/snap/bin/agy` est détecté. | Validation `agy` `100%` verte dès les worktrees builders | Clos (`gravity-workflow`) |
| `ACT-05-04` | **P1** | `AUD-05-04` | `gravity-architect` / `gravity-studio` | Inclure `CHANGELOG.md` dans les livrables des `tasks/` / builders worktree (hors plafond `<= 5` fichiers code) afin de garantir un RO racine `100%` strict en Phase 4. | Conformité RO racine `100%` | Clos (`gravity-architect`) |
| `ACT-05-05` | **P2** | `AUD-05-05` | `gravity-workflow` / `gravity-architect` | Ajouter une consigne Caveman 1 ligne dans le `brief` des workers `/swarm` tant qu'Antigravity n'injecte pas `SessionStart` sur `type_name="worker"`. | Concision garantie même sans hook | Clos (`gravity-workflow` + `gravity-architect`) |
| `ACT-05-06` | **P2** | `AUD-05-06` | `gravity-studio` / `gravity-workflow` | Utiliser `grep -rn` (ou `command -v rg`) sur Linux, passer les chemins exacts des `tasks/*.md` au `reviewer` et rappeler de tester `wave_runner.py` via son harnais AST/module helper (sans `importlib` direct sur top-level `await`). | Élimine `~10` micro-erreurs/session | Clos (`gravity-workflow` + `gravity-architect`) |
| `ACT-05-07` | **P2** | `AUD-05-07` | `gravity-metrics` / `gravity-studio` | Rafraîchir `b5f1b011` (`cli.py archive --force` avec `start_step=72`) après correctif `ACT-05-01`/`ACT-05-02` et vérifier l'initialisation Git locale de `gravity-studio` sur Linux. | Archive `b5f1b011` `100%` complète et atelier versionné | Clos (`b5f1b011` rafraîchi, 0 Git studio) |

*Prochaine étape : arbitrage utilisateur sur `ACT-05-01`..`ACT-05-07` avant ouverture d'un nouveau cycle `/gravity-architect` si correction demandée ; index consolidé dans [`README.md`](README.md).*
