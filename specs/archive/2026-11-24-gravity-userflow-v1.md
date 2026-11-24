# Gravity Ecosystem — Parcours utilisateur E2E, Vagues parallèles & Autonomie (v1)

- **Date :** 2026-11-24
- **Statut :** `done`
- **Projets impactés :** `gravity` | `gravity-architect` | `gravity-bridge` | `gravity-workflow` | `gravity-metrics`
- **Compatibilité Antigravity :** App `v2.34.0+` / CLI `agy v1.5.14+` *(skill `conversations` `v2.35.0` optionnel, jamais requis)*
- **Tasks :**
  - **Vague 1 :** [`w1-gravity-overview`](../tasks/2026-11-24-w1-gravity-overview.md) · [`w1-workflow-autonomy-fix`](../tasks/2026-11-24-w1-workflow-autonomy-fix.md) · [`w1-bridge-workflow-autonomy`](../tasks/2026-11-24-w1-bridge-workflow-autonomy.md) · [`w1-metrics-lifecycle-fix`](../tasks/2026-11-24-w1-metrics-lifecycle-fix.md) · [`w1-architect-tasks-waves`](../tasks/2026-11-24-w1-architect-tasks-waves.md)
  - **Vague 2 :** [`w2-gravity-export-integrity`](../tasks/2026-11-24-w2-gravity-export-integrity.md) · [`w2-bridge-wave-barrier`](../tasks/2026-11-24-w2-bridge-wave-barrier.md) · [`w2-architect-ux-0token`](../tasks/2026-11-24-w2-architect-ux-0token.md) · [`w2-metrics-wave-analytics`](../tasks/2026-11-24-w2-metrics-wave-analytics.md) · [`w2-workflow-studio-evals`](../tasks/2026-11-24-w2-workflow-studio-evals.md)

---

## 1. Problème & Critères de succès

Le parcours E2E actuel est fragmenté : `/gravity` vide n'affiche ni l'aide ni la santé réelle des modules (et App reste `unknown` sous Windows), `/gravity-architect` vide lance un `sync` en masquant les chantiers actifs, `gravity-metrics` ne démarre pas automatiquement sur `/gravity-architect "<instruction>"`, le découpage parallèle par vagues manque, et l'enchaînement `Bridge -> /gravity-workflow -> Validation` reste manuel et coûteux (`522k` tokens / `$51.50` en Audit `#03`).

**Critères de succès :**
1. Points d'entrée 0-token instantanés pour `/gravity` vide et `/gravity-architect` vide ; démarrage session `gravity-metrics` explicite et idempotent sur `/gravity-architect "<instruction>"`.
2. Cycle structuré en 4 phases (`Conception -> Planification -> Production -> Validation`), autonome après l'unique checkpoint humain de fin de Planification (arrêt *fail-closed* si blocage/échec).
3. `tasks/` atomiques (`<= 5` fichiers code, ancres hybrides) orchestrées par vagues parallèles disjointes (`<= 1` task/dépôt/vague) avec barrière `batch_id` (`1` seul réveil racine par vague, *fail-fast* sur erreur).
4. Communication Caveman sans « téléphone arabe » (passage par référence directe du fichier `task` + mini-suivi 1 ligne/jalon + application `last_verified.patch` sur `dev`).
5. Intégrité `AGENTS.md` vérifiée (contrôle statique croisé + règle dogfooding réinstall en fin de Validation + mini-suite d'evals manuels) et portabilité multi-machines (`/gravity export|import` + dépôt Git privé `gravity-studio`).
6. `5/5` dépôts `dev` verts : `validate.py --strict`, `agy plugin validate ./plugin --strict`, `unittest`, `audit_ecosystem.py --check-installed`, et `ECOSYSTEM.md <= 6 000 o`.

---

## 2. Points d'entrée & Cycle de vie session Gravity (Décision 1)

| Commande | Mécanisme | Effet & Données | Capture `metrics` |
|---|---|---|---|
| `/gravity` *(vide)* | Hook `PreInvocation` `0-token` (`terminate` + `user_markdown`, `invocationNum == 0`) → `init_env.py --overview` | État `$GRAVITY_HOME`, santé réelle `[OK]/[WARN]/[ERR]` des modules (`ateliers.json`, `bridge.db` + sidecars, `metrics`, `workflow`, MCP `dashboard`, sonde Windows Registry `winreg` pour App), + liste `help` complète (sans troncature `20` lignes) | **Aucune** |
| `/gravity-architect` *(vide)* | Hook `PreInvocation` `0-token` (`terminate` + `user_markdown`, `invocationNum == 0`) → `atelier_status.py` | État consultatif atelier (`0` écriture) : specs actives, `tasks/` par vague, état Bridge RO (`?mode=ro`), alertes hygiène, actions suggérées | **Aucune** |
| `/gravity-architect "<instruction>"` | `pre_invocation_metrics.py` + `cli.py start` + skill `gravity-architect` | Démarre session Gravity/metrics (`invocationNum == 0`, jamais d'écrasement si capture ouverte pour `cid`), label explicite nettoyé `NFKD` (`4-5` mots clés) issu de `<instruction>`, puis lance le cycle 4 phases | **Oui** *(auto-start idempotent, clôture en fin de Validation)* |

- Sous-commandes maintenance `gravity-architect` conservées : `init`, `add`, `sync`, `status`, `archive`, `audit` (jamais auto-démarrées en capture metrics).
- Compatibilité Windows `hooks.json` : `"python3"` conservé dans les sources ; `install.py` + `fix_python_cmd()` (`validate.py`) réécrivent pour Windows sur la copie installée dans `gravity` et `gravity-architect`.

---

## 3. Migration `handoffs` → `tasks` & Granularité / Ancres (Décisions 2 & 3)

- **Renommage UX/atelier (`tasks/`) :** `handoffs/`, `handoffs/archive/`, `handoffs/_TEMPLATE.md` et `AUTO:START:project-handoffs:` deviennent **`tasks/`**, **`tasks/archive/`**, **`tasks/_TEMPLATE.md`** et **`AUTO:START:project-tasks:`**, **sans rétrocompatibilité** post-cutover Cycle 1.
- **Couche protocole interne préservée :** `bridge.db` conserve `msg_type IN ('question', 'handoff', 'info')` et `gravity-metrics` conserve `bridge_handoff` pour ne pas casser les bases SQLite et historiques existants.
- **Granularité atomique & ancres hybrides obligatoires :**
  - Chaque `task` vise `1` objectif atomique et au plus **`5` fichiers code** hors tests et docs (au-delà, scinder en vagues successives).
  - Chaque modification est pointée par une **ancre hybride** `chemin/fichier :: symbole/section (~Ldébut-Lfin)` + action exacte.
  - En phase Planification, le repérage des ancres est délégué à un sous-agent `research` léger pour préserver le contexte racine d'Architect.

---

## 4. Machine à états 4 phases, Vagues parallèles & Barrière `batch_id` (Décisions 4 & 6)

```text
/gravity-architect "<instruction>" [auto-start metrics + label explicite]
  ├─ Phase 1 CONCEPTION     (interactif) : research RO -> /grill-me (ask_question 1/1) -> /plan -> spec `validated`
  ├─ Phase 2 PLANIFICATION  (interactif) : ancres `research` -> N `tasks/` -> `core/waves.py` -> 1 checkpoint `Proceed`
  ├─ Phase 3 PRODUCTION     (100 % auto) : boucle Vague W -> Bridge `batch_id` + `/gravity-workflow` -> mini-checkpoint `dev`
  └─ Phase 4 VALIDATION     (100 % auto) : `verify_commands` -> commit/push `dev` -> archive -> docs écosystème -> réinstall -> récap -> `cli.py archive`
```

1. **Validateur déterministe de vagues (`core/waves.py` + `--check-waves`) :** vérifie *fail-closed* avant confirmation :
   - Exclusivité dépôt : `<= 1` task par `target_project` dans une même vague.
   - Disjonction fichiers : `target_files` disjoints au sein d'une vague.
   - DAG acyclique strict : toute dépendance dans `depends_on` appartient à `wave < wave(task)`.
   - Ancres hybrides présentes et `<= 5` fichiers code par task.
2. **Checkpoint unique de Planification :** 1 seul artefact Plan de Production (`RequestFeedback=True` / bouton `Proceed`, ou `1` `ask_question` CLI) approuve l'exécution autonome de toutes les vagues + clôture `dev` (hors `main`/tag). Tout échec/blocage stoppe immédiatement en *fail-closed*.
3. **Barrière `batch_id` & verrou dépôt (`gravity-bridge`) :**
   - `threads` ajoute `batch_id` et `callback_mode` (`"per_thread"` | `"on_batch_complete"`). `1` seul réveil consolidé réveille l'atelier quand tous les fils du `batch_id` sont `done` ; tout `close=False` ou erreur déclenche un **callback immédiat *fail-fast***.
   - `claim_next_job()` verrouille à `1` job `outbound` (`msg_type="handoff"`) actif (`claimed|dispatched`) par `target_workspace` — jamais sur `callback` — avec TTL stale `dispatched` + annulation `manage_thread` anti-deadlock.
   - `gravity-bridge/plugin/rules/AGENTS.md` et `sidecar_relay.py:build_callback_prompt()` autorisent explicitement l'enchaînement Vague W → Vague W+1 pré-approuvé (`depth == 0`), tout en verrouillant `depth >= 1` (`0` sous-dispatch).
4. **Mini-checkpoint inter-vagues & frontière Validation (Décision 6) :**
   - Si un dépôt est réutilisé en Vague W+1 : Validation exécute ses vérifs et crée un **commit local sur `dev` (sans push)** avant de dispatcher W+1.
   - Lecture seule stricte préservée sur les dépôts suivis : Production met à jour code + docs dépôt (`README.md`, `SKILL.md`, `CHANGELOG.md`) ; Validation exécute `verify_commands` (`projects.json`), `git commit` + `git push origin dev` (jamais `main`/tag), archive `specs/` + `tasks/`, met à jour `ECOSYSTEM.md` + `tracking/projects/*.md`, exécute `post_commit_install_cmd` en fin de Validation uniquement, affiche le récapitulatif et clôt `cli.py archive <cid>` (sans `--force`).

---

## 5. Caveman sans « téléphone arabe » & Mini-suivi orchestrateurs (Décision 5)

- **Passage par référence (zéro téléphone arabe) :** Bridge transmet le chemin exact de `tasks/<...>.md` + profil `/gravity-workflow` + `batch_id` sans re-résumer l'énoncé. La prose des tasks est en Caveman dense ; les chemins, ancres (`:: (~L)`), invariants, critères et commandes restent **strictement intacts**.
- **Orchestrateurs cibles (`caveman ultra`) & mini-suivi :** aucune narration superflue ; 1 ligne par jalon (`[START]`, `[PLAN]`, `[BUILD]`, `[REVIEW]`, `[APPLY_DEV]`, `[DONE]` ou `[BLOCKED] <cause>`), `0` `ask_question` (`reply_thread(..., close=False)` si blocage), retour structuré compact (`file_refs <= 20`, `0` commit/push/tag).
- **Fiabilisation `review_pipeline.py` :** sur verdict `PASS`, l'orchestrateur cible applique `last_verified.patch` sur `dev`, re-vérifie `dev` et nettoie le worktree résiduel (best-effort) avant `reply_thread(..., close=True)`.

---

## 6. Intégrité `AGENTS.md` & Dogfooding (Décision 7)

1. **Contrôle statique croisé (`audit_ecosystem.py`, `/gravity doctor`, `sync_tracking.py --check`) :** budgets individuels (`AGENTS.md <= 2 500 o`, `rules/AGENTS.md <= 600 o`, `SKILL.md` plafonné) + budget cumulé des `AGENTS.md` chargés ensemble, parité hash repo vs `~/.gemini/config/plugins/` (`--check-installed`), validité des liens relatifs, détection de contradictions connues inter-règles (ex. Bridge vs Architect).
2. **Règle dogfooding stricte :** aucune réinstallation (`ecosystem_install.py --update`) en milieu de vague sur un plugin Gravity actif ; réinstallation uniquement en clôture finale de Validation.
3. **Evals comportementaux manuels (`gravity-workflow/plugin/evals/`) :** mini-suite rejouable vérifiant `gravity-studio/AGENTS.md` (refus édition directe dépôt suivi, refus `push main`/tag auto, checkpoint unique Planification, arrêt *fail-closed*, passage par référence).

---

## 7. Portabilité multi-machines & Export Drive (Décision 8)

- **Dépôt Git privé `gravity-studio` :** versionne `AGENTS.md`, `ECOSYSTEM.md`, `projects.json`, `specs/`, `tasks/`, `tracking/`, `audits/`, `archives/`, `templates/` (`tracking/snapshots/` reste gitignoré).
- **Commandes `/gravity export` & `/gravity import` (`gravity/plugin/core/bundle.py`) :**
  - Exporte un ZIP horodaté des données portables de `$GRAVITY_HOME` : `metrics/data/`, `metrics/reports/`, `METRICS.md`, `ignored.json`, `bridge.db` copié à chaud via `sqlite3.backup()`, `workflow/workspaces/*/profile.json`, `architect/ateliers.json`.
  - Exclut strictement les états locaux/transitoires : `*.lock`, `core/modules.json`, `workflow/live_workspaces.json`, `metrics/session_meta.json`, logs bruts.
  - Cible un dossier Drive local configuré (`$GRAVITY_HOME/core/sync.json`) et/ou téléversement via le plugin `gdrive` déjà installé ; `/gravity import` remappe les chemins locaux et vérifie les checksums (option `--dry-run`).

---

## 8. Acquis consolidés, Budgets & Cutover Cycle 1 (Décision 9)

- **Acquis intégrés des 2 specs `superseded` (`2026-11-24-docs-templates-ecosystem-integrity`, `2026-11-24-gravity-bridge-workflow-profile`) :**
  - Correctifs documentaires `DOC-01..15`, alignement templates `TPL-02..10`, contrôles intégrité `INT-01..09` (`ui.mode` unifié `{none, core, transition-sidecar, transition-mcp, mcp-app}`, `plugin.json` 9 champs + `suggestedPrompts <= 100 c` en erreur bloquante, BOM/LF/chemins machine/liens relatifs, `--check-installed`, drift `_TEMPLATE.md`).
  - Fix des 2 tests `dev` cassés : `test_architect_discovery_precedence_and_code_audit_isolation` (`gravity`) et `test_markdown_view_no_loop_on_gt_entities` (`gravity-metrics`).
  - Paramètre Bridge `workflow` (`standard` défaut sur `handoff`, fail-closed `question`/`info`, ligne 1 `[GRAVITY-BRIDGE |`, rappel `file_refs <= 20`).
  - Correctifs `gravity-workflow` (`AUD-03-03` lecture vs mutation dans `policy/python_ast.py`) et `gravity-metrics` (`AUD-03-01` `dup_groups_map`, `AUD-03-05` jalons 4 phases/vagues, isolation `ANTIGRAVITY_BRAIN_DIR` dans `validate.py`, `NFKD` + `_GRAVITY_LEADING_AXES_RE`).
- **Contrainte budgets Hot/Skills :** `gravity-workflow/SKILL.md` (`5 996/6 000 o`), `gravity-architect/SKILL.md` (`5 926/6 000 o`), `gravity-bridge/SKILL.md` (`3 441/3 500 o`), `gravity-metrics/rules/AGENTS.md` (`560/600 o`), `gravity-studio/AGENTS.md` (`2 475/2 500 o`) imposent compaction et déport vers `references/`.
- **Cutover Cycle 1 (post-réinstall en fin de Validation) :**
  1. Conserver `handoffs/` et `AUTO:START:project-handoffs:` intacts durant Vagues 1–2 (dogfooding avec le plugin installé).
  2. Après `ecosystem_install.py --update` final : déplacer `handoffs/archive/*` → `tasks/archive/`, supprimer `handoffs/`, basculer `AUTO:START:project-handoffs:` → `AUTO:START:project-tasks:` dans `tracking/projects/*.md`, compacter `gravity-studio/AGENTS.md` (`<= 2 500 o`), exécuter `sync_tracking.py`, puis initialiser le dépôt Git privé `gravity-studio`.

---

## 9. Impacts, Invariants & Plan de Vagues

- **Contrôle effectué contre :** [`templates/repo-standard.md`](../templates/repo-standard.md), [`tracking/antigravity/IMPACT.md`](../tracking/antigravity/IMPACT.md) et les 5 fiches [`tracking/projects/`](../tracking/projects/).
- **Invariants communs :** `dev` seul (`0` commit/push/tag côté cible), `100 %` stdlib Python 3.10+, UTF-8 sans BOM, LF, `"python3"` dans les manifests source, `tests/` isolés `TemporaryDirectory` (`0` accès `~/.gemini/`), `0` fuite chemin machine.

| Vague | Task | Dépôt | Dépendances | Profil |
|---|---|---|---|---|
| **1** | [`2026-11-24-w1-gravity-overview.md`](../tasks/2026-11-24-w1-gravity-overview.md) | `gravity` | `—` | `standard` |
| **1** | [`2026-11-24-w1-workflow-autonomy-fix.md`](../tasks/2026-11-24-w1-workflow-autonomy-fix.md) | `gravity-workflow` | `—` | `standard` |
| **1** | [`2026-11-24-w1-bridge-workflow-autonomy.md`](../tasks/2026-11-24-w1-bridge-workflow-autonomy.md) | `gravity-bridge` | `—` | `standard` |
| **1** | [`2026-11-24-w1-metrics-lifecycle-fix.md`](../tasks/2026-11-24-w1-metrics-lifecycle-fix.md) | `gravity-metrics` | `—` | `standard` |
| **1** | [`2026-11-24-w1-architect-tasks-waves.md`](../tasks/2026-11-24-w1-architect-tasks-waves.md) | `gravity-architect` | `—` | `standard` |
| **2** | [`2026-11-24-w2-gravity-export-integrity.md`](../tasks/2026-11-24-w2-gravity-export-integrity.md) | `gravity` | `w1-gravity-overview` | `standard` |
| **2** | [`2026-11-24-w2-bridge-wave-barrier.md`](../tasks/2026-11-24-w2-bridge-wave-barrier.md) | `gravity-bridge` | `w1-bridge-workflow-autonomy` | `standard` |
| **2** | [`2026-11-24-w2-architect-ux-0token.md`](../tasks/2026-11-24-w2-architect-ux-0token.md) | `gravity-architect` | `w1-architect-tasks-waves` | `standard` |
| **2** | [`2026-11-24-w2-metrics-wave-analytics.md`](../tasks/2026-11-24-w2-metrics-wave-analytics.md) | `gravity-metrics` | `w1-metrics-lifecycle-fix` | `standard` |
| **2** | [`2026-11-24-w2-workflow-studio-evals.md`](../tasks/2026-11-24-w2-workflow-studio-evals.md) | `gravity-workflow` | `w1-workflow-autonomy-fix` | `standard` |
