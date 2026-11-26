# Suivi natif des tâches, vagues nommées et progression Live

- **Date :** 2026-11-25
- **Statut :** `superseded` *(archivé M2 `TASK-WS-01` — absorbé dans `SPEC-CORE-01` (`TASK-CORE-01b`, `TASK-CORE-02`), `SPEC-ARCH-01` (`TASK-ARCH-03a`) et `SPEC-WF-01` (`TASK-WF-03`) sur `refonte/socle`)*
- **Projets impactés :** `gravity` | `gravity-workflow` | `gravity-architect`
- **Tasks :**
  - [`2026-11-25-w1-gravity-architect-wave-names.md`](../../tasks/archive/2026-11-25-w1-gravity-architect-wave-names.md) *(superseded -> `TASK-ARCH-03a`)*
  - [`2026-11-25-w1-gravity-workflow-live-progress.md`](../../tasks/archive/2026-11-25-w1-gravity-workflow-live-progress.md) *(superseded -> `TASK-WF-03`)*
  - [`2026-11-25-w1-gravity-live-progress-backend.md`](../../tasks/archive/2026-11-25-w1-gravity-live-progress-backend.md) *(superseded -> `TASK-CORE-01b`)*
  - [`2026-11-25-w2-gravity-ui-live-progress.md`](../../tasks/archive/2026-11-25-w2-gravity-ui-live-progress.md) *(superseded -> `TASK-CORE-02`)*

---

## 1. Problème & Critères de succès
Dans l'onglet **En direct** du dashboard unifié `open_gravity_dashboard`, le bloc **Progression du workflow** reste figé sur `Étape : idle`, `Avancement : 0/8` (`0,0 %`) et des pilules `builder : idle | planner : idle | reviewer : idle`, même pendant ou après des vagues `/gravity-architect` actives, des runs `wave_runner.py`, `/swarm` ou des checklists `update_steps` :
1. **`0/8` hardcodé :** `state_writer.py`, `init_workspace.py` (`gravity-workflow`) et `workflow_provider.py` (`gravity`) initialisent `"progress": "0/8"` (hérité d'un ancien tutoriel `PROGRESS.md` à 8 étapes). Ni `wave_runner.py` ni `review_pipeline.py` ne passent `progress`, `wave_name`, `wave_id` ou la liste des tâches à `update_live_state()`.
2. **Mauvais workspace ciblé :** `live_provider.py` appelle `get_workflow_state(ws=ws)` sans repli sur `root_cwd`, lisant l'entrée MRU `gravity-studio` au lieu du dépôt courant ou de l'atelier racine non mis à jour par `wave_runner.py`.
3. **Sources natives ignorées :** `live_provider.py` n'agrège ni `tasks/*.md` de l'atelier, ni `swarm/plan.json` (`threads`/`tasks` nommés corrélés aux agents), ni les appels `update_steps` dans `transcript.jsonl`.
4. **Absence de nom explicite de vague :** `tasks/*.md`, `wave_plan_v1` et `atelier_status.py` n'exposent qu'un numéro (`Vague 1`) sans nom lisible (ex. `Fondation nommage vagues et progression backend`).

**Critères de succès mesurables :**
- Plus aucun faux `"0/8"` ni pilules `idle` mortes affichés lorsque aucune exécution workflow n'est en cours.
- Le nom de vague (`Nom de vague` optionnel dans `tasks/*.md`, propagé dans `wave_plan_v1`, `atelier_status.py` et `live_state.json`, ou dérivé automatiquement des titres/threads) est affiché explicitement.
- `wave_runner.py` et `review_pipeline.py` écrivent la vraie progression (`done/total`, `wave_id`, `wave_name`, `tasks[]`) à la fois sur l'atelier (`effective_ws`) et sur le dépôt cible (`repo_root`).
- `live_provider.py` (via un helper SRP `live_progress.py`) agrège les 4 sources par priorité (`workflow` actif, `tasks/*.md` atelier, `swarm/plan.json`, `update_steps` transcript) sans dérive `_CACHE_STATS["bytes_read"]`.
- L'UI **En direct** affiche une barre d'avancement réelle (`X/Y` et `%`) et une liste structurée compacte par vague/phase nommée (tâches, dépôt cible, statut, repliable au-delà de `8` éléments), sous le budget HTML `< 150 KiB` (`test_ui_live_and_charts.py`).

---

## 2. Capacités existantes vérifiées
- `gravity-architect/plugin/core/io_utils.py` et `waves.py` parsent déjà les métadonnées des tasks et exportent `wave_plan_v1` (`validate_waves`, `export_wave`).
- `gravity-workflow/plugin/observability/state_writer.py` écrit atomiquement `live_state.json` sous `$GRAVITY_HOME/workflow/workspaces/<slug>-<hash>/` et met à jour `live_workspaces.json`.
- `gravity/plugin/dashboard/providers/live_provider.py` lit incrémentalement `transcript.jsonl` et `swarm/plan.json`, et `live_views_js.py` rend déjà un bloc progression en DOM pur (`el()`, zéro `innerHTML`).

---

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A. Agrégation multi-sources complète (`gravity` + `gravity-workflow` + `gravity-architect`) + `Nom de vague` optionnel + vue structurée compacte** | Couvre 100 % des modes (`wave_runner.py`, `/swarm`, `update_steps`, atelier `tasks/*.md`), supprime `0/8` à la source et reste rétrocompatible | Touche 3 dépôts en 2 vagues, nécessite respect strict budgets lignes (`io_utils.py <= 650 L`, `live_provider.py < 800 L`) et HTML `< 150 KiB` | **Retenue** |
| B. Lecture seule dans `gravity` Core uniquement | Zéro changement `gravity-workflow` / `gravity-architect` | Laisse `wave_runner.py` bloqué à `0/8` dans `live_state.json` et sans `Nom de vague` | Rejetée |
| C. Correctif `gravity-workflow` seul | Modifie 1 seul dépôt | Ignore `update_steps`, `/swarm plan.json` et `tasks/*.md` de l'atelier | Rejetée |

---

## 4. Architecture retenue
1. **Nommage des vagues (`gravity-architect`, Vague 1) :**
   - `parse_artifact_file()` extrait le champ optionnel `- **Nom de vague :**` (`wave_name`, vide si absent) tout en maintenant `plugin/core/io_utils.py <= 650 L`.
   - `export_wave()` résout `wave_name` (champ explicite ou dérivation depuis les titres de la vague) et l'expose dans `wave_plan_v1` (`wave_name` + par tâche).
   - `atelier_status.py` conserve les clés `"Vague N"` dans `tasks_by_wave` (compatibilité tests), expose `wave_names` et affiche `**Vague N** — <nom>` si présent.
   - `plugin/templates/task-template.md` documente `- **Nom de vague :**` comme optionnel.
2. **Émission réelle de progression (`gravity-workflow`, Vague 1) :**
   - `state_writer.py` passe le défaut `"progress"` de `"0/8"` à `"0/0"`, ajoute `wave_id`, `wave_name`, `tasks` optionnels dans `update_live_state()` et `_default_state()`.
   - `init_workspace.py` (`mode="full"`) et `workspace-template/.agents/gravity-workflow/observability/live_state.json` sont alignés octet pour octet (`"0/0"`), tout en préservant `"3/8"` pour `mode="quickstart"` (`test_validators.py`).
   - `wave_runner.py` garde la signature 3-tuple de `load_wave_plan`/`resolve_wave_tasks`, lit/dérive `wave_name` depuis `wave_plan_v1`, maintient l'état des tâches (`pending` → `running` → `done`/`error`) et met à jour `progress` (`done/total`), `wave_id`, `wave_name`, `tasks[]` sur `effective_ws` (atelier) et `repo_root`.
   - `review_pipeline.py` met à jour le vrai `progress` (`1/4`..`4/4` ou `1/3`..`3/3` si planner sauté) et `tasks[]` à chaque étape.
3. **Agrégation multi-sources & fallback workspace (`gravity`, Vague 1) :**
   - `workflow_provider.py` passe le défaut à `"0/0"` et conserve `wave_id`, `wave_name`, `tasks` dans `_coerce_workflow_payload()`.
   - Nouveau module SRP `plugin/dashboard/providers/live_progress.py` (`< 350 L`, 0 incrément `_CACHE_STATS["bytes_read"]`) extrayant :
     - `update_steps` depuis `transcript.jsonl` (`pending`/`in_progress`/`done`/`skipped`/`failed`),
     - `swarm/plan.json` (`goal.title`, `threads[]`, `tasks{}` corrélés aux statuts agents),
     - `tasks/*.md` de l'atelier (`root_cwd` si `projects.json` présent : `wave`, `wave_name`, `title`, `target_project`, `status`),
     - `wf_state` (appelé avec `ws or root_cwd` et étendu dans `wf_slim`).
   - Produit un objet structuré `live["progress"]` (`available`, `source`, `title`, `progress`, `done`, `total`, `pct`, `groups[]` avec `{id, name, wave, status, done, total, items[]}`), inclus dans `sig_parts` sans relecture inutile.
4. **Rendu Cockpit compact (`gravity`, Vague 2) :**
   - `live_views_js.py` et `styles.py` (budget HTML total `< 150 KiB`) remplacent les pilules `idle` mortes et `0/8` par : barre d'avancement réelle (`X/Y` et `%`), badges contextuels uniquement si actifs (`Étape`, `Profil`, `Garde`), et liste structurée groupée par vague/phase nommée affichant chaque item (titre, dépôt cible optionnel, badge statut), automatiquement repliée via `<details>` au-delà de `8` éléments (`ui.progressOpen`).

---

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/gravity.md`](../../tracking/projects/gravity.md), [`tracking/projects/gravity-workflow.md`](../../tracking/projects/gravity-workflow.md) et [`tracking/projects/gravity-architect.md`](../../tracking/projects/gravity-architect.md) :
  - Branche **`dev`**, 100 % stdlib Python 3.10+, UTF-8 sans BOM + LF.
  - `gravity-architect/plugin/core/*.py <= 650 L` (`io_utils.py` actuellement `650 L` → compactage requis).
  - `gravity/plugin/dashboard/providers/*.py < 800 L` (`live_provider.py` actuellement `771 L` → extraction `live_progress.py`), 0 régression `_CACHE_STATS["bytes_read"]`, HTML `< 150 KiB` et zéro `innerHTML`/`http(s)://`/`window.confirm|alert|prompt`.
  - `gravity-workflow` : parité stricte `workspace-template/.../live_state.json == _render_live_state_json("full")`.

---

## 6. Découpage en tasks (vagues)
1. [`2026-11-25-w1-gravity-architect-wave-names.md`](../../tasks/archive/2026-11-25-w1-gravity-architect-wave-names.md) — *Vague 1 (`gravity-architect`, superseded -> `TASK-ARCH-03a`).*
2. [`2026-11-25-w1-gravity-workflow-live-progress.md`](../../tasks/archive/2026-11-25-w1-gravity-workflow-live-progress.md) — *Vague 1 (`gravity-workflow`, superseded -> `TASK-WF-03`).*
3. [`2026-11-25-w1-gravity-live-progress-backend.md`](../../tasks/archive/2026-11-25-w1-gravity-live-progress-backend.md) — *Vague 1 (`gravity`, superseded -> `TASK-CORE-01b`).*
4. [`2026-11-25-w2-gravity-ui-live-progress.md`](../../tasks/archive/2026-11-25-w2-gravity-ui-live-progress.md) — *Vague 2 (`gravity`, superseded -> `TASK-CORE-02`).*
