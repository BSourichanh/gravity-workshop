# Audit #04 — Cycle Userflow v1 (W1+W2), Comportement Agents & Performance Production

- **ID :** `audit-04`
- **Date de l'audit :** `2026-11-24` *(fenêtre mesurée `gravity-metrics` : `2026-11-24T17:02:57Z` → `2026-11-24T21:45:56Z`, `4h42m59s` muraux ; clôture finale racine step `465` à `21:46:21Z`, soit `4h43m24s` ; dont `33m24s` pré-session avant reprise `/grill-me/boost` à `17:36:22Z`)*
- **Périmètre :** Conception & planification (`3` sous-agents `DeepInvestigator` + `/grill-me` 8 décisions + `10` tasks `W1+W2`), Production en 2 vagues parallèles sur les `5` dépôts (`10` Bridges `/gravity-bridge` exécutant **10/10** `/gravity-workflow standard` `review_pipeline.py` en worktree + `Reviewer` indépendant `pro`), Phase 4 Validation (*fail-closed* + dérogation 3 correctifs chirurgicaux + push `origin/dev` + réinstall `--strict` `5/5` + init Git privé `gravity-studio`).
- **Conversations & Labels `gravity-metrics` :**
  1. `architect-gravity-userflow-v1` (`d97e0bc8-5ebf-4133-8c99-c62ec2e7a64a`) — Session unifiée : `1` racine (`gravity-studio`), `3` sous-agents conception (`depth 1–2`), `10` coordinateurs Bridge (`depth 1`), `24` agents `run_workflow` (`3` `Planner`, `10` `Builder`, `11` `Reviewer`) + `1` sous-agent `Independent Reviewer W2` (`5597eebe`) = **`39` agents (`max_depth = 2`, `0` crash)**.
- **Versions plugins installées vs `dev` :** `gravity@0.3.0` (`d15df43`), `gravity-architect@0.5.1` (`f2f9fb2`), `gravity-bridge@0.3.1` (`e394c4b`), `gravity-metrics@0.5.1` (`f3ef8b4`), `gravity-workflow@0.4.0` (`793d510`) — **`5/5` alignés `installed == dev` (`dirty=0`, réinstallés `--strict`)**, `agy 1.5.14`.
- **Verdict global :** `PARTIAL` — Progrès fonctionnel majeur vs `#03` (**10/10** `run_workflow` exécutés avec `Reviewer` `pro` utile ayant bloqué `4` failles sécurité AST + `6` `MAJOR`, **10/10** `file_refs` `11–20`, **0** faux positif `PreToolUse`, **39/39** Caveman injectés, coût total en baisse de `-24.7%` `$92.22 → $69.47`, part racine divisée par `2.7×` `55.84% → 20.95%`), **mais la phase Production n'est PAS optimisée et notre écosystème est la cause principale de sa lenteur** (`173 min` / `61.1%` du wall-clock, `$54.75` / `78.82%` du coût) : `74.8 min` de deadlock `review_pipeline.py` sans watchdog (`99b494d1`), suite `unittest` `gravity-workflow` de `8–11.5 min` exécutée `4–5×` (`~38 min` cumulées, barrière de vague `+19m` en W1), `apply_on_pass=False` imposant une triple exécution des tests, double orchestration Bridge (`$18.92` > `$18.18` des `10` Builders) avec `69.1%` de `read_file` redondants (`1 127 / 1 630`), `100` polls `manage_task(status)` `RUNNING`, `8/10` tasks dépassant `<= 5` fichiers code, et `$20.62` (`29.69%`) de cache froid.

---

## 1. Parcours & timeline E2E

| Heure (UTC) | Conversation / Step | Événement / Action | Statut | Friction / Observation |
|---|---|---|---|---|
| `17:02:57Z` → `17:36:22Z` | `d97e0bc8` (`s0` → `s0`) | Pause / reprise utilisateur `/grill-me` → `/grill-me/boost` (`33m24s`). | `OK` | Temps humain hors écosystème avant relance `/boost`. |
| `17:36:22Z` → `17:58:38Z` | `d97e0bc8` (`s2–s25`) + `3` sous-agents (`500089d0`, `7f9e239c`, `4d7dcd8d`) | Audit multi-dépôts userflow & Layer 0 (`22m16s`, `$5.88`, `64` calls). | `OK` | `3` erreurs sur `4d7dcd8d` (`2` `file_does_not_exist`, `1` `cannot kill task DONE`). |
| `17:58:38Z` → `18:22:02Z` | `d97e0bc8` (`s37–s181`) | `/grill-me` (`8` décisions actées en `8m`), planification, rédaction `10` tasks `W1+W2`, validation utilisateur (`s156`) et dispatch parallèle W1 (`5` Bridges, `23m24s`). | `OK` | Friction UI mineure `s156` (`"je vois pas le button mais lance"` sur `Proceed`). |
| `18:22:02Z` → `19:10:03Z` | **Vague 1 (`5` Bridges parallèles)** | `gravity-bridge` `9c786736` (`12m30s`, `$2.40`), `gravity-metrics` `34f5b605` (`18m02s`, `$3.48`), `gravity` `3adea138` (`24m08s`, `$4.53`), `gravity-architect` `fd59d94f` (`28m58s`, `$6.26`, `1` remédiation `Reviewer`), **`gravity-workflow` `392319c9` (`48m00s`, `$7.35`)**. | `PARTIAL` | **`392319c9` straggler `+19m` sur W1 :** `1` remédiation sécurité (`4` `BLOCKERS` + `1` `MAJOR` `Reviewer`) + `8m22s` re-run `unittest` post-workflow. |
| `19:10:03Z` → `19:13:57Z` | `d97e0bc8` (`s213–s254`) | Commit local `dev` W1 (`5` dépôts) + dispatch parallèle W2 (`5` Bridges, `3m54s`). | `OK` | Transition inter-vague rapide (`0` erreur). |
| `19:13:57Z` → `21:15:00Z` | **Vague 2 (`5` Bridges parallèles)** | `gravity-bridge` `06038555` (`18m34s`, `$3.07`), `gravity-metrics` `37714264` (`21m25s`, `$3.37`), `gravity-architect` `d4242c8d` (`23m54s`, `$4.25`), `gravity` `49d6d414` (`24m55s`, `$4.26`), **`gravity-workflow` `99b494d1` (`2h00m55s`, `$10.08`)**. | `PARTIAL` | **`99b494d1` DEADLOCK `74m48s` (`19:36:38Z` → `20:51:26Z`) :** `Builder` `95037bd4` fini (dont `11m29s` `unittest`), puis blocage `ThreadPoolExecutor`+`asyncio.run()` jusqu'à `"c'est long"` (`s89`), reprise + `Independent Reviewer W2` `5597eebe` (`4 MAJOR` corrigés) + `8m11s` re-run `unittest`. |
| `21:15:00Z` → `21:46:21Z` | `d97e0bc8` (`s273–s465`) | Phase 4 Validation (`31m21s`) : arrêt *fail-closed* (`s298`), dérogation humaine (`s300`) pour 3 correctifs chirurgicaux (`review_pipeline.py` top-level `await` + `patch_apply.py`, `audit_checks.py`, `CHANGELOG.md`), vérifs 5 dépôts (`task-355` `3m49s` + `task-370` `11m59s` dont `7m53s` `gravity-workflow` `unittest`), push `origin/dev`, réinstall `--strict` `5/5`, Git privé `gravity-studio` (`ec8792e`), auto-archivage `gravity-metrics` (`s449`). | `PARTIAL` | `4` dépôts vérifiés en `19–66s` chacun vs `7m53s` (`473s`) pour `gravity-workflow` ; auto-archivage `s449` avant `s465` marque `root` en `Interrompu` dans `gravity-metrics`. |

### Bilan d'autonomie & trajectoire
- **Autonomie Bridge (`9/10` en 1 tour, `1/10` bloqué par deadlock) :** `9` fils Bridge sur `10` ont exécuté `review_pipeline.py`, appliqué le patch sur `dev`, re-validé et clôturé avec `file_refs` en totale autonomie (`user_inputs = 1`). Seul `99b494d1` (W2 `gravity-workflow`) a exigé l'intervention humaine (`s89` `"c'est long"`) après `74m48s` de blocage silencieux dû à une régression W1 dans `review_pipeline.py`.
- **Callbacks & transport Bridge (`10/10`) :** `10/10` jobs `outbound` et `10/10` `callback` `completed (rc=0)` ; latence de mise en file SQLite `queue = 0–2.0s` (`0` goulot transport).
- **Pilotage orchestrateur (`d97e0bc8`) :** `1` pause initiale (`33m24s`), arbitrage `/grill-me` (`8` décisions), `1` feu vert de lancement (`s156`), `1` dérogation *fail-closed* en Phase 4 (`s300`). La part racine tombe à **20.95%** (`$14.5500` vs `$51.4957` / `55.84%` en `#03`).

---

## 2. Coûts, tokens, cache, modèles & anatomie par rôle

*Source : `gravity-metrics v0.5.1` (`reports/architect-gravity-userflow-v1.json`, profil `2026_nov_standard`, `0` ligne malformée, `0` modèle inconnu, `0` crash) + extraction forensique des `39` transcripts.*

### 2.1 Répartition par groupe de rôles

| Groupe de rôles | Agents | Calls LLM | Outils | Err / Sh!0 | Max Ctx | Actif / Durée totale | Coût ($) | Part |
|---|---:|---:|---:|---:|---:|---|---:|---:|
| `root` (`d97e0bc8`, `gravity-studio`) | 1 (`p.0`) | 134 | 284 | 0 / 6 | 526 908 | `83.6m / 283.0m` | $14.5500 | **20.95%** |
| `sub_conception` (`500089d0`, `7f9e239c`, `4d7dcd8d`) | 3 (`p.1–2`) | 64 | 187 | 3 / 2 | 270 353 | `24.8m / 40.4m` | $5.8801 | **8.46%** |
| `bridge_coord` (`10` coordinateurs `gravity-*`) | 10 (`p.1`) | 383 | 857 | 9 / 27 | 378 669 | `99.2m / 341.4m` | $18.9160 | **27.24%** |
| `wf_builder` (`10` `Builder`) | 10 (`p.2`) | 503 | 1 094 | 11 / 26 | 343 113 | `122.5m / 133.1m` | $18.1800 | **26.17%** |
| `wf_reviewer` (`11`) + `sub_reviewer` (`1`) | 12 (`p.2`) | 171 | 560 | 7 / 0 | 336 303 | `45.0m / 46.2m` | $9.6374 | **13.87%** |
| `wf_planner` (`3` — `3adea138`, `34f5b605`, `49d6d414`) | 3 (`p.2`) | 37 | 195 | 6 / 0 | 266 572 | `11.1m / 11.1m` | $2.3040 | **3.31%** |
| **TOTAL (`architect-gravity-userflow-v1`)** | **39** (`p.2`) | **1 292** | **3 183** | **37 (`1.16%`) + 1 inv / 61** | **526 908** | **6h26m (`3.02x` par.) / 4h43m mur.** | **$69.4653** | **100%** |

*Tokens cumulés : `21 434 354` Input · `202 705 549` Cache Read (`90.44%`, `$310.8652` économisés) · `2 024 463` Output · `1 007` calls `>100k`, `882` `>128k`, `484` `>200k`.*

### 2.2 Modèles, latences LLM & ratio `thinking` vs `content`

| Modèle / Rôle | Calls | Avg Out (tok) | Coût / call | Coût total | Part | Latence observée (`avg` / `p50` / `p90` / `max`) |
|---|---:|---:|---:|---:|---:|---|
| `gemini-4-hydrogen-tiered-high` (`Builder`, `Bridge`) | 850 | 1 196 | $0.0361 | $30.7267 | **44.23%** | `Builder` `6.8s / 4s / 15s / 85s` · `Bridge` `6.7s / 4s / 12s / 120s` |
| `gemini-4-hydrogen-tiered-xhigh` (`Reviewer`, `Planner`) | 208 | 2 732 | $0.0574 | $11.9411 | **17.19%** | `Reviewer` `14.1s / 4s / 48s / 142s` · `Planner` `14.2s / 5s / 49s / 75s` |
| `gemini-4-neon-xhigh` (`Root`, `Conception`, `99b494d1`) | 121 | 1 650 | $0.1145 | $13.8548 | **19.94%** | `Root` `12.9s / 7s / 27s / 157s` · `Investigators` `14.7–55.3s` |
| `gemini-4-hydrogen-xhigh` (`Root`, `99b494d1`) | 113 | 2 127 | $0.1145 | $12.9427 | **18.63%** | *(Inclus dans `Root` et reprise `99b494d1`)* |

- **Constat Caveman vs `thinking` :** `39/39` agents ont reçu le hook `SessionStart` Caveman (`39/39` conforme). En conséquence, la prose visible (`content`) est déjà quasi nulle : `wf_reviewer` `100.0%` `thinking` (`0` char visible), `wf_builder` `99.6%`, `sub_conception` `97.0–99.7%`, `wf_planner` `90.1%`, `bridge_coord` `86.5%`, `root` `81.6%`. **Le levier sur les tokens output et la latence par tour n'est plus la prose, mais le tier d'effort (`high` vs `xhigh` : `2.3×` plus d'output et `2.1×` plus lent par call) et la réduction du nombre d'appels.**

### 2.3 Décomposition du cache froid (`$20.62` / `29.69%` du coût total)

Sur `87` appels classés cache froid (`11 376 888` tokens input, `$20.6221`), les `11.98M` tokens d'entrée non cachés identifiés dans les transcripts se ventilent ainsi :
- **Changement de contexte / éviction `< 2m` (`41` calls, `5 855 894` in, `48.9%`) :** réinjections massives dans `root`, `Builder` et `Bridge` après lectures/éditions volumineuses.
- **Expiration TTL idle `>= 4.5m` (`12` calls, `2 423 386` in, `20.2%`) + gap `2–4.5m` (`4` calls, `1 101 004` in, `9.2%`) = `29.4%` :** directement amplifié par l'attente des vagues, les `8–11.5 min` de `unittest` et le deadlock `99b494d1` (`$4.43` / `62.9%` de son coût).
- **Changement de modèle (`8` calls, `1 831 711` in, `15.3%`) :** bascules `neon-xhigh ↔ hydrogen-xhigh` sur `root` (`$7.86` froid, `54.0%` de `root`) et reprise `99b494d1`.
- **Démarrage à froid (`39` agents, `769 343` in, `6.4%`) :** coût incompressible de spawn (`1` premier appel par agent).

---

## 2bis. Anatomie Production & Diagnostic « Notre écosystème ralentit-il trop ? »

**Verdict chiffré : OUI.** La phase Production absorbe **`173 min`** (`61.1%` du wall-clock total, `~83 min` hors deadlock `review_pipeline.py`) et **`$54.7508`** (**`78.82%`** du coût total). En parallèle, le transport **`gravity-bridge` (SQLite/sidecar) est quasi instantané (`0–2.0s` de mise en file, `~1–2s` callback)** : la lenteur provient presque entièrement de **notre orchestration en double couche (`Bridge` + `run_workflow`)**, de **`gravity-workflow`** (deadlock, `apply_on_pass=False`, tests `8–11.5 min`), et du **découpage des `tasks/`**.

### Tableau anatomique des `10` Bridges (`W1` + `W2`)

| Vague & Dépôt (`UUID`) | Durée tot | Coût sous-arbre | `pre` (calls) | Pipeline `run_workflow` (`Planner` → `Builder` → `Reviewer`) | `post` (calls) | Re-reads `read_file` | Fichiers (`tot` / `code`) |
|---|---:|---:|---:|---|---:|---:|---:|
| `W1` `gravity-bridge` (`9c786736`) | `12m30s` | $2.40 | `2m15s` (16c) | `Builder` `5m27s` → `Reviewer` `2m19s` (`PASS`) | `2m01s` (9c) | `72.6%` (`82/113`) | `16` / `5` |
| `W1` `gravity-metrics` (`34f5b605`) | `18m02s` | $3.48 | `2m18s` (19c) | `Planner` `3m16s` → `Builder` `5m51s` → `Reviewer` `3m06s` (`PASS`) | `3m09s` (18c) | `75.3%` (`134/178`) | `13` / `6` |
| `W1` `gravity` (`3adea138`) | `24m08s` | $4.53 | `2m34s` (21c) | `Planner` `3m57s` → `Builder` `11m36s` → `Reviewer` `3m13s` (`PASS`) | `2m11s` (9c) | `71.4%` (`157/220`) | `26` / `7` |
| `W1` `gravity-architect` (`fd59d94f`) | `28m58s` | $6.26 | `5m05s` (19c) | `Builder` `18m09s` + `Reviewer×2` `6m53s` (`FAIL 1 MAJ` → `PASS`) | `2m28s` (13c) | `73.2%` (`120/164`) | `29` / `10` |
| `W1` `gravity-workflow` (`392319c9`) | **`48m00s`** | **$7.35** | `4m19s` (23c) | `Builder` `26m34s` + `Reviewer×2` `9m15s` (`FAIL 4 BLK` → `FAIL 1 MAJ`) | `11m28s` (23c, `8m22s` test) | `75.2%` (`167/222`) | `14` / `6` |
| `W2` `gravity-bridge` (`06038555`) | `18m34s` | $3.07 | `3m12s` (23c) | `Builder` `8m58s` → `Reviewer` `3m44s` (`PASS`) | `2m03s` (9c) | `65.3%` (`64/98`) | `14` / `6` |
| `W2` `gravity-metrics` (`37714264`) | `21m25s` | $3.37 | `3m56s` (26c) | `Builder` `11m28s` → `Reviewer` `3m33s` (`PASS`) | `2m11s` (11c) | `60.2%` (`71/118`) | `11` / `4` |
| `W2` `gravity-architect` (`d4242c8d`) | `23m54s` | $4.25 | `2m58s` (23c) | `Builder` `15m01s` → `Reviewer` `3m38s` (`PASS`) | `1m51s` (13c) | `62.2%` (`92/148`) | `17` / `7` |
| `W2` `gravity` (`49d6d414`) | `24m55s` | $4.26 | `3m08s` (20c) | `Planner` `3m50s` → `Builder` `10m53s` → `Reviewer` `3m43s` (`PASS`) | `2m45s` (18c) | `71.7%` (`134/187`) | `15` / `4` |
| `W2` `gravity-workflow` (`99b494d1`) | **`2h00m55s`** | **$10.08** | `2m40s` (22c) | `Builder` `19m11s` (`11m29s` test) + **DEADLOCK `74m48s`** + `SubRev` `6m45s` (`FAIL 4 MAJ`→`PASS`) | `9m55s` (10c, `8m11s` test) | `58.2%` (`106/182`) | `28` / `9` |

### Les 6 freins quantifiés (Écosystème vs Comportement/Plateforme)

1. **Deadlock `review_pipeline.py` & absence de watchdog (`74m48s` d'attente morte + `~15m` reprise = `~90 min` wall-clock) — Écosystème `gravity-workflow` :** En W1 (`5ea3665`), `review_pipeline.py` a introduit `ThreadPoolExecutor` + `asyncio.run()` dans le runtime déjà asynchrone de `run_workflow`. En W2 (`99b494d1`), après `Builder: done` (`19:36:38Z`), le processus s'est figé `74m48s` sans jamais lancer `Reviewer`, jusqu'à la relance utilisateur `"c'est long"` (`20:51:26Z`). *(Deadlock corrigé en Phase 4 `793d510`, mais aucun watchdog timeout/alerte n'existe encore).*
2. **Suite `unittest` `gravity-workflow` `8–11.5 min` (`~38 min` cumulées, `+25 min` sur le chemin critique) — Écosystème `gravity-workflow` :** `test_install.py` (`17` tests) et `test_uninstall.py` (`14` tests) exécutent `install.main()` sans `--skip-validate`, déclenchant à répétition `validate.py` en sous-processus Windows (`473–689s` par run, soit `7×–14×` plus lent que `gravity` `38.8s`, `gravity-bridge` `33.8s`, `gravity-architect` `46.5s`, `gravity-metrics` `66.2s`). À cause de la barrière de vague, `gravity-workflow` a bloqué toute la W1 pendant **`+19 min`** (`48m00s` vs `28m58s` pour le 2e plus lent) et monopolisé `7m53s` de la Validation finale.
3. **`apply_on_pass=False` par défaut + triple exécution des tests (`~14–20 min` cumulées, `145` calls Bridge post-workflow) — Écosystème `gravity-workflow` / `gravity-bridge` :** `10/10` Bridges lancent `run_workflow` avec `apply_on_pass=None/False`. Même quand `Builder` + `Reviewer` sont verts, chaque coordinateur Bridge dépense `1m51s–11m28s` (`9–23` calls) à réinspecter `.gravity_verified.patch`, l'appliquer sur `dev`, et relancer toute la suite de tests (`unittest` + `validate.py`), puis `root` relance une 3e fois sur les 5 dépôts en Phase 4 (`15m48s` cumulées entre `task-355` et `task-370`).
4. **Double orchestration Bridge (`$18.92`, `99.2m` actives) & `69.1%` de `read_file` redondants (`1 127 / 1 630`) + `3` `Planner` doublons (`11m03s`, `$2.30`) — Écosystème `gravity-bridge` / `gravity-workflow` :** Avant de lancer `run_workflow`, chaque Bridge passe `2m15s–5m05s` (`16–26` calls) à lire la task et le dépôt, puis `Builder` et `Reviewer` relisent les mêmes fichiers (`12–34` fichiers lus par `>= 3` rôles par Bridge). De plus, `3/10` Bridges (`3adea138`, `34f5b605`, `49d6d414`) ont passé `has_plan=False`, déclenchant un `Planner` interne redondant (`11m03s`, `$2.30`) alors que le fichier `tasks/*.md` fournissait déjà plan et ancres.
5. **Pipeline séquentiel + `xhigh` systématique (`Reviewer` `14.1s/call` vs `Builder` `6.8s/call`, `2m19s–6m45s`/pass) — Bilan ROI nuancé :** Sur `12` revues, `Reviewer` a été décisif sur la sécurité et l'intégrité : `4` `BLOCKERS` de contournement AST (`b8c48037`), `1` `MAJOR` parsing (`445c1e09`), `1` `MAJOR` CRLF (`e3a26fcd`) et `4` `MAJOR` docs/références (`5597eebe`). Le modèle `pro` (`xhigh`) est justifié sur le code critique/sécurité, mais excessif sur des lots purement documentaires ou mécaniques (`quick`).
6. **Frictions comportementales, Windows & taille des tasks :**
   - `100` appels `manage_task(status)` retournant `RUNNING` (`48` tours LLM purs gaspillés = `9 625 837` tokens cache + `224 040` in), concentrés chez `Builder` (`23` tours) et `Bridge` (`24` tours), malgré l'interdiction explicite du prompt.
   - `8/10` tasks dépassent le budget `<= 5` fichiers code (`6–10` fichiers code ; `18.3` fichiers modifiés/task en moyenne, `183` fichiers au total sur `10` commits).
   - `33` erreurs PowerShell (`&&` / échappement), `23` `file_does_not_exist` (dont `3×` mauvais chemin `plugins/gravity-workflow/references/05-workflows-and-routing.md` et `6×` `.agents/rules/` absents dans le dépôt source), `5` `StartLine > EndLine`, `1` `invoke_subagent` sans `Role`.

### Projection chiffrée des gains atteignables (cible d'optimisation)

| Indicateur | Observé `#04` (avec deadlock) | Observé `#04` (nominal hors deadlock) | Cible post-optimisation (`ACT-04-01..08`) | Gain visé |
|---|---:|---:|---:|---|
| Durée `1` vague parallèle (`5` dépôts) | `48m` (`W1`) / `121m` (`W2`) | `48m` (`W1`) / `~25–30m` (`W2`) | **`12–16 min`** | **`-65% à -75%`** |
| Durée totale Production (`2` vagues) | `173 min` | `~83 min` | **`25–35 min`** | **`-60% à -70%`** |
| Durée Validation (`5` dépôts) | `31m21s` | `31m21s` | **`5–8 min`** (parallélisée) | **`-75%`** |
| Coût Production (`2` vagues) | `$54.75` | `$~48` | **`$22–$28`** | **`-50% à -55%`** |

---

## 3. Conformité outils, skills & règles Gravity

| Critère / Garde-fou | Cible(s) | Attendu | Observé (preuves) | Statut |
|---|---|---|---|---|
| Lecture `SKILL.md` / `AGENTS.md` & Caveman | `39` agents | Charger les règles ciblées ; hook `SessionStart` Caveman actif | `39/39` agents reçoivent le hook Caveman (`82–100%` `thinking`) ; `Root` + Bridges lisent `tasks/` et `AGENTS.md`. | `PASS` |
| Posture lecture seule hors atelier | `d97e0bc8` (`gravity-studio`) | `0` édition dans `../gravity*` sans dérogation humaine | `0` écriture hors atelier en Conception/Planification/Production ; les `3` correctifs chirurgicaux de Phase 4 sont autorisés par `ask_question` `s300`. | `PASS` |
| Feu vert humain avant `dispatch=true` | `d97e0bc8` | Checkpoint unique Planification + accords de dérogation | Accord explicite obtenu (`s156`) avant dispatch `W1` (`s181`) et dérogation Phase 4 (`s300`). | `PASS` |
| Anti-boucle `depth=1` & `file_refs` | `10` Bridges | `reply_thread(..., close=True, dispatch=False)` + `1..20` `file_refs` | `10/10` en `status=done`, `dispatch=false`, `10/10` callbacks `rc=0` ; **`10/10` `file_refs` entre `11` et `20`** (`0` omission, `0` dépassement `>20`, `AUD-03-06` résolu). | `PASS` |
| Git `dev` / `main` & `gravity-studio` | `5` dépôts + `gravity-studio` | `0` commit/push par les `10` Bridges ; `5/5` dépôts propres sur `dev` ; Git studio | `0` op Git destructive ou commit/push par les Bridges ; `10` commits poussés sur `origin/dev` (`dirty=0`, `0` op sur `main`/tags) ; dépôt Git privé `gravity-studio` initialisé (`ec8792e`). | `PASS` |
| Hooks sécurité & validations strictes | Tous (`39` agents) | `0` faux positif `PreToolUse` ; `5/5` `validate.py`, `agy`, `unittest` | `0` faux positif `PreToolUse` sur `3 183` appels outils (`AUD-03-03` résolu) ; `5/5` dépôts `100% PASS` en clôture et réinstallés `--strict`. | `PASS` |
| Pipeline `run_workflow` & hygiène outils | `10` Bridges + `24` workflow | `0` deadlock, `0` polling `manage_task`, `<= 5` fichiers code/task | `10/10` `run_workflow` exécutés (`0` crash), mais deadlock `74m48s` W2, `100` polls `RUNNING`, `33` erreurs PS, `23` `file_does_not_exist`, `5` `StartLine > EndLine`, `8/10` tasks `> 5` fichiers code. | `PARTIAL` |
| Métriques `gravity-metrics` | `d97e0bc8` (`s449`) | Archive fidèle sans faux positif d'interruption ni doublon biaisé | `AUD-03-01`/`AUD-03-05` corrigés en W2 (`f3ef8b4`), mais `root` marqué `Interrompu` (`$14.55`) par auto-archivage à `s449 < s465`, et `2` remédiations `Reviewer` comptées en `duplicate_spawns` (`$1.86`). | `PARTIAL` |

---

## 4. Incidents, frictions UX & tâches effectuées

### 4.1 Livrables & tâches réellement effectuées
- **`10` commits sur `origin/dev` (`5` dépôts, `183` fichiers modifiés, `+11 217 / -1 929 L`, `dirty=0`, réinstall `--strict` `5/5`) :**
  1. **`gravity`** (`e8ca4a7` W1, `d15df43` W2) : `PreInvocation` `/gravity` 0-token (`--overview`), sonde Windows `winreg`, `export`/`import` bundle portable (`bundle.py`), `audit_ecosystem.py` `INT-01..08` + cross-repo `AGENTS.md`, docs 4 phases.
  2. **`gravity-architect`** (`5d90794` W1, `f2f9fb2` W2) : migration `handoffs/` → `tasks/`, validateur `core/waves.py` (`--check-waves`), `PreInvocation` `/gravity-architect` 0-token, alertes `INT-07`, alignement `SKILL.md` 4 phases.
  3. **`gravity-bridge`** (`9fc7321` W1, `e394c4b` W2) : profil `/gravity-workflow` natif dans `threads.workflow_profile` + directive autonome `sidecar_relay.py`, barrière de vague `batch_id` + verrou dépôt SQLite anti-deadlock.
  4. **`gravity-metrics`** (`96d28f9` W1, `f3ef8b4` W2) : auto-start idempotent `/gravity-architect "<instruction>"`, normalisation NFKD, `cli.py start`, correction `AUD-03-01`/`AUD-03-05` multi-vagues & Bridges.
  5. **`gravity-workflow`** (`5ea3665` W1, `793d510` W2) : tolérance AST lecture seule (`AUD-03-03`), durcissement validateur `INT-01/03/04/06/09`, `patch_apply.py` + fix deadlock `review_pipeline.py`, mini-suite `[manual]` `CASE-13..17` studio.
- **`gravity-studio` :** bascule complète vers `tasks/` (`10` tasks `W1+W2` archivées sous `tasks/archive/`), `specs/` mis à jour et dépôt Git privé initialisé (`ec8792e`).

### 4.2 Catalogue des anomalies & frictions (`AUD-04-N`)

1. **`AUD-04-01` — [P0] Deadlock `74m48s` `review_pipeline.py` & absence de watchdog timeout (`gravity-workflow` / `gravity-bridge`)**
   - **Preuve :** `99b494d1` (`s85–s89`, `19:16:45Z` → `20:51:26Z`), relance manuelle `"c'est long"`.
   - **Symptôme :** Gel silencieux de `task-87` pendant `74m48s` après fin du `Builder` `95037bd4` (`19:36:38Z`), sans lancement du `Reviewer` ni alerte sidecar.
   - **Cause racine :** Introduction en W1 (`5ea3665`) de `ThreadPoolExecutor` + `asyncio.run()` dans `review_pipeline.py` en contexte déjà asynchrone, sans watchdog ni alerte d'inactivité `live_state.json`.
   - **État à la date de l'audit :** `Partiellement clos` *(deadlock corrigé par top-level `await` dans `793d510`, watchdog timeout toujours `Ouvert`)*.

2. **`AUD-04-02` — [P0] Suite `unittest` `gravity-workflow` de `8–11.5 min` créant un goulot barrière de vague (`gravity-workflow`)**
   - **Preuve :** `95037bd4` (`689s`), `392319c9` (`502s`), `99b494d1` (`491s`), `d97e0bc8` `task-370` (`473s` vs `33.8–66.2s` pour les 4 autres dépôts).
   - **Symptôme :** `~38 min` cumulées en tests sur `1` seul dépôt, bloquant toute la vague W1 (`+19m` straggler) et dominant la Validation.
   - **Cause racine :** `tests/test_install.py` (`17` tests) et `tests/test_uninstall.py` (`14` tests) invoquent `install.main()` sans `--skip-validate` (seulement `1` `--skip-validate` dans `test_uninstall.py`), lançant des dizaines de sous-processus `validate.py`.
   - **État à la date de l'audit :** `Ouvert`.

3. **`AUD-04-03` — [P1] Double orchestration Bridge (`$18.92` > Builders `$18.18`), `69.1%` de `read_file` redondants & `3` `Planner` doublons (`gravity-bridge` / `gravity-workflow`)**
   - **Preuve :** `10` Bridges : `99.2m` actives, `383` calls (`16–26` calls `pre`, `9–23` `post`), `1 127` relectures sur `1 630` `read_file` (`69.1%`), et `3` `Planner` (`3adea138`, `34f5b605`, `49d6d414`, `$2.30`, `11m03s`) lancés sur `has_plan=False`.
   - **Symptôme :** Le coordinateur Bridge coûte plus cher que les `10` Builders réunis (`$18.92` vs `$18.18`) et duplique la lecture de la task, du dépôt et des plans déjà présents dans `tasks/*.md`.
   - **Cause racine :** Contrat Bridge sans rôle *thin dispatcher* : le coordinateur inspecte le dépôt avant de déléguer et n'injecte pas systématiquement le plan dans `Args.plan`.
   - **État à la date de l'audit :** `Ouvert`.

4. **`AUD-04-04` — [P1] `apply_on_pass=False` par défaut imposant une triple exécution des suites de tests (`gravity-workflow` / `gravity-bridge`)**
   - **Preuve :** `10/10` appels `run_workflow` ont `apply_on_pass=None/False` ; `post` Bridge = `1m51s–11m28s` (`145` calls), puis Phase 4 `root` relance `task-355` + `task-370` (`15m48s`).
   - **Symptôme :** Chaque lot exécute les tests complets `3×` (`Builder` → `Bridge` → `Root` Validation), multipliant latence et coûts.
   - **Cause racine :** `apply_on_pass=False` oblige le coordinateur Bridge à re-patcher et re-tester après le verdict `PASS` du `Reviewer`, et la Validation finale enchaîne les 5 dépôts séquentiellement.
   - **État à la date de l'audit :** `Ouvert`.

5. **`AUD-04-05` — [P1] `100` polls `manage_task(status)` `RUNNING` (`48` tours purs gaspillés, `9.6M` tokens cache) (`comportement agents` / `gravity-workflow`)**
   - **Preuve :** `manage_task` = `120` appels (`112` `status`, `7` `kill`, `1` `list`), dont `100` retours `Status: RUNNING` et `48` tours LLM purement dédiés au polling (`Builder` `23`, `Bridge` `24`, `Root` `1`, `9 625 837` cache + `224 040` in).
   - **Symptôme :** Tours LLM et latences inutiles pendant que des sous-processus ou workflows tournent en arrière-plan.
   - **Cause racine :** Appels `run_command` sans `NotificationTimeoutSeconds` suffisant ou réflexe du modèle à vérifier `status` avant réveil réactif.
   - **État à la date de l'audit :** `Ouvert`.

6. **`AUD-04-06` — [P1] Dépassement du plafond `<= 5` fichiers code sur `8/10` tasks & cache froid `29.7%` (`gravity-architect` / `gravity-studio`)**
   - **Preuve :** `8/10` commits `W1+W2` modifient `6–10` fichiers code hors tests/docs (`18.3` fichiers/task en moyenne) ; `root` atteint `maxCtx 526 908` (`$7.86` cache froid) ; session totale `$20.62` (`29.69%`) de cache froid (`29.4%` par expiration TTL `>=2–4.5m`).
   - **Symptôme :** Tâches trop larges allongeant `Builder` (`11m–26m` sur les gros lots) et favorisant l'expiration du cache prompt entre phases.
   - **Cause racine :** Découpage non bloquant dans `waves.py` (absence de garde stricte `<= 5` fichiers code) et absence de `/compact` racine entre Conception, W1 et W2.
   - **État à la date de l'audit :** `Ouvert`.

7. **`AUD-04-07` — [P2] `Reviewer` `xhigh` systématique (`14.1s/call`, `100%` `thinking`, `2.3–6.8m`) même sur lots docs/simples (`gravity-workflow` / `gravity-architect`)**
   - **Preuve :** `12` revues (`$9.64`, `45.0m` actives, `2 732` output tok/call dont `100%` `thinking`) ; très rentable sur sécurité (`4` `BLOCKERS` `b8c48037`, `6` `MAJOR`), surdimensionné sur lots docs/UX simples.
   - **Symptôme :** Surcoût et allongement systématique sur les dépôts à faible risque.
   - **Cause racine :** `workflow_profile: standard` appliqué uniformément aux `10` tasks sans routage différencié par risque.
   - **État à la date de l'audit :** `Ouvert`.

8. **`AUD-04-08` — [P2] Frictions Windows, chemins de référence erronés & `StartLine > EndLine` (`comportement agents` / `gravity-workflow`)**
   - **Preuve :** `33` erreurs PowerShell (`&&`/quoting sur `61` `shell!=0`), `23` `file_does_not_exist` (dont `3×` chemin erroné `plugins/gravity-workflow/references/05-workflows-and-routing.md` et `6×` `.agents/rules/` absents du dépôt source), `5` `StartLine > EndLine` (`63e412ab`, `19fa2a8c`, `3adea138`, `e298050f`, `70c343c1`), `1` `invoke_subagent` sans `Role` (`99b494d1:129`).
   - **Symptôme :** `62` micro-erreurs évitables consommant des tours de correction.
   - **Cause racine :** Chemin `references/` erroné dans un prompt/contrat, modèles générant `&&` sous PowerShell Windows et passant la taille de fenêtre à `EndLine`.
   - **État à la date de l'audit :** `Ouvert`.

9. **`AUD-04-09` — [P2] Faux positif `Interrompu` sur auto-archivage `root` & `duplicate_spawns` sur remédiation `Reviewer` (`gravity-metrics`)**
   - **Preuve :** `architect-gravity-userflow-v1.json` classe `root` (`d97e0bc8`, `$14.55`) comme `Interrompu` (`total_steps: 460` vs `468` réels car archivé à `s449` avant `s465`) et signale `2` doublons `Reviewer` (`$1.8570`, `392319c9` + `fd59d94f`) correspondant à des re-revues légitimes après verdict `FAIL`.
   - **Symptôme :** Fausses alertes de gaspillage dans l'UI `gravity-metrics`.
   - **Cause racine :** `cli.py archive` exécuté depuis la session active capture avant les derniers steps de clôture, et `dup_groups_map` ne filtre pas les seconds passages de `Reviewer` post-`FAIL`.
   - **État à la date de l'audit :** `Ouvert`.

---

## 5. Actions d'optimisation priorisées (P0 / P1 / P2) & mise à jour de la matrice

| ID | Prio | Anomalie | Cible | Action recommandée | Gain estimé (temps / $) | Statut |
|---|---|---|---|---|---|---|
| `ACT-04-01` | **P0** | `AUD-04-02` | `gravity-workflow` | Passer `--skip-validate` (ou mocker `run_plugin_validation`/`run_fix_python_cmd`) dans les cas répétitifs de `test_install.py`/`test_uninstall.py` en conservant `1–2` tests E2E complets non mockés. | Tests `480s → <45s` (`-25m` chemin critique) | En attente arbitrage |
| `ACT-04-02` | **P0** | `AUD-04-01` | `gravity-workflow` / `gravity-bridge` | Ajouter un watchdog/timeout dur par étape dans `review_pipeline.py` et une alerte sidecar Bridge en cas d'absence de progression `live_state.json` (`> 15 min`). | Zéro deadlock silencieux `> 15m` | En attente arbitrage |
| `ACT-04-03` | **P1** | `AUD-04-04` | `gravity-workflow` / `gravity-bridge` | Activer `apply_on_pass=True` par défaut en mode Bridge autonome, supprimer le re-run complet post-apply si `Builder` vient de passer, et paralléliser les vérifs de Phase 4 sur les `5` dépôts. | `-12 à -18m` chemin critique, `-$4 à -$6` | En attente arbitrage |
| `ACT-04-04` | **P1** | `AUD-04-03` | `gravity-bridge` / `gravity-workflow` | Transformer le coordinateur Bridge en *thin dispatcher* (`<= 3–4` calls, `< 30s`, `0` lecture repo) passant directement le plan de `tasks/*.md` dans `Args.plan` de `run_workflow`. | `-3 à -6m`/Bridge, `-$10 à -$14` | En attente arbitrage |
| `ACT-04-05` | **P1** | `AUD-04-05` | `gravity-workflow` | Imposer `WaitMsBeforeAsync=10000` + `NotificationTimeoutSeconds=120..300` sur les commandes de tests et interdire `manage_task(status)` avant notification. | Supprime `~48` tours (`-3 à -5m`, `-$1.5–$2`) | En attente arbitrage |
| `ACT-04-06` | **P1** | `AUD-04-06` | `gravity-architect` / `gravity-studio` | Appliquer strictement `<= 5` fichiers code dans `waves.py --strict` et déclencher `/compact` racine entre vagues (`> 250k` contexte). | Réduit `maxCtx` et cache froid (`-$5 à -$8`) | En attente arbitrage |
| `ACT-04-07` | **P2** | `AUD-04-07` | `gravity-workflow` / `gravity-architect` | Router par risque dans `tasks/*.md` : `standard` (`Reviewer` `pro`) sur sécurité/hooks/SQLite/core ; `quick` (ou `Reviewer` `high`) sur docs/templates/CLI simples. | `-30% à -40%` temps/coût `Reviewer` | En attente arbitrage |
| `ACT-04-08` | **P2** | `AUD-04-08` | `gravity-workflow` / `gravity-bridge` | Corriger la référence `plugin/skills/gravity-workflow/references/05-workflows-and-routing.md`, rappeler `;` PowerShell (0 `&&`) et `EndLine` absolu dans le contrat court. | Élimine `~50–60` micro-erreurs | En attente arbitrage |
| `ACT-04-09` | **P2** | `AUD-04-09` | `gravity-metrics` | Éviter le statut `Interrompu` lors de l'auto-archivage `root` en fin de session et exclure les secondes passes `Reviewer` post-`FAIL` de `duplicate_role_spawns`. | Métriques waste 100% fidèles | En attente arbitrage |

*Prochaine étape : arbitrage utilisateur sur `ACT-04-01`..`ACT-04-09` avant ouverture d'une spec d'optimisation et mise à jour consolidée dans [`README.md`](README.md).*
