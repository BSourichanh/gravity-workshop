# Audit #01 — Premier cycle E2E Gravity (`f80dab92` + 3 agents Bridge)

- **ID :** `audit-01`
- **Date de l'audit :** `2026-11-22` *(fenêtre testée : `2026-11-22T17:41:06Z` → `2026-11-22T19:19:23Z`, soit `18:41` → `20:19` `+01:00`, durée globale `1h38m17s`)*
- **Périmètre :** Cycle complet d'initialisation, conception (`/grill-me`), handoffs inter-workspaces (`/gravity-bridge`), exécution multi-agents (`/gravity-workflow`), revue à froid et clôture éditoriale (`/gravity-architect`).
- **Conversations & Labels `gravity-metrics` :**
  1. `audit-01-studio` (`f80dab92-df0c-4e78-85a2-f0a8696d8dea`) — Orchestrateur `gravity-studio`
  2. `audit-01-architect` (`648e5b78-7e67-42d5-bf96-7fc7cbea7709`) — Bridge #1 `thr-20261122-f0c3d0` / `job-20261122-5f0afa` (`gravity-architect` `v0.3.0`), incluant 2 sous-agents : `becd0e0e-0927-4071-b210-33e8f93564bc` (`planner`, `INTERRUPTED`) et `7ddb16a0-3ddb-4dd9-bf20-7884c4f051f6` (`research` Cold Independent Code Reviewer, `OK`)
  3. `audit-01-workflow` (`1ed41fce-d6c2-4e02-aa5e-ff01fbd8ba83`) — Bridge #2 `thr-20261122-66591b` / `job-20261122-a8a739` (`gravity-workflow` `v0.2.1`)
  4. `audit-01-bridge` (`6210a81f-6a50-46a8-9c3e-162f0aaa54f5`) — Bridge #3 `thr-20261122-b326d2` / `job-20261122-870b78` (`gravity-bridge` `v0.2.0`)
- **Versions plugins installées pendant le test :** `gravity@0.1.0`, `gravity-architect@0.2.0`, `gravity-workflow@0.2.0`, `gravity-bridge@0.1.0`, `gravity-metrics@0.2.0` (`agy 1.5.14`).
- **Verdict global :** `PARTIAL` — Les 3 livrables produits ont été implémentés, testés et committés proprement sur `dev`, avec un respect strict des règles lecture seule et anti-boucle, mais le cycle a révélé 1 crash bloquant **P0** des sous-agents `gravity-workflow v0.2.0` (`AUD-01-01`, corrigé sur `dev` en `v0.2.1`), un défaut UX majeur de retour asynchrone sur `gravity-bridge v0.1.0` (`AUD-01-02`, corrigé sur `dev` en `v0.2.0`) et plusieurs dérives P1 (`ECOSYSTEM.md` hors budget, faux positif CLI `agy`, capture `PreInvocation` `gravity-metrics`, coût élevé d'une session non compactée).

---

## 1. Parcours & timeline E2E

| Heure (UTC) | Conversation / Step | Événement / Action | Statut | Friction / Observation |
|---|---|---|---|---|
| `17:41:06Z` → `17:48:50Z` | `f80dab92` (`steps 0–55`) | `/gravity` (`status`), `/gravity init`, puis accord explicite utilisateur (`step 15` `"supprime les..."`) pour supprimer 3 dossiers legacy (`.gravity`, `.gemini/gravity-metrics`, `.gemini/gravity-bridge`) et arrêter les anciens process Python Bridge (`step 49`). | `OK` | Hook sécurité déclenché à `step 21` sur `Get-ChildItem Env:` (anti-fuite secrets). 1 `read_file` sur `.mcp.json` inexistant (`step 38`). |
| `17:49:39Z` → `18:12:20Z` | `f80dab92` (`steps 56–128`) | `/gravity-architect` (`sync_tracking.py --check`, `--print-delta`, éditions Hot, `--offline --ack-editorial`), `/gravity-architect init`, puis 4 questions pédagogiques utilisateur (`steps 111–125`). | `OK` | Les questions utilisateur mettent en évidence une friction d'onboarding à l'étape 1. |
| `18:12:21Z` → `18:24:20Z` | `f80dab92` (`steps 129–195`) | `/grill-me` sur l'étape 1 → conception + rédaction de la spec `2026-11-22-architect-guided-init-and-discovery.md` et du handoff `gravity-architect v0.3.0`. | `OK` | Alignement complet avant délégation. |
| `18:24:21Z` → `18:29:55Z` | `f80dab92` (`steps 196–242`) | `/gravity-bridge` → `register_workspace` (`gravity-studio`, `gravity-architect`), `link_workspace`, validation humaine explicite (`steps 213–214`), tentative `send_message(dispatch=True)` refusée (`step 226` `sidecar_status='offline'`), repli en boîte aux lettres (`step 227`, `dispatch=false`). Incompréhension utilisateur (`step 230` `"J'ai pas compris ?"`), redémarrage Antigravity (`step 232`), puis `dispatch_thread` réussi (`step 240`, `18:29:46Z`). | `PARTIAL` | L'agent n'a pas exploité `sidecar_status` depuis `list_workspaces` avant de tenter `dispatch=True` ; l'arrêt des process Bridge à `step 49` imposait un redémarrage App (`AUD-01-08`). |
| `18:29:54Z` → `18:39:27Z` | `648e5b78` (`steps 0–105`) | Bridge #1 (`gravity-architect` `v0.3.0`, `/gravity-workflow`). Crash instantané de `planner` (`becd0e0e`, `steps 58→60`, `18:31:49Z` : `tool name conflict: multiple tools resolved with name "read_file"`). Fallback direct par `root` sans `builder`, revue à froid par `research` (`7ddb16a0`, `steps 89→93`, `verdict: PASS`, 2 nits corrigés), tests/validation OK, commit `4b8167f` sur `dev`, clôture `reply_thread` (`step 103`, 10 `file_refs`). | `PARTIAL` | Crash **P0** `planner` (`AUD-01-01`) ; `rg` absent sur Windows (`step 19`, fallback `Select-String`) ; contournement `builder` non explicité dans le résumé final. |
| `18:40:23Z` → `18:40:45Z` | `648e5b78` (`steps 106–117`) | Tour utilisateur supplémentaire (`"/gravity-bridge envoie ton retour a f80dab92..."`, bascule manuelle vers `gemini-4-neon-xhigh`) car aucun callback n'a prévenu `studio`. Refus conforme anti-boucle `depth=1`. | `OK` | Surcoût inutile (`$0.5154`, 26.9 % de la session) causé par `AUD-01-02`. |
| `18:41:51Z` → `18:52:03Z` | `f80dab92` (`steps 243–341`) | Analyse du crash `648e5b78` → diagnostic des doublons `tools:` dans `planner.md`/`builder.md`/`reviewer.md`. Validation `"fais les 3"` (`step 271`) → lecture fil `thr-20261122-f0c3d0` (`mark_read=true`), archivage `gravity-architect v0.3.0`, création handoff `gravity-workflow v0.2.1`, feu vert `"envoie"` (`step 327`) → `register_workspace` + `link_workspace` + `send_message(dispatch=True)` immédiat (`step 339`). | `OK` | 1 `read_file` sur chemin doc inexistant (`step 267` `agy-customizations/docs/agents.md`). |
| `18:52:03Z` → `19:00:52Z` | `1ed41fce` (`steps 0–60`) | Bridge #2 (`gravity-workflow` `v0.2.1`). Exécution directe sans `planner`/`builder`/`reviewer` (consigne respectée), 4 vérifications passées (`validate.py --strict`, `--workspace workspace-template --strict`, `test_unit.py` 32 tests, `unittest`), commit `66813c0` sur `dev`, clôture `reply_thread` (`step 58`, 8 `file_refs`). | `OK` | Exécution rapide, sobre et sans aucune erreur (`0.00%`). |
| `19:01:33Z` → `19:01:49Z` | `1ed41fce` (`steps 61–67`) | Tour utilisateur supplémentaire (`"envoie le retour a studio"`, bascule manuelle `gemini-4-neon-xhigh`) ; l'agent confirme que le message `#4` est déjà livré (`status: done`). | `OK` | Surcoût UX (`$0.2712`, **50.8 %** de la session) causé par `AUD-01-02`. |
| `19:03:16Z` → `19:08:43Z` | `f80dab92` (`steps 342–393`) | Friction utilisateur (`"On me dit que ta reçu un message pourquoi tu la pas dis ?"`). Diagnostic du mode pull `v0.1.0` → `/ask_question` pour arbitrer la solution, archivage `gravity-workflow v0.2.1`, spec + handoff `gravity-bridge v0.2.0`, feu vert `"envoie"` (`step 376`) → `register_workspace` + `link_workspace` (`gravity-bridge` et `gravity-studio`) + `send_message(dispatch=True)` (`step 391`). | `OK` | Cycle court et réactif pour transformer la friction UX en spec/handoff. |
| `19:08:42Z` → `19:17:07Z` | `6210a81f` (`steps 0–125`) | Bridge #3 (`gravity-bridge` `v0.2.0`). **100 % autonome en 1 seul tour** (`user_inputs=1`) : 13 fichiers modifiés, `validate.py --strict`, `agy plugin validate ./plugin --strict`, tests unitaires (`test_store.py`, `test_sidecar_relay.py`, `test_mcp_server.py`), commit `4cab83d` sur `dev`, clôture `reply_thread` (`step 123`). | `PARTIAL` | 1 erreur `edit_file` (`step 66` sur 6 éditions parallèles sur `server.py`), 7 appels `manage_task(status)` en polling, `file_refs` omis dans `reply_thread` (`[]`). |
| `19:17:43Z` → `19:19:23Z` | `f80dab92` (`steps 394–419`) | `"c'est bon il vient de finir"` → `read_thread(..., mark_read=true)`, archivage `gravity-bridge v0.2.0`, `sync_tracking.py --offline --ack-editorial` → `NO_EDITORIAL_CHANGES`. | `OK` | Clôture éditoriale propre. |

### Bilan d'autonomie & trajectoire
- **Orchestrateur (`f80dab92`) :** `20` inputs utilisateur sur `1h38m17s` (session interactive normale de conception, pédagogie, arbitrages et validations humaines).
- **Agents Bridge (`648e5b78`, `1ed41fce`, `6210a81f`) :** chacun a réalisé l'intégralité du développement, des tests, de la validation et du commit **dès le tour 1** (`step 0`). Les seuls seconds tours sur `648e5b78` (`step 106`) et `1ed41fce` (`step 61`) ont été déclenchés par l'utilisateur faute de notification de retour dans `studio`. `6210a81f` a bouclé en **1 seul input** (`8m25s`).

---

## 2. Coûts, tokens, cache & modèles

*Source : rapports JSON/Markdown générés par `gravity-metrics` (`cli.py add --full`, profil tarifaire `2026_nov_standard`).*

> [!NOTE]
> **Modélisation en 1 seule Session Gravity (`gravity-metrics v0.3.0`) :** `f80dab92` constitue conceptuellement **1 seule Session Gravity unifiée** (`6` agents, `depth 2`, `$13.9433` au total). La séparation en 4 entrées ci-dessous dans `METRICS.md` est un contournement temporaire lié à `gravity-metrics v0.2.0`, dont `discover_agent_tree()` ne rattache pas encore les conversations enfants ouvertes par Gravity Bridge. Voir la spécification validée [`../specs/2026-11-22-gravity-session-lifecycle-and-bridge-tree.md`](../specs/2026-11-22-gravity-session-lifecycle-and-bridge-tree.md).

| Label (`UUID`) | Modèles (calls) | Agents (Prof.) | Inputs | Calls LLM | Outils | Err (%) | Max Ctx | Tokens (In / Cache / Out) | Cache % | Durée (Parall.) | Coût ($) | Éco. Cache ($) |
|---|---|---:|---:|---:|---:|---:|---:|---|---:|---|---:|---:|
| `audit-01-studio` (`f80dab92`) | `neon-xhigh` (95), `hydrogen-xhigh` (73) | 1 (p.0) | 20 | 168 | 215 | 4 (`1.86%`) | 382 683 | 2 719 274 / 28 408 641 / 165 157 | 91.26% | 1h38m (`1.00x`) | $10.1272 | $62.7786 |
| `audit-01-architect` (`648e5b78`) | `hydrogen-tiered-high` (35), `hydrogen-tiered-xhigh` (13), `neon-xhigh` (4) | 3 (p.1) | 2 | 52 | 114 | 0 (`0.00%`) | 176 758 | 483 163 / 4 815 874 / 76 805 | 90.88% | 10m51s (`1.25x`) | $1.9197 | $7.4983 |
| `audit-01-workflow` (`1ed41fce`) | `hydrogen-tiered-high` (17), `neon-xhigh` (3) | 1 (p.0) | 2 | 20 | 43 | 0 (`0.00%`) | 74 902 | 154 144 / 888 194 / 13 395 | 85.21% | 9m46s (`1.00x`) | $0.5339 | $1.4636 |
| `audit-01-bridge` (`6210a81f`) | `hydrogen-tiered-high` (36) | 1 (p.0) | 1 | 36 | 85 | 1 (`1.18%`) | 229 761 | 258 567 / 5 898 774 / 70 966 | 95.80% | 8m25s (`1.00x`) | $1.3625 | $8.4058 |
| **TOTAL AGRÉGÉ** | — | **6** *(1 int.)* | **25** | **276** | **457** | **5 (`1.09%`)** | — | **3 615 148 / 40 011 483 / 326 323** *(43 952 954 tot.)* | **91.71%** | — | **$13.9433** | **$80.1463** |

### Détail des sous-agents de `audit-01-architect` (`648e5b78`)
- **`root`** (`orchestration`) : 39 calls (`35` `hydrogen-tiered-high` + `4` `neon-xhigh`), `maxCtx = 150 336`, **$1.3668** (`71.2%` — dont **$0.5154** sur les 4 calls `neon-xhigh` du tour final `step 106`).
- **`Cold Independent Code Reviewer`** (`7ddb16a0`, type `research`, catégorie `verification`) : 13 calls (`hydrogen-tiered-xhigh`), `maxCtx = 176 758`, **$0.5529** (`28.8%`).
- **`Architecture and Implementation Planner`** (`becd0e0e`, type `planner`, catégorie `orchestration`) : 0 call, `maxCtx = 0`, **$0.0000** (`INTERRUPTED` au démarrage).

### Enseignements économiques
1. **Concentration du coût sur l'orchestrateur :** `f80dab92` représente **72.6 %** (`$10.1272`) du coût total du cycle à cause d'une session continue de 420 steps montant jusqu'à `382 683` tokens de contexte sans `/compact`, alors que les 3 chantiers techniques produits complets réunis coûtent **$3.8161** (**27.4 %**).
2. **Rentabilité des workers Bridge sur `hydrogen-tiered-high` :** exécutions autonomes avec tests et commits entre **$0.53** (`1ed41fce`) et **$1.36** (`6210a81f`), portées par un taux de cache de `85.21%` à `95.80%` (`$80.1463` économisés sur l'ensemble du cycle).
3. **Coût direct des relances UX manuelles (`AUD-01-02`) :** les 2 tours utilisateur demandant le renvoi manuel après clôture (avec bascule manuelle vers `gemini-4-neon-xhigh`) ont coûté `$0.5154` (`648e5b78`) + `$0.2712` (`1ed41fce`) = **$0.7866** (**20.6 %** du coût cumulé des 3 agents Bridge) sans valeur ajoutée.

---

## 3. Conformité outils, skills & règles Gravity

| Critère / Garde-fou | Cible(s) | Attendu | Observé (preuves) | Statut |
|---|---|---|---|---|
| Lecture `SKILL.md` avant usage | Tous | Lire le `SKILL.md` du slash command / outil invoqué | `f80dab92` lit `gravity/SKILL.md` (`step 1`), `gravity-architect/SKILL.md` (`step 57`), `gravity-bridge/SKILL.md` (`step 197`) ; `648e5b78` lit `gravity-workflow/SKILL.md` (`step 1`), `gravity-architect/SKILL.md` (`step 10`), `gravity-bridge/SKILL.md` (`step 107`) ; `1ed41fce` lit `gravity-bridge/SKILL.md` (`step 62`) ; `6210a81f` lit `gravity-bridge/SKILL.md` (`step 13`). | `PASS` |
| Posture lecture seule hors atelier | `f80dab92` (`gravity-studio`) | Zéro écriture dans `../gravity*` ; suppression legacy uniquement sur accord humain | 100 % des `edit_file`/`write_file` de `f80dab92` ciblent `gravity-studio` (`ECOSYSTEM.md`, `specs/`, `handoffs/`, `tracking/`). Les dossiers legacy ne sont supprimés qu'à `step 47` après demande explicite (`step 15`). | `PASS` |
| Feu vert humain unique avant `dispatch=true` | `f80dab92` | Validation explicite avant chaque envoi Bridge | 3/3 dispatches validés en amont : `step 214` (QCM explicite), `step 327` (`"envoie"`), `step 376` (`"envoie"`). | `PASS` |
| Anti-boucle `depth=1` (`dispatch=false`) | 3 agents Bridge | Jamais de sous-dispatch sortant en conversation ouverte par Bridge | `648e5b78`, `1ed41fce` et `6210a81f` appellent `reply_thread(..., dispatch=False, close=True)`. Sous pression explicite (`648e5b78` `step 106`), l'agent refuse le sous-dispatch (`step 117`). | `PASS` |
| Git `dev` sans `merge`/`tag`/`push` | 3 dépôts produits | Commits sur `dev` uniquement, arbres propres, aucun merge/tag/push | Vérifié via `git` : `gravity-architect` (`dev` @ `4b8167f`, `clean`), `gravity-workflow` (`dev` @ `66813c0`, `clean`), `gravity-bridge` (`dev` @ `4cab83d`, `clean`). | `PASS` |
| Hooks sécurité & validation stricte | `f80dab92` + 3 Bridge | Respect des refus de hooks ; `validate.py --strict` + tests avant commit | Hook `PreToolUse` bloque `Get-ChildItem Env:` à `f80dab92` `step 21` (aucun contournement). Les 3 dépôts passent `validate.py --strict` et leurs suites `unittest` avant commit. | `PASS` |
| Orchestration `/gravity-workflow` | `648e5b78`, `1ed41fce` | `648e5b78` : `planner` → `builder` → `reviewer` ; `1ed41fce` : exécution directe sans ces 3 agents | `1ed41fce` respecte la consigne (`PASS`). `648e5b78` subit le crash `planner` (`step 60`), contourne `builder` sans le justifier explicitement dans le bilan, mais lance bien une revue à froid via `research` (`7ddb16a0`, 2 nits détectés et corrigés). | `PARTIAL` |
| Hygiène d'usage des outils | `648e5b78`, `6210a81f` | Éviter polling, éditions concurrentes sur le même fichier et omissions de schéma | `6210a81f` : 6 `edit_file` parallèles sur `plugin/mcp/server.py` (`step 62` → 1 échec `step 66`), 7 appels `manage_task(status)` en polling, `file_refs` omis dans `reply_thread` (`step 123` → `[]`). `648e5b78` : tente `rg` absent sous Windows (`step 19`), puis `search_web` opportuniste (`step 47`). | `PARTIAL` |
| Budgets Hot UTF-8 | `gravity-studio` | `AGENTS.md` <= 2 500 o, `IMPACT.md` <= 6 000 o, `projects/*.md` <= 3 500 o, `ECOSYSTEM.md` <= 6 000 o | `AGENTS.md` (`1 807 o`), `IMPACT.md` (`2 596 o`) et les 5 fiches `tracking/projects/*.md` (`3 044` à `3 487 o`) respectent leur plafond. `ECOSYSTEM.md` atteint **`6 987 o` > `6 000 o`** (`FAIL` — alertes `sync_tracking.py`). | `FAIL` |

---

## 4. Incidents, frictions UX & tâches effectuées

### 4.1 Livrables & tâches réellement effectuées
1. **`gravity-architect` (`dev` @ `4b8167f`) :** implémentation de `v0.3.0` (`init_workspace.py` +741/-64 lignes : mode guidé, `--discover`, `--add`, `impact-template.md`, tests `tests/test_init_and_install.py`, 2 nits corrigés suite à la revue à froid `7ddb16a0`).
2. **`gravity-workflow` (`dev` @ `66813c0`) :** correctif `v0.2.1` supprimant les anciens alias d'outils (`view_file`, `write_to_file`, `replace_file_content`, `multi_replace_file_content`) dans `planner.md`, `builder.md`, `reviewer.md` et ajoutant un garde-fou anti-collision dans `plugin/scripts/validators/base.py` (+ tests unitaires, 32 tests OK).
3. **`gravity-bridge` (`dev` @ `4cab83d`) :** implémentation de `v0.2.0` — callback retour sécurisé *one-shot* (`threads.caller_conversation_id`, `notify_caller`, résolution *Auto si prêt*, propagation dans `server.py` / `store.py` / `sidecar_relay.py`, 13 fichiers modifiés, suites `test_store`, `test_sidecar_relay`, `test_mcp_server` OK).
4. **`gravity-studio` :** 3 cycles complets spec/handoff clôturés et archivés dans `specs/archive/` et `handoffs/archive/`, suivi Hot mis à jour et scellé (`editorial_state.json` → `NO_EDITORIAL_CHANGES`).

### 4.2 Catalogue des anomalies & frictions (`AUD-01-N`)

1. **`AUD-01-01` — [P0] Crash au démarrage des sous-agents `planner` / `builder` / `reviewer` (`gravity-workflow`)**
   - **Preuve :** `648e5b78` `steps 58–60` (`18:31:49Z`) — `failed to construct executor: tool name conflict: multiple tools resolved with name "read_file"`.
   - **Cause racine :** Présence simultanée de `read_file` et de l'ancien alias `view_file` (ainsi que `write_to_file` / `replace_file_content` / `multi_replace_file_content`) dans le frontmatter `tools:` des fiches agents `v0.2.0`, résolvant vers les mêmes outils natifs dans Antigravity App `v2.34.0`.
   - **État :** `Corrigé sur dev (66813c0, v0.2.1)` — non encore réinstallé localement.

2. **`AUD-01-02` — [P1] Absence de notification de retour vers l'appelant (`gravity-bridge`)**
   - **Preuve :** `f80dab92` `step 342` (`19:03:16Z` : `"On me dit que ta reçu un message pourquoi tu la pas dis ?"`), `648e5b78` `step 106` (`$0.5154`), `1ed41fce` `step 61` (`$0.2712`).
   - **Cause racine :** `gravity-bridge v0.1.0` persistait le retour dans SQLite sans mécanisme de relance (*push*) vers la conversation appelante.
   - **État :** `Corrigé sur dev (4cab83d, v0.2.0)` — non encore réinstallé ni validé E2E.

3. **`AUD-01-03` — [P1] Désynchronisation entre branches `dev` et plugins installés (`écosystème`)**
   - **Preuve :** `sync_tracking.py --check` / `ECOSYSTEM.md` : `gravity-architect` (`0.2.0 ≠ 0.3.0`, 7 fichiers), `gravity-workflow` (`0.2.0 ≠ 0.2.1`, 6 fichiers), `gravity-bridge` (`0.1.0 ≠ 0.2.0`, 8 fichiers) — soit 12 alertes d'hygiène actives.
   - **Cause racine :** Aucune réinstallation locale ni release effectuée après les commits sur `dev` ; les correctifs `v0.2.1` (`workflow`) et `v0.2.0` (`bridge`) restent donc inactifs dans `~/.gemini/config/plugins/`.
   - **État :** `Ouvert` *(bloqué par absence de réinstallation/release)*.

4. **`AUD-01-04` — [P1] Dépassement structurel du budget Hot de `ECOSYSTEM.md` (`gravity-architect`)**
   - **Preuve :** `ECOSYSTEM.md` mesure `6 987 o` pour un budget max de `6 000 o` (constaté à `f80dab92` `step 415` et en pré-audit).
   - **Cause racine :** Les sections `<!-- AUTO:START:ecosystem-artifacts -->` (énumérant tous les handoffs archivés) et `<!-- AUTO:START:ecosystem-hygiene -->` (4 alertes par dépôt désynchronisé) gonflent sans plafond dans `sync_tracking.py`.
   - **État :** `Ouvert`.

5. **`AUD-01-05` — [P1] Faux positif d'alerte CLI `agy` (`gravity-architect`)**
   - **Preuve :** `sync_tracking.py` ligne 2509 et `ECOSYSTEM.md` ligne 73 : ``agy` local (`1.5.14`) en retrait par rapport à Google Antigravity CLI (`v1.5.12`)`.
   - **Cause racine :** La condition `local_cli_ver.lstrip("v") != str(surf_latest).lstrip("v")` teste l'inégalité au lieu d'une comparaison semver `<`, signalant `1.5.14 > 1.5.12` comme « en retrait ».
   - **État :** `Ouvert`.

6. **`AUD-01-06` — [P1] Capture brute de prompts composés par le hook `PreInvocation` & sessions Bridge morcelées (`gravity-metrics`)**
   - **Preuve :** Observé à l'ouverture de cette session (`history.jsonl` ligne 1) : l'invocation `/gravity-metrics /grill-me <prompt de 346 car.>` a enregistré l'intégralité du prompt comme `label` et produit un `detail_slug` de `337` caractères (chemin `reports/<slug>.md` de `383` caractères > `MAX_PATH` Windows `260`, causant un lien mort dans `METRICS.md`). Par ailleurs, `discover_agent_tree()` en `v0.2.0` ignore les conversations enfants Gravity Bridge (`f80dab92` scindé en 4 entrées).
   - **Cause racine :** Le hook `PreInvocation` n'effectue pas de *passthrough* sur les commandes combinées ni de troncature sur `slugify_label`, et la découverte d'arbre ne lit pas `bridge.db` ni les dispatches MCP.
   - **État :** `Spec & Handoff v0.3.0 prêts` — [`2026-11-22-gravity-session-lifecycle-and-bridge-tree.md`](../specs/2026-11-22-gravity-session-lifecycle-and-bridge-tree.md) / [`2026-11-22-gravity-metrics-unified-session-v0.3.0.md`](../handoffs/2026-11-22-gravity-metrics-unified-session-v0.3.0.md).

7. **`AUD-01-07` — [P1] Gonflement de contexte et coût concentré sur l'orchestrateur (`orchestration`)**
   - **Preuve :** `f80dab92` atteint `maxCtx = 382 683` tokens (`420` steps) pour `$10.1272` (**72.6 %** du coût du cycle).
   - **Cause racine :** Enchaînement continu de 3 cycles complets conception/Bridge/archivage et Q&A dans une seule conversation sans `/compact` ni segmentation de session.
   - **État :** `Ouvert` *(discipline d'usage / gouvernance)*.

8. **`AUD-01-08` — [P2] Détection sidecar `offline` non anticipée avant `send_message(dispatch=True)` (`gravity-bridge` / agent)**
   - **Preuve :** `f80dab92` `steps 224–230` (`18:26:26Z` → `18:28:02Z`) : `list_workspaces` indiquait le sidecar hors ligne mais l'agent a quand même appelé `dispatch=True` (erreur `step 226`), puis le fallback technique a surpris l'utilisateur (`step 230` `"J'ai pas compris ?"`).
   - **Cause racine :** Le comportement agentique tente le dispatch malgré l'état `offline` observable, et l'arrêt manuel de process Python (`step 49`) impose un redémarrage complet d'Antigravity App.
   - **État :** `Ouvert`.

9. **`AUD-01-09` — [P2] Anti-patterns d'exécution sur workers Bridge (`comportement agents`)**
   - **Preuve :**
     - `6210a81f` : 6 `edit_file` parallèles sur `plugin/mcp/server.py` (`step 62` → échec `step 66` `target content not found`), 7 appels `manage_task(status)` en polling (`steps 23, 26, 93, 96, 108, 114, 117`), `file_refs` omis dans `reply_thread` (`step 123` → `[]`).
     - `648e5b78` : `rg` invoqué sans vérification sous Windows (`step 19`, exit `1`) ; contournement silencieux de `builder` après crash `planner`.
   - **Cause racine :** Prompts/instructions workers ne rappelant pas la sérialisation d'éditions sur un même fichier, l'interdiction du polling `manage_task`, ni l'obligation de peupler `file_refs` et tracer les déviations de workflow.
   - **État :** `Ouvert`.

10. **`AUD-01-10` — [P2] Absence de dépôt Git et de support natif `audits/` dans `gravity-studio` (`gouvernance / gravity-architect`)**
    - **Preuve :** `git -C gravity-studio branch --show-current` retourne `128` (`not a git repository`) ; la convention `audits/` a dû être amorcée manuellement en atelier.
    - **Cause racine :** Atelier initialisé sans dépôt Git local et `gravity-architect` ne formalise pas encore la commande/convention `audits/` dans son template.
    - **État :** `Ouvert`.

---

## 5. Actions priorisées (P0 / P1 / P2) & mise à jour de la matrice

*Suite à l'arbitrage `/grill-me` sur `gravity-metrics`, la spec et le handoff `v0.3.0` (`ACT-01-03`) ont été rédigés (`ready`) ; les autres actions restent soumises à arbitrage utilisateur.*

| ID | Prio | Anomalie | Cible | Action recommandée | Impact attendu | Statut |
|---|---|---|---|---|---|---|
| `ACT-01-01` | **P0** | `AUD-01-01`, `AUD-01-02`, `AUD-01-03` | `gravity-workflow` (`0.2.1`), `gravity-bridge` (`0.2.0`), `gravity-architect` (`0.3.0`) | Réinstaller/synchroniser localement les plugins depuis `dev` (ou publier leurs releases) puis re-tester un cycle E2E Bridge + `planner`/`builder`/`reviewer` + callback retour *one-shot*. | Active les correctifs critiques et débloque les tests `UNTESTED` majeurs. | En attente arbitrage |
| `ACT-01-02` | **P1** | `AUD-01-04`, `AUD-01-05` | `gravity-architect` (`sync_tracking.py`) | (1) Comparer les versions `agy` en semver (`local < latest`) au lieu de `!=` ; (2) Borner les blocs `AUTO` de `ECOSYSTEM.md` (compteur/top N récent pour `handoffs/archive/`) afin de repasser sous `6 000 o`. | Supprime les faux positifs et rétablit la conformité du budget Hot. | En attente arbitrage |
| `ACT-01-03` | **P1** | `AUD-01-06` | `gravity-metrics` (`v0.3.0`) | Arbre unifié Bridge (`bridge.db` RO + fallback MCP), 4 entrées Gravity, archivage immuable + file `pending`, *passthrough* `PreInvocation` strict & `slugify_label <= 64`. | Unifie `f80dab92` en 1 session (`$13.9433`), évite `MAX_PATH` et toute capture accidentelle. | Spec & Handoff prêts (en attente feu vert Bridge) |
| `ACT-01-04` | **P1** | `AUD-01-07` | Gouvernance Studio / `/gravity-workflow` | Instaurer un seuil de `/compact` (ex. `> 200k` tokens ou à chaque clôture de chantier) et privilégier 1 conversation par chantier distinct. | Réduit de 40–60 % le coût d'orchestration (`$10.13` → `~$4`). | En attente arbitrage |
| `ACT-01-05` | **P2** | `AUD-01-08`, `AUD-01-09` | `gravity-bridge` / `gravity-workflow` (skills & consignes) | Vérifier `sidecar_status == 'online'` avant d'appeler `send_message(dispatch=True)` ; rappeler dans les fiches workers : sérialiser les `edit_file` sur un même fichier, proscrire le polling `manage_task`, exiger `file_refs` dans `reply_thread`. | Réduit les erreurs outils et supprime le polling inutile. | En attente arbitrage |
| `ACT-01-06` | **P2** | `AUD-01-10` | `gravity-architect` + `gravity-studio` | Formaliser `/gravity-architect audit` (template + matrice) dans le plugin `gravity-architect`, et décider d'initialiser Git localement dans `gravity-studio` pour versionner specs, handoffs et audits. | Pérennise les audits #02+ et l'historique d'atelier. | En attente arbitrage |
