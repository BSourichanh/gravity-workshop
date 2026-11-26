# Task — `gravity` : UI Cockpit `En direct` structurée (vagues nommées & tâches)

- **Vague :** `2`
- **Nom de vague :** `Interface Cockpit Progression vagues et tâches`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-25-w1-gravity-live-progress-backend`
- **Profil workflow :** `quick`
- **Spec source :** `specs/archive/2026-11-25-live-workflow-tasks-waves-tracking.md`
- **Date / Statut :** `2026-11-26` — `superseded` *(absorbé dans `TASK-CORE-02`, M4, `SPEC-CORE-01`)*

---

## Contexte & Objectif
Le bloc **Progression du workflow** dans `live_views_js.py` affiche `0/8` et les pilules `builder : idle | planner : idle | reviewer : idle` même lorsque rien n'est actif, et ne montre ni les vagues nommées ni les tâches individuelles. Cette task met à jour la vue **En direct** pour afficher la progression réelle multi-sources (`live.progress` + repli `live.workflow`) dans une vue structurée compacte sous le budget HTML `< 150 KiB`.

## Décisions figées
- **Titre & rétrocompatibilité tests :** conserver le titre `"Progression du workflow"` dans le bloc rendu (`tests/test_ui_live_and_charts.py:158` asserte son existence avec `workflow` actif) et supporter le repli sur `live.workflow` lorsque `live.progress` n'est pas fourni.
- **Suppression du bruit mort :**
  - Si `live.progress` est absent/inactif et que `wf` est `idle` sans progression réelle (`progress` vide, `"0/0"` ou `"0/8"` sans nœud actif/done/fail), ne plus afficher de pilules `idle` mortes ni `0/8` (afficher un état neutre compact ou masquer le bloc si aucune progression ni session active).
  - N'afficher les pilules `nodes` (`planner`, `builder`, `reviewer`) que pour les rôles non vides et non `idle` (ou si `stage` workflow est actif).
- **Vue structurée compacte :**
  - Barre d'avancement réelle (`Avancement : X/Y` + `%` + source badge compact `Atelier`/`Workflow`/`Swarm`/`Étapes`) et badges profil/garde uniquement si `wf.available`.
  - Liste groupée par vague/groupe nommé (`groups[]`) : en-tête de groupe avec nom explicite et compteur `done/total`, puis lignes compactes par tâche/étape (`titre`, pilule `repo` optionnelle, badge statut `En cours`/`Terminé`/`En attente`/`Erreur`).
  - Repli automatique via `<details class="fold-panel">` si total des items `> 8` (état mémorisé dans `ui.progressOpen`), et responsive 1 colonne fluide en `aux_pane`.
- **Budget HTML critique (`<= 150 * 1024` octets = `153 600` o) :** l'HTML actuel mesure `140 223` o (marge `~13,1 KiB`). Garder les ajouts JS/CSS concis (`< 4 KiB`), sans aucun `innerHTML`, `http(s)://`, `window.confirm|alert|prompt`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/mcp/ui/live_views_js.py` *(code UI)*
  - `plugin/mcp/ui/styles.py` *(code CSS)*
  - `tests/test_ui_live_and_charts.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** `plugin/dashboard/providers/*` (Vague 1), `plugin/mcp/ui/metrics_views_js.py`, `plugin/mcp/ui/views_js.py`.

## Ancres exactes
- `plugin/mcp/ui/live_views_js.py::_renderLiveWorkflowBlock (~L87-L134, ~L295-L416)` — *remplacer le bloc figé par le rendu unifié `live.progress` / `live.workflow` : barre réelle, suppression pilules `idle` et `0/8`, groupes nommés + items avec dépôt/statut, `<details>` repliable si `> 8` items.*
- `plugin/mcp/ui/styles.py (~L462-L475)` — *ajouter styles compacts `.wf-bar`, `.wf-groups`, `.wf-group`, `.wf-item` adaptés `aux_pane` et `global`.*
- `tests/test_ui_live_and_charts.py (~L150-L286)` — *vérifier rendu `live.progress` (vagues nommées, tâches, repli `> 8` items), suppression pilules `idle` mortes quand inactif, rétrocompatibilité `wf` actif, et invariant `html_bytes < 150 * 1024`.*
- `CHANGELOG.md` — *ajouter entrée `[Unreleased]` pour Vagues 1 & 2 en worktree.*

## Invariants à respecter
- Branche **`dev`**, 100 % stdlib Python 3.10+, UTF-8 sans BOM + LF.
- Zéro `innerHTML`, `http(s)://`, `window.confirm|alert|prompt` dans le bundle HTML.
- Taille `render_dashboard_html()` strictement `< 150 * 1024` octets (`test_ui_live_and_charts.py`).

## Critères d'acceptation & Vérifications obligatoires
- [ ] L'onglet `En direct` affiche la barre réelle (`X/Y`, `%`) et les vagues/tâches avec nom explicite et statut.
- [ ] Zéro `0/8` ni pilules `idle` mortes lorsque rien n'est actif.
- [ ] Bundle HTML `< 150 * 1024` octets et 0 violation sécurité DOM.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, taille exacte en octets du bundle HTML (`render_dashboard_html()`), résumé des tests ajoutés/passés, résultat exact des 3 vérifications et confirmation de l'entrée `CHANGELOG.md`.
