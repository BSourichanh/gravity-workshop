# Task — `gravity` : Vue `Historique` 3 Étages, App Wiring & Tests UI

- **Task ID :** `TASK-UX-36`
- **Spec ID :** `SPEC-UX-12`
- **Spec source :** `specs/2026-12-04-dashboard-ux-refonte-v2.md`
- **Acceptance Criteria Covered :** `AC-2`, `AC-4`, `AC-5`
- **Date / Statut :** `2026-12-04` — `done`
- **Vague :** `3`
- **Nom de vague :** `Vue Historique 3 Étages, App Wiring & Tests UI`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-04-w1-metrics-autorecord-and-workspace-filter`, `2026-12-04-w2-gravity-ui-design-system-and-session`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Finaliser la refonte UX sur la vue `Historique` (`metrics_views_js.py`), le routage/état (`app_js.py`) et les liens profonds de `Projets` (`views_js.py`) en alignant l'interface sur la hiérarchie validée à 3 étages (`Workspace` → `Onglets` → `Dépôt`) sans `À enregistrer`, `Ignorées`, badge `Atelier`/`Code` ni prix USD.

## Décisions figées
- Décision 1 : Suppression UI complète de `À enregistrer`, `Enregistrer`, `Tout enregistrer`, `Ignorées`, `Ignorer`/`Réactiver`, et de la portée de purge `ignored` (remplacée par `Sessions de <workspace>` + `Historique complet`), ainsi que du badge compteur `pending` sur l'onglet `Historique` dans la topbar.
- Décision 2 : Structuration stricte de `Historique` en **3 étages** : (1) **`Workspace`** en tête (workspace courant par défaut, liste des workspaces sans « Tous les workspaces » ni dépôts) + compteur + `METRICS.md` / `Maintenance ⋯`, (2) sous-onglets **`Sessions (N)` · `Synthèse` · `Audits (M)`**, (3) filtre **`Dépôt`** en dessous (**`Tous les dépôts`** par défaut) sur les 3 sous-onglets + recherche `/`, tri et `Comparer A/B`.
- Décision 3 : Liste groupée Linear, `Synthèse` recalculée en tokens (`Par Modèle`, `Par Mode`, `Par Dépôt`) sans prix USD, et `Slide-Over` sticky avec pile `← Retour` et action `Supprimer` simple.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/mcp/ui/metrics_views_js.py` *(code)*
  - `plugin/mcp/ui/app_js.py` *(code)*
  - `plugin/mcp/ui/views_js.py` *(code)*
  - `tests/test_ui_live_and_charts.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/dashboard/providers/*`, `plugin/mcp/server.py` (Vague 1), `styles.py` / `charts_js.py` / `live_views_js.py` (Vague 2).

## Ancres exactes
- `plugin/mcp/ui/metrics_views_js.py (~L89-L112, ~L158-L221, ~L250-L260, ~L274-L450)` — *retirer `_renderPendingCard`, `_renderPendingBanner`, `À enregistrer`, `Ignorées`, `Ignorer`/`Réactiver` et prix USD ; implémenter la vue `Historique` 3 étages (`Workspace` → `Sessions | Synthèse | Audits` → `Dépôt`), la `Synthèse` tokens (`Par Modèle`/`Par Mode`/`Par Dépôt`), le `Slide-Over` sticky avec pile `← Retour` + `Supprimer` et purge `workspace`/`history`*
- `plugin/mcp/ui/app_js.py (~L7, ~L197-L220, ~L259-L335)` — *stocker `metricsWorkspace` & `metricsRepo`, appeler `gravity_get_metrics_state({workspace, repo, ...})`, retirer le badge `pending` sur `Historique`, gérer la pile `← Retour` dans `renderSlideOver`*
- `plugin/mcp/ui/views_js.py (~L116-L153)` — *brancher `Voir sessions` sur `(workspace, repo)` et harmoniser les badges `.g-chip` sur `Projets`/`Système`*
- `tests/test_ui_live_and_charts.py` — *vérifier côté Node/DOM l'absence de `À enregistrer`/`Ignorées`/`Atelier`/`Code`/prix USD, la hiérarchie 3 étages `Historique`, la sélection `Workspace`/`Dépôt` et le `Slide-Over` avec `← Retour`*
- `CHANGELOG.md (~L1-L40)` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev` (`../gravity`), 0 `innerHTML` / `eval` / URL externe, typographie `>= 12px`, `< 800 L`/fichier `.py`, `render_dashboard_html()` sans erreur sous `validate.py --strict`, UTF-8 sans BOM, LF.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `Historique` sans `À enregistrer` ni `Ignorées`, organisé en 3 étages (`Workspace` → Onglets → `Dépôt` avec `Tous les dépôts` par défaut), 100 % tokens et `Slide-Over` avec `← Retour` (`AC-2`, `AC-4`, `AC-5`).
- [ ] Suite complète `tests/test_ui_live_and_charts.py` et `validate.py --strict` verte.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check --repos gravity && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests DOM/Node ajoutés et résultat exact des vérifications.
