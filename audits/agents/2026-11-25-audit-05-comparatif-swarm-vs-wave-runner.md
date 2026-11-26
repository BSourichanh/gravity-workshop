# Audit #05 — Comparatif Production Native : Swarm Optimisé vs Wave Runner & Audit Agents

- **ID :** `audit-05`
- **Date de l'audit :** `2026-11-25` *(fenêtre couverte : `2026-11-25T16:42:33Z` → `2026-11-25T18:52:03Z`, `2h09m30s` muraux cumulés, dont exécution concurrente des 2 sessions sur `17:23:51Z` → `18:47:43Z`)*
- **Périmètre :** Exécution concurrente de 2 cycles 4 phases Gravity Architect 100 % natifs (`0` Bridge) sur les 4 dépôts actifs (`gravity`, `gravity-architect`, `gravity-workflow`, `gravity-metrics`) :
  1. `swarm-default-orchestration-v1` (`3cf1e7e0-7490-480f-ad55-1e23dbcc9a1f`) — Bascule `swarm` par défaut & CLI `swarm_wave.py` en dogfooding natif **`swarm`** (`11` agents, `max_depth=1`, `0` crash : `1` racine + `2` `research` + `4` Builders Swarm + `4` Reviewers Swarm ; `3` tâches + `1` reprise `w4-cli` sur `gravity-workflow` et `gravity-architect`, tâche `gravity` Core différée).
  2. `gravity-update-v1` (`4de96631-05df-4a6b-9b91-340e89391db1`) — Implémentation `/gravity update`, `sources.json` et `--pull` via **`run_workflow` (`wave_runner.py`)** natif (`15` agents réels sur la conversation complète, `max_depth=1`, `0` crash : `1` racine + `1` `research` + `6` Builders + `7` Reviewers sur `3` vagues : `W1` `4` dépôts + `W2` `gravity` + `W3` fix LF Windows). *Note : archive `gravity-metrics` (`gravity-update-v1.json`) tronquée à `window_start_step=133` (`5` agents, `$3.1239`, `-74.2%` du coût réel — voir `AUD-05-01`).*
- **Conversations & Labels `gravity-metrics` :**
  1. `swarm-default-orchestration-v1` (`3cf1e7e0-7490-480f-ad55-1e23dbcc9a1f`) — Session native `/swarm` (`11` agents, `$7.0370` affiché full / `$7.0036` archivé).
  2. `gravity-update-v1` (`4de96631-05df-4a6b-9b91-340e89391db1`) — Session native `wave_runner.py` (`15` agents, `$12.1074` full / `$3.1239` archivé tronqué).
- **Versions plugins installées vs `dev` :** `gravity@0.3.0` (`06978ee`), `gravity-architect@0.5.1` (`673a582`), `gravity-workflow@0.4.0` (`f0e4f84`), `gravity-metrics@0.5.1` (`f39e33c`) — **`4/4` modules actifs alignés `installed == dev` (`dirty=0`, `gravity-bridge` retiré/archivé)**, `agy 1.5.14` (`v1.5.15` amont), `gravity-studio` `dirty=37` depuis `ec8792e`.
- **Verdict global :** `PARTIAL` — Rupture positive majeure sur la performance Production vs `#04` (`0` Bridge, `0` crash sur `26/26` agents, `0` deadlock, `0` faux positif `PreToolUse` sur `1 086` outils, coût divisé par `~3.5×` par tâche à `$1.76–$2.02/task` vs `$6.95/task` en `#04`, suite `unittest` `gravity-workflow` ramenée de `473–689s` à `59.8–103.7s`, re-reads `read_file` abaissés à `25.8%` en Swarm vs `55.9%` en `wave_runner.py` et `69.1%` en `#04`, `maxCtx <= 300k`), **mais 2 régressions P0 et 5 frictions P1 entachent encore la fiabilité** : amputation silencieuse de `74.2%` du coût (`$8.9835` / `10` agents / `149` steps) dans l'archive `gravity-metrics` de `4de96631` (`AUD-05-01`), perte des 2 nouveaux fichiers non suivis (`swarm_wave.py`, `test_swarm_wave.py`) dans `patch_apply.py::_read_worktree_patch()` provoquant le commit incomplet `880970f` et une reprise `w4-cli` (`AUD-05-02`), tarification `_fallback` sous-évaluée sur `claude-opus-5-5-medium` et `4/4` Reviewers Swarm classés en `build` (`AUD-05-03`), jalons `verification`/`cloture` à `$0` sur `3cf1e7e0` (`AUD-05-04`), absence de hook `SessionStart` Caveman sur `8/8` workers Swarm (`AUD-05-05`), collisions `tasks/` en exécution concurrente (`AUD-05-06`) et `12` erreurs `read_file` des Reviewers `wave_runner.py` (`AUD-05-07`).

---

## 1. Parcours & timeline E2E

*Chronologie unifiée (UTC) des 2 sessions concurrentes et degré d'autonomie observé.*

| Heure (UTC) | Conversation / Step | Événement / Action | Statut | Friction / Observation |
|---|---|---|---|---|
| `16:42:33Z` → `16:52:03Z` | `4de96631` (`s0–s53`) | `/gravity`, questions utilisateur sur la mise à jour, `git pull --ff-only` (`s41`), `ecosystem_install.py --update --tier 3 --strict` (`s48`), redémarrage serveur (`s55` `16:52:04Z`). | `OK` | `10` `user_inputs` préliminaires/cadrage et `2` `file_does_not_exist` (`s10–s11`). |
| `16:52:04Z` → `17:00:45Z` | `4de96631` (`s54–s128`) + `e2ba1f58` | `/gravity-architect "/gravity update"...`, discovery RO `e2ba1f58` (`2m47s`, `$0.86`, `1` err `file_does_not_exist`), `ask_question` (`s73`), spec + `5` tasks `W1+W2`, `--check-waves PASS` (`s115`), feu vert (`s117`). | `OK` | `2` erreurs `file_does_not_exist` supplémentaires sur `root` (`s105`, `s124`). |
| `17:00:45Z` → `17:26:56Z` | `4de96631` **W1 `wave_runner.py`** (`4` dépôts) | `4` Builders (`59ae3255` `architect` `3m30s`, `12be5325` `metrics` `4m39s`, `23972d23` `workflow` `6m47s`, `375c20f8` `gravity` `22m39s` incl. remédiation) + `5` Reviewers (`74eff986`, `985546dd`, `1a4ec73d`, `5601b567` `FAIL 1 MAJOR` duplication helpers → `375c20f8` corrige → `0117b51f` `PASS`). Total W1 : `26m11s`, `4` commits `dev` (`3553dd4`, `624d61c`, `e94d105`, `f39e33c`). | `PARTIAL` | **Anomalie P0 `s133` (`17:26:56Z`) :** réveil `task-131` coïncidant avec l'ancrage `active_captures` à `window_start_step=133` (`AUD-05-01`). `9` erreurs `read_file` cumulées sur les Reviewers W1. |
| `17:23:51Z` → `18:09:58Z` | `3cf1e7e0` (`s0–s109`) + `e126d5a7`, `8b696d3e` | **Session concurrente Swarm :** `/gravity-architect désactiver /run-workflow...`, `4` arbitrages `ask_question` (`s38–s46`, incl. `~35m` temps humain), `2` `research` parallèles (`2m17s`, `$1.13`), collision `tasks/` (`s82` : `7` err `--check-waves` avec `4de96631`), décalage en Vagues `3–4` (`s94–s106`), feu vert `gravity-workflow` + `gravity-architect` (`s108`, tâche `gravity` différée). | `PARTIAL` | Collision `tasks/` inter-sessions (`AUD-05-06`) + `&&` PowerShell `s27` (`AUD-05-08`). |
| `17:27:21Z` → `17:38:19Z` | `4de96631` **W2 `wave_runner.py`** + Phase 4 *fail-closed* | W2 `gravity` docs/validate (`ec82fe9b` `3m57s` + `b837f42a` `3m13s` `PASS` = `7m17s`). `audit_ecosystem.py --verify-parallel --strict` (`s146–s152`) échoue sur `3` tests CRLF Windows (`test_live_and_metrics_actions.py`) + `plugin/mcp/__pycache__` orphelin (`gravity-metrics`). Arrêt *fail-closed* + `ask_question` (`s168` `17:38:01Z`), pause humaine `1h04m` (`17:38:19Z` → `18:42:29Z`). | `OK` | `StartLine 420 > EndLine` sur `b837f42a` (`s42`). Arrêt *fail-closed* exemplaire. |
| `18:22:09Z` → `18:28:42Z` | `3cf1e7e0` **W3 Swarm** (`2` dépôts) | `w3-workflow` (`f0bc4ce3` `2m20s`) + `w3-architect` (`9783b8fa` `2m58s`) sur `hydrogen-medium`, puis revues à froid `w3-rev-workflow` (`e1569e98` `opus-5-5-medium`, `2m26s`, `PASS`, `2` polls + `scratch/w3chk.py`) et `w3-rev-quick` (`0331971a` `3.8-flash-medium`, `2m07s`, `PASS`). Patchs appliqués + commits `dev` (`673a582`, `ceb4cdd`). Total W3 : `6m33s`. | `OK` | `_safe_save_verified_patch` mal appelé à `s132` (`s136` err) ; `0/4` agents avec hook Caveman. |
| `18:28:55Z` → `18:35:58Z` | `3cf1e7e0` **W4 Swarm** (`w4-workflow`) | `w4-workflow` (`d9658605` `4m06s`, crée `swarm_wave.py` + `test_swarm_wave.py` + `10` docs) → `w4-rev-workflow` (`319e356d` `opus-5-5-medium`, `2m08s`, `PASS`). Commit `880970f` à `18:35:50Z`. | `FAIL` | **Incident P0 (`AUD-05-02`) :** `_read_worktree_patch()` omet les `2` fichiers neufs non suivis ; `s195` applique le patch incomplet, détruit le worktree et commite `880970f` sans le code CLI ! Détecté par `git show --stat` (`s201`). |
| `18:36:16Z` → `18:42:52Z` | `3cf1e7e0` **W4bis reprise Swarm (`w4-cli`)** | Re-création complète de `swarm_wave.py` (`428 L`) + `tests/test_swarm_wave.py` (`233 L`) par `w4-cli` (`2cc769e3`, `5m19s`, `$0.43`, `3` `sh!=0`) → revue `w4-rev-cli` (`7d1cc722`, `48s`, `$0.05`, `PASS`) → commit `f0e4f84`. | `OK` | Surcoût/latence de reprise `~6m36s` / `~$0.48` suite à `AUD-05-02`. |
| `18:42:30Z` → `18:52:03Z` | **Clôtures parallèles** (`3cf1e7e0` & `4de96631`) | `3cf1e7e0` (`s245–s278`) : vérifs `gravity-workflow` (`96/96`, `103.7s`), `gravity-architect` (`58/58`, `108.7s`), `audit_ecosystem.py` (`gravity` FAIL pré-W3), `push origin dev`, `ecosystem_install.py --update`, archivage `3` tasks, `cli.py archive` (`s274` `18:47:35Z`). `4de96631` (`s171–s223`) : purge `gravity-metrics/plugin/mcp`, W3 (`edce5e6c` `3m11s` + `d08c3bce` `1m29s` `PASS`), commits `95984ae` + `06978ee`, `audit_ecosystem.py --verify-parallel --strict` `4/4 PASS`, `push` `4/4 origin/dev`, réinstall `4/4 --strict`, `cli.py archive` (`s218` `18:51:54Z`). | `PARTIAL` | `SyntaxError` PowerShell `s262` (`3cf1e7e0`) ; collision `waves.py` `s179` (`4de96631`) ; `1` task `ready` restante + `gravity-studio` `dirty=37` (`AUD-05-09`). |

### Bilan d'autonomie & trajectoire
- **Autonomie Swarm (`3cf1e7e0`, `1` seul prompt utilisateur) :** Tout le cycle 4 phases (conception, 4 arbitrages `ask_question`, 3 tâches + 1 reprise, validation, push et réinstallation) a tourné sur `1` seul `USER_INPUT` initial. Le coordinateur a su détecter l'amputation de `880970f` (`s201`) et relancer `w4-cli` sans intervention humaine.
- **Autonomie `wave_runner.py` (`4de96631`) :** Les `3` vagues (`6` tâches sur `4` dépôts) ont exécuté Builder + Reviewer + remédiation (`375c20f8` sur W1) sans aucune intervention durant la Production (`0` deadlock, `0` poll `manage_task`). Les `10` `USER_INPUT` racine proviennent des questions initiales pré-`/gravity-architect` (`s0–s53`), puis du point *fail-closed* W3 (`s168`).
- **Réduction drastique du polling :** `0` appel `manage_task(status)` sur `4de96631` (`15/15` agents) et `3` seulement sur `3cf1e7e0` (tous dans les 2 Reviewers Opus `e1569e98` et `319e356d`), contre `100` en `#04`.

---

## 2. Coûts, tokens, cache, modèles & réconciliation métriques

*Données issues des transcripts complets via `collector.py::collect_run_metrics(..., full_conversation=True)` comparées aux archives stockées (`$GRAVITY_HOME/metrics/reports/*.json`, profil `2026_nov_standard`).*

| Label (`UUID`) | Modèles (appels) | Agents (Prof.) | Inputs | Calls LLM | Outils | Err / Sh!0 | Max Ctx | Tokens (In / Cache / Out) | Cache % | Durée (Parall.) | Coût ($) | Éco. Cache ($) |
|---|---|---:|---:|---:|---:|---|---:|---|---:|---|---:|---:|
| `swarm-default-orchestration-v1` (`3cf1e7e0`, full `s0–s278`) | `hydrogen-high` (57), `hydrogen-medium` (53), `neon-high` (35), `opus-5-5-medium` (31, `_fallback`), `3.8-flash-medium` (8) | 11 (`p.1`) | 1 | 184 | 409 | `1 (0.24%) / 10` | 213 720 | `2 107 247 / 15 422 868 / 196 032` | 87.98% | `1h23m52s` (`1.32x`) | **$7.0370** *(arch. `$7.0036`; est. Opus `~$8.6–$12.2`)* | $24.0990 |
| `gravity-update-v1` (`4de96631`, full `s0–s239`) | `hydrogen-tiered-high` (113), `hydrogen-tiered-xhigh` (79), `neon-high` (39), `hydrogen-high` (39) | 15 (`p.1`) | 24 *(10 rac.)* | 270 | 677 | `17 (2.51%) / 3` | 300 215 | `3 532 679 / 24 048 656 / 516 606` | 87.19% | `2h09m30s` (`1.53x`) | **$12.1074** *(arch. tronquée `$3.1239`)* | $37.8614 |
| **TOTAL RÉEL (full)** | — | **2 rac. / 26** (`p.1`) | **25** | **454** | **1 086** | **18 (`1.66%`) / 13** | **300 215** | **`5 639 926 / 39 471 524 / 712 638`** | **87.50%** | `2h09m30s` mur. | **$19.1444** *(arch. `$10.1275`)* | **$61.9605** |

### Réconciliation Archive `gravity-metrics` vs Réalité (`AUD-05-01`, `AUD-05-03`, `AUD-05-04`)
- **Amputation de `gravity-update-v1` (`4de96631`) :** l'archive `reports/gravity-update-v1.json` a été enregistrée avec `window_mode="custom"`, `window_start_step=133`, `excluded_before_steps=149`, ne capturant que **`5` agents / `73` calls / `$3.1239`** (`s133–s221`) au lieu des **`15` agents / `249` calls / `$11.4702`** depuis `/gravity-architect` (`s54`) ou **`270` calls / `$12.1074`** sur la conversation complète (écart de **`-$8.9835` / `-74.2%`**).
- **Tarification `_fallback` sur `claude-opus-5-5-medium` (`3cf1e7e0`) :** `31` appels (`162 328` In / `1 371 217` Cache / `13 094` Out) ont été facturés au tarif repli `3.8 Flash` (`$0.2737` affiché, projection 2027 `$0.5474`) faute d'entrée `claude-opus*` dans `pricing_catalog.json`. Au palier réaliste Opus (`$5/$0.50/$25` à `$15/$1.50/$75` par 1M), ces `31` appels coûtent **`~$1.83–$5.48`**, portant le coût total de `3cf1e7e0` à **`~$8.59–$12.24`**.
- **Classification & jalons Swarm (`3cf1e7e0`) :** les `4` Reviewers Swarm (`w3-rev-workflow`, `w3-rev-quick`, `w4-rev-workflow`, `w4-rev-cli`) sont classés en `build` par `pricing.py::classify_agent` (`verification=$0` dans `gravity-metrics`, alors que leur coût réel affiché est `$0.3420` / `39` calls), et les jalons `verification` / `cloture` affichent `$0` car `s257` (`edit_file` sur `AGENTS.md` et `specs/`) précède `s274`.

### Ventilation par rôle & modèle (données réelles corrigées)

| Session | Orchestration (`root`) | Discovery (`research`) | Build (Builders) | Verification (Reviewers) |
|---|---|---|---|---|
| `3cf1e7e0` (Swarm) | `1` ag. · `74` calls · **`$4.2454` (60.3%)** | `2` ag. · `18` calls · `$1.1323` (16.1%) | `4` ag. · `53` calls · `$1.3172` (18.7%) | `4` ag. · `39` calls · `$0.3420` *(affiché, 4.9%)* |
| `4de96631` (`wave_runner`) | `1` ag. · `68` calls · **`$3.3309` (27.5%)** | `1` ag. · `10` calls · `$0.8618` (7.1%) | `6` ag. · `113` calls · `$3.3943` (28.0%) | `7` ag. · `79` calls · **`$4.5204` (37.3%)** |

- **Facteurs cache froid :**
  - `3cf1e7e0` : `cold_start` `11` calls (`154 614` in), `ctx_evict_lt2m` `17` calls (`812 240` in), `model_switch` `2` calls (`315 440` in), `ttl_idle_4m30` `1` call (`146 105` in).
  - `4de96631` : `cold_start` `15` calls (`212 688` in), `model_switch` `5` calls (`341 573` in), `ctx_evict_lt2m` `26` calls (`1 114 758` in), `0` expiration TTL `>=4.5m`.
- **Caveman vs `thinking`/`content` :** `15/15` agents `4de96631` ont reçu `SessionStart` Caveman (`0` char visible sur `7/7` Reviewers `tiered-xhigh` ; `139 940` chars `thinking` cumulés), contre `3/11` sur `3cf1e7e0` (`0/8` workers Swarm, compensé par le brief `[Caveman: full]` ; seul `w3-rev-quick` sur `3.8-flash-medium` produit `1 476` chars visibles pour `1 513` chars `thinking`).

---

## 2bis. Comparatif face-à-face : Swarm Optimisé vs Wave Runner vs Bridge (`#04`)

| Indicateur | Bridge + `run_workflow` (`#04`, `d97e0bc8`) | `wave_runner.py` (`#05`, `4de96631`) | `swarm` Optimisé (`#05`, `3cf1e7e0`) | Écart Swarm vs `wave_runner` / `#04` |
|---|---|---|---|---|
| **Architecture & couches** | `3` couches (`root` → `Bridge` → `wf`) | `2` couches (`root` → `wave_runner`) | `2` couches (`root` → `swarm`) | Suppression totale de l'orchestrateur intermédiaire |
| **Coût total / Coût par tâche** | `$69.47` / **`$6.95/task`** (`10` tasks) | `$12.11` / **`$2.02/task`** (`6` tasks) | `$7.04` *(est. `$8.6–$12.2` Opus)* / **`$1.76–$3.06/task`** (`4` runs) | **`-71% à -75%`** vs `#04` ; proche de `wave_runner` avec Opus |
| **Part orchestrateur `root`** | `20.95%` (`$14.55`) + Bridge `27.24%` (`$18.92`) | `27.51%` (`$3.33`) | `60.33%` (`$4.25`) | `root` Swarm absorbe conception + pilotage worktrees inline |
| **Coût Builders (Production pure)** | `$18.18` (`$1.82/Builder`) | `$3.39` (`$0.57/Builder`) | **`$1.32`** (`$0.33/Builder`, `hydrogen-medium`) | **`-42%` par Builder** vs `wave_runner`, **`-82%`** vs `#04` |
| **Coût Reviewers (Vérification)** | `$9.64` (`$0.80/pass`) | `$4.52` (`$0.65/pass`, `tiered-xhigh`) | `$0.34` affiché *(Opus `31` + Flash `8`)* | `tiered-xhigh` reste cher (`37.3%` de `4de96631`) ; Flash/Opus medium plus rapides (`48s–146s`) |
| **Redondance `read_file`** | `69.1%` (`1 127 / 1 630`) | `55.9%` (`271 / 485`) | **`25.8%`** (`40 / 155`) | **`-30.1 pts`** vs `wave_runner`, **`-43.3 pts`** vs `#04` |
| **Erreurs d'outils (`error_steps`)** | `37` (`1.16%`) | `17` (`2.51%`, dont `12` Reviewers) | **`1`** (`0.24%`) | **`-90%` taux d'erreur** vs `wave_runner` |
| **Polls `manage_task(status)` `RUNNING`** | `100` (`48` tours) | **`0`** | `3` *(Reviewers Opus uniquement)* | Quasi éliminé |
| **Intégrité mécanique patch/worktree** | `10/10` appliqués | **`6/6` sans perte** | `3/4` (`1` perte 2 fichiers neufs `880970f`) | `wave_runner` 100% fiable ; `swarm_wave.py` (`f0e4f84`) corrige ce manque |
| **Suite `unittest` `gravity-workflow`** | `473–689s` (`8–11.5 min`) | **`59.8s`** (`audit_ecosystem`) | **`103.7s`** (`audit_ecosystem`) | **`-80% à -87%`** (`AUD-04-02` clos) |

**Synthèse comparative :** `swarm` gagne nettement sur la sobriété I/O (`25.8%` de re-reads), la flexibilité multi-modèles (`hydrogen-medium` Builders + `opus-5-5-medium`/`flash-medium` Reviewers) et le coût unitaire des Builders (`$0.33`), tandis que `wave_runner.py` garde l'avantage sur le déterminisme mécanique (`0` fichier perdu, `SessionStart` Caveman `15/15`, remédiation Builder automatique). L'introduction du CLI `swarm_wave.py` (`f0e4f84`, avec `git add -N .` intégré) combine les deux forces pour les prochains cycles.

---

## 3. Conformité outils, skills & règles Gravity

| Critère / Garde-fou | Cible(s) | Attendu | Observé (preuves) | Statut |
|---|---|---|---|---|
| Lecture `SKILL.md` / `AGENTS.md` & Caveman | `26` agents (`11` + `15`) | Charger les règles ; hook `SessionStart` Caveman actif | `15/15` en `4de96631`, mais **`3/11` (`0/8` workers Swarm)** en `3cf1e7e0` (`AUD-05-05`), compensé par brief `[Caveman: full]`. | `PARTIAL` |
| Posture lecture seule hors atelier | `3cf1e7e0` & `4de96631` (`root`) | `0` édition dans `../gravity*` depuis la racine | `0` `write_file`/`edit_file` dans `../gravity*` depuis les 2 racines ; `1` écriture `scratch/archive_tasks.py` (`3cf1e7e0:268`). | `PASS` |
| Checkpoints humains & gouvernance | `3cf1e7e0` & `4de96631` | `ask_question` cadrage/feu vert ; arrêt *fail-closed* | `5` `ask_question` (`3cf1e7e0`), `3` `ask_question` (`4de96631`), arrêt *fail-closed* respecté à `s165–s168` (`4de96631`). | `PASS` |
| Coexistence multi-sessions & `waves.py` | `gravity-studio/tasks/` | `--check-waves` sans collision | `7` collisions `s82` (`3cf1e7e0`) et `2` `s179` (`4de96631`) contournées par décalage en Vagues `3–4`, sans cloisonnement `--spec` (`AUD-05-06`). | `PARTIAL` |
| Intégrité patchs & worktrees | `patch_apply.py` / `swarm` | `0` fichier perdu, `0` worktree orphelin | `6/6` sans perte en `wave_runner.py`, mais **`2` fichiers neufs perdus** en `3cf1e7e0` (`880970f`, `AUD-05-02`). `0` worktree résiduel. | `PARTIAL` |
| Git `dev` / `main` & atelier `gravity-studio` | `4` dépôts + studio | `4/4` propres `origin/dev`, `0` op `main`/tag, studio suivi | `8` commits propres sur `origin/dev` (`dirty=0`, `0` op `main`/tag), mais **`gravity-studio` `dirty=37`** et `1` task `ready` (`AUD-05-09`). | `PARTIAL` |
| Hooks sécurité & validations strictes | `26` agents + `4` dépôts | `0` faux positif `PreToolUse` ; `audit_ecosystem.py --strict` | `0` faux positif `PreToolUse` sur `1 086` outils ; `4/4` dépôts `100% PASS` en clôture (`4de96631` `s188`) et réinstallés `--strict`. | `PASS` |
| Budgets Hot UTF-8 | `gravity-studio` | `AGENTS <= 2.5k`, `ECOSYSTEM <= 6k`, `projects <= 3.5k` | `7/7` conformes : `AGENTS.md` `2 451 o`, `ECOSYSTEM.md` `5 699 o`, `IMPACT.md` `2 990 o`, fiches `2 975–3 478 o`. | `PASS` |
| Fidélité `gravity-metrics` | `cli.py` / `collector.py` | Capture intégrale, pricing et jalons fidèles | **Archive `4de96631` amputée de `-74.2%`** (`window_start_step=133`, `AUD-05-01`), `_fallback` Opus + `-rev-` en `build` (`AUD-05-03`), jalons `$0` (`AUD-05-04`). | `FAIL` |

---

## 4. Incidents, frictions UX & tâches effectuées

### 4.1 Livrables & tâches réellement effectuées
- **`8` commits livrés sur `origin/dev` (`4` dépôts propres, `dirty=0`, réinstallés `--strict`) :**
  1. **`gravity`** (`3553dd4`, `95984ae`, `06978ee` via `4de96631`) : moteur `/gravity update` (`plugin/core/updater.py` `754 L`, `sources.json`, `--pull`, `--check-updates`, `--link`), exposition `SKILL.md`/`validate.py`/docs, correctif `newline="\n"` Windows dans `tests/test_live_and_metrics_actions.py`.
  2. **`gravity-architect`** (`624d61c` via `4de96631`, `673a582` via `3cf1e7e0`) : provenance `sources.json` dans `install.py` + bascule Phase 3 par défaut sur `swarm` optimisé.
  3. **`gravity-workflow`** (`e94d105` via `4de96631` ; `ceb4cdd`, `880970f`, `f0e4f84` via `3cf1e7e0`) : provenance `sources.json`, `execution_engine="swarm"` par défaut (`profile_engine.py`), mise à jour docs/skills, CLI déterministe `plugin/workflows/swarm_wave.py` (`428 L`) + `tests/test_swarm_wave.py` (`233 L`).
  4. **`gravity-metrics`** (`f39e33c` via `4de96631`) : provenance `sources.json` dans `install.py`.
- **`gravity-studio` :** spec `2026-11-25-gravity-update-v1.md` + `6` tasks archivées (`tasks/archive/`) ; spec `2026-11-25-swarm-default-orchestration-v1.md` (`validated`), `3` tasks archivées, **`1` task restante `ready`** (`tasks/2026-11-25-w1-gravity-core-docs-swarm-default.md`).

### 4.2 Catalogue des anomalies & frictions (`AUD-05-N`)

1. **`AUD-05-01` — [P0] Amputation silencieuse de `74.2%` du coût (`10` agents / `149` steps) dans l'archive `gravity-update-v1` (`gravity-metrics`)**
   - **Preuve :** `4de96631` (`s133`, `17:26:56Z` ; `s218`, `18:51:54Z`) ; `reports/gravity-update-v1.json` (`window_start_step: 133`, `excluded_before_steps: 149`, `agents: 5`, `$3.1239`) vs `collect_run_metrics(..., full_conversation=True)` (`agents: 15`, `$12.1074`, ou `$11.4702` depuis `s54`).
   - **Symptôme :** L'archive officielle perd les `10` agents de conception et de W1 (ainsi que le début de `root`), sous-estimant le coût réel de **`$8.9835` (`-74.2%`)**.
   - **Cause racine :** `lifecycle.py::current_turn_start_step_in_transcript()` (L238–249) s'arrête dès qu'il rencontre un `PLANNER_RESPONSE` en remontant depuis la fin et renvoie alors `max_step + 1`. Lors d'un réveil réactif de tâche (`s133`, `task-131` sans nouveau `USER_INPUT`), `_maybe_auto_start_architect_capture()` / `PreInvocation` ancre la fenêtre à `133`, et `cli.py archive` (`store.py:327–330`) privilégie cet `active_capture` sur la détection `/gravity-architect` (`s54`).
   - **État à la date de l'audit :** `Ouvert`.

2. **`AUD-05-02` — [P0] Perte silencieuse des fichiers neufs non suivis dans `patch_apply.py::_read_worktree_patch()` (`gravity-workflow`)**
   - **Preuve :** `3cf1e7e0` (`s183`, `s195`, `s201–s204`, `18:35:33Z` → `18:35:58Z`), `w4-workflow` (`d9658605:s26–s29`), commit `880970f`, reprise `w4-cli` (`2cc769e3` → `f0e4f84`).
   - **Symptôme :** `w4-workflow` a créé `plugin/workflows/swarm_wave.py` et `tests/test_swarm_wave.py` dans son worktree ; `w4-rev-workflow` a lu le worktree et rendu `VERDICT: PASS`. Mais l'extraction de patch via `patch_apply._read_worktree_patch(wt, "")` a exécuté `git diff` sans `git add -N .`, ignorant les 2 fichiers neufs. `s195` a appliqué le patch incomplet, détruit le worktree (`cleanup_worktree=True`) et commité `880970f` sans le code CLI, obligeant à tout ré-implémenter via `w4-cli` (`+$0.48`, `+6m36s`).
   - **Cause racine :** `patch_apply.py::_read_worktree_patch()` (L484) lance `git diff` sans intention-d'ajout (`git add -N .`), contrairement au nouveau `swarm_wave.py:276` qui corrige ce point pour son propre flux.
   - **État à la date de l'audit :** `Ouvert` dans `patch_apply.py` *(contourné dans `swarm_wave.py:276`)*.

3. **`AUD-05-03` — [P1] Tarification `_fallback` sur `claude-opus-5-5-medium` et `4/4` Reviewers Swarm classés en `build` (`gravity-metrics`)**
   - **Preuve :** `3cf1e7e0` (`reports/swarm-default-orchestration-v1.json`) : `claude-opus-5-5-medium` (`31` calls, `is_fallback: true`, `$0.2737`), `by_category.verification.agents = 0` alors que `e1569e98`, `0331971a`, `319e356d`, `7d1cc722` sont des Reviewers.
   - **Symptôme :** Le coût des appels Opus est sous-estimé au tarif `3.8 Flash` (`_fallback`) et la part `verification` de la session Swarm apparaît à `$0`.
   - **Cause racine :** `pricing_catalog.json` ne contient aucune entrée `claude-opus*`, et `pricing.py::classify_agent()` (L190) cherche `reviewer|challenger|auditor` sans matcher `rev` / `-rev-` dans les noms de workers Swarm (`w3-rev-workflow`, `w3-rev-quick`, `w4-rev-workflow`, `w4-rev-cli`).
   - **État à la date de l'audit :** `Ouvert`.

4. **`AUD-05-04` — [P1] Jalons `verification` et `cloture` à `$0` sur `3cf1e7e0` (`gravity-metrics`)**
   - **Preuve :** `3cf1e7e0` (`s257`, `s268`, `s274`), `milestones.phases` dans `swarm-default-orchestration-v1.json` (`verification: $0`, `cloture: $0`).
   - **Symptôme :** L'intégralité des étapes finales de validation, push et archivage de `3cf1e7e0` reste comptabilisée dans `Production`.
   - **Cause racine :** `collector.py::_analyze_milestones_window()` (L2501, L2513) considère `scratch/archive_tasks.py` (`s268`) comme `has_direct_edit_tool=True` (car `workspace_resolver.py::_is_atelier_doc_path()` n'exclut pas `brain/*/scratch/`), repoussant `last_prod_step` à `s268` ; et `_split_shell_segments()` (L1766) ne découpe pas `{`/`}`, faisant échouer la détection de `cli.py archive` dans le bloc PowerShell `if (...) { python ... cli.py archive ... }` à `s274`.
   - **État à la date de l'audit :** `Ouvert`.

5. **`AUD-05-05` — [P1] Hook `SessionStart` Caveman absent sur `8/8` workers Swarm (`gravity-workflow` / Antigravity)**
   - **Preuve :** Transcripts `f0bc4ce3`, `9783b8fa`, `e1569e98`, `0331971a`, `d9658605`, `319e356d`, `2cc769e3`, `7d1cc722` (`0/8` message `[Gravity Caveman]`), contre `15/15` agents avec hook injecté sur `4de96631`.
   - **Symptôme :** Les workers Swarm natifs ne reçoivent pas le hook `SessionStart`, et `w3-rev-quick` (`0331971a`, `gemini-3.8-flash-medium`) émet `1 476` chars visibles pour `1 513` chars `thinking`.
   - **Cause racine :** Les membres spawnés via `swarm(action="add")` ne déclenchent pas le hook `SessionStart` contrairement à `run_workflow` / `invoke_subagent` ; la sobriété dépend uniquement de la directive inline `[Caveman: full]` dans le `brief`.
   - **État à la date de l'audit :** `Ouvert`.

6. **`AUD-05-06` — [P1] Collisions multi-sessions sur `tasks/` (`--check-waves` FAIL) et tâche `gravity` Core laissée `ready` (`gravity-architect` / `gravity-studio`)**
   - **Preuve :** `3cf1e7e0` (`s82`, `7` erreurs `--check-waves` sur W1), `4de96631` (`s179`, `2` erreurs `--check-waves` sur W3), et `tasks/2026-11-25-w1-gravity-core-docs-swarm-default.md` laissée `ready`.
   - **Symptôme :** Deux chantiers parallèles dans le même atelier se bloquent mutuellement sur `waves.py --check-waves` par numéro de vague global (`1`, `3`), obligeant à des décalages manuels de vagues et à différer la tâche `gravity`.
   - **Cause racine :** `core/waves.py` valide un espace global `tasks/` sans cloisonnement `--spec` et la concurrence de `4de96631` sur `../gravity` a empêché `3cf1e7e0` d'exécuter sa tâche `gravity`.
   - **État à la date de l'audit :** `Ouvert`.

7. **`AUD-05-07` — [P1] `12` erreurs `read_file` des Reviewers `wave_runner.py` & `3` polls + écriture `scratch` sur Reviewers Swarm Opus (`gravity-workflow`)**
   - **Preuve :** `4de96631` : `0117b51f` (`4` err dont `StartLine 401 > EndLine`), `74eff986` (`3` err), `5601b567` (`2` err), `985546dd` (`2` err), `b837f42a` (`1` err `StartLine 420 > EndLine`) = **`12/17` erreurs du run**. `3cf1e7e0` : `e1569e98` (`2` `manage_task(status)` `RUNNING` + `write_file` `scratch/w3chk.py`) et `319e356d` (`1` `manage_task(status)` `RUNNING`).
   - **Symptôme :** Les Reviewers `wave_runner.py` génèrent `70.6%` des erreurs d'outils du run en devinant des chemins ou des plages de lignes, tandis que les Reviewers Opus Swarm exécutent du polling `manage_task` et écrivent un helper python en `scratch/` alors que le prompt exigeait une revue lecture seule.
   - **Cause racine :** Les prompts Reviewer n'embarquent pas `BUILDER_HYGIENE_DIRECTIVE` (`EndLine` absolu, liste exacte des fichiers, interdiction de polling `manage_task`).
   - **État à la date de l'audit :** `Ouvert`.

8. **`AUD-05-08` — [P2] `13` commandes shell non-nulles évitables (`rg`/`grep`/`&&`/`<` PowerShell, `cwd`, signature `_safe_save_verified_patch`) (`gravity-workflow` / comportement agents)**
   - **Preuve :** `3cf1e7e0` (`10` `sh!=0` : `s27` `&&` PS, `s136` `AttributeError` sur mauvais ordre d'arguments `_safe_save_verified_patch(p_wf, patch_wf)`, `s262` `SyntaxError` guillemets PS ; workers `9783b8fa:s14`, `f0bc4ce3:s19` `rg` absent, `2cc769e3:s13,s16,s27` `grep` absent + mauvais `cwd`, `0331971a:s7` `<` non quoté en PS) et `4de96631` (`ec82fe9b:s48`, `23972d23:s37`).
   - **Symptôme :** Tours et commandes gâchés sous Windows PowerShell, et appels `python -c` ad-hoc sujets à erreur sur `patch_apply` avant l'existence de `swarm_wave.py`.
   - **Cause racine :** Réflexe `rg`/`grep`/`&&` des modèles sous Windows et orchestration manuelle de `patch_apply` en `python -c` avant la livraison de `swarm_wave.py`.
   - **État à la date de l'audit :** `Partiellement clos` *(CLI `swarm_wave.py` livré en `f0e4f84` ; rappel PS/Windows à renforcer côté `swarm_wave.py`)*.

9. **`AUD-05-09` — [P2] Dépôt `gravity-studio` non commité (`dirty=37`) (`gravity-studio`)**
   - **Preuve :** `git -C d:\Neko\Documents\GitHub\gravity-studio status --short` = `37` fichiers modifiés/non suivis (`M AGENTS.md`, `M ECOSYSTEM.md`, `specs/`, `tasks/`, `audits/agents/`...) depuis le commit initial `ec8792e` (`2026-11-24`).
   - **Symptôme :** Aucun checkpoint Git studio entre cycles, rendant le suivi des specs/tasks/audits fragile sur l'atelier.
   - **Cause racine :** Clôture Phase 4 sans commit local automatique ni rappel bloquant sur le dépôt `gravity-studio`.
   - **État à la date de l'audit :** `Ouvert`.

---

## 5. Actions priorisées (P0 / P1 / P2) & mise à jour de la matrice

| ID | Prio | Anomalie | Cible | Action recommandée | Impact attendu | Statut |
|---|---|---|---|---|---|---|
| `ACT-05-01` | **P0** | `AUD-05-01` | `gravity-metrics` | Corriger `current_turn_start_step_in_transcript()` + `_maybe_auto_start_architect_capture()` pour ancrer sur le dernier `USER_INPUT` `/gravity-architect` (et ne pas écraser par `max_step+1` sur réveil réactif), puis ré-archiver `4de96631` (`--from-step 54 --force`). | Zéro perte d'historique/coût en capture auto (`100%` fidélité) | Clos (`94bf14c`, réinstallé & `4de96631` ré-archivé `step 54`) |
| `ACT-05-02` | **P0** | `AUD-05-02` | `gravity-workflow` | Exécuter `git add -N` sélectif dans `patch_apply.py::_read_worktree_patch()` (comme `swarm_wave.py`), vérifier `changed_files` non vide avant `cleanup_worktree=True` et faire auditer le `.patch` extrait par le Reviewer Swarm. | Zéro perte de fichiers neufs lors d'apply patch | Clos (`cab1056`, réinstallé) |
| `ACT-05-03` | **P1** | `AUD-05-03` | `gravity-metrics` | Ajouter les tarifs `claude-opus*` / `claude-sonnet*` dans `pricing_catalog.json` et étendre `pricing.py::classify_agent()` (L190) pour classer `-rev-` / `\brev\b` en `verification`. | Coûts Opus & part `verification` Swarm exacts | Différé (tarif Opus `$5/$0.50/$25` & Sonnet `$3/$0.30/$15` pré-arbitré) |
| `ACT-05-04` | **P1** | `AUD-05-04` | `gravity-metrics` | Exclure `/.gemini/antigravity/brain/*/scratch/` dans `_is_atelier_doc_path()` et ajouter `{` / `}` aux séparateurs de `_split_shell_segments()` dans `collector.py`. | Jalons `verification`/`cloture` fidèles sur Swarm + PS | Différé (hors lot P0) |
| `ACT-05-05` | **P1** | `AUD-05-05` | `gravity-workflow` | Garantir l'injection de `caveman_directive()` dans les briefs `swarm_wave.py` (Builders + Reviewers) et renforcer l'interdiction de prose sur `gemini-3.8-flash-*`. | `-50% à -80%` prose visible sur workers Swarm | Différé (hors lot P0) |
| `ACT-05-06` | **P1** | `AUD-05-06` | `gravity-architect` | Ajouter le filtrage `--spec` dans `core/waves.py` pour isoler les vagues de chantiers concurrents dans `tasks/`. | Zéro collision inter-chantiers sur `--check-waves` | Différé (hors lot P0) |
| `ACT-05-07` | **P1** | `AUD-05-07` | `gravity-workflow` | Injecter `BUILDER_HYGIENE_DIRECTIVE` (`EndLine` absolu, liste exacte des fichiers, 0 `manage_task` polling, 0 `write_file` en revue) dans les briefs `Reviewer` (`wave_runner.py` & `swarm_wave.py`). | Élimine `~70%` des erreurs outils des Reviewers | Différé (hors lot P0) |
| `ACT-05-08` | **P2** | `AUD-05-08` | `gravity-workflow` | Ajouter le rappel Windows (`Select-String` / `python`, 0 `rg`/`grep`/`&&`) dans `swarm_wave.py` et proscrire `python -c` inline sur `patch_apply`. | Élimine les `10+` erreurs shell Windows | Différé (hors lot P0) |
| `ACT-05-09` | **P2** | `AUD-05-09` | `gravity-studio` | Exécuter la task résiduelle `tasks/2026-11-25-w1-gravity-core-docs-swarm-default.md`, synchroniser `sync_tracking.py` et commiter l'atelier `gravity-studio` (`37` fichiers). | Atelier `gravity-studio` propre et historique Git suivi | Différé (hors lot P0) |

*Prochaine étape : arbitrage Lot A (P0) acté dans [`2026-11-25-audit-05-p0-hardening-v1.md`](../../specs/2026-11-25-audit-05-p0-hardening-v1.md) et les `2` tasks associées (checkpoint Planification avant Production), et mise à jour consolidée dans [`README.md`](README.md).*
