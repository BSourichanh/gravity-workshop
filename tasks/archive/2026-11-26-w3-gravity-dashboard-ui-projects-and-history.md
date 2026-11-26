# Task — `gravity` : Vues Projets/Vagues, Historique/Slide-over, Système & Tests

- **Vague :** `3`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-26-w2-gravity-dashboard-ui-core-and-live`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-26-gravity-dashboard-ui-redesign-v2.md`
- **Date / Statut :** `2026-11-26` — `done`

---

## Contexte & Objectif
Achever la refonte UI/UX sur les vues `Projets` (`views_js.py`), `Historique` (`metrics_views_js.py`) et `Système` (`views_js.py`), en connectant la navigation croisée Projet ↔ Sessions ↔ Agents, en affichant les vagues/tasks/Git/WIP, en déplaçant les détails de session et audits agents dans le tiroir **slide-over** (réutilisant `renderAgentTree` + Inspecteur de Vague 2), en nettoyant le code mort, et en livrant la couverture tests complète + `CHANGELOG.md`.

## Décisions figées
- `Projets` (`renderArchitectView`) supprime le SVG redondant (`renderArchitectSvgChart`) et `renderWorkflowView` mort ; chaque carte projet expose état Git (`main`/`dev`/installé/WIP), compteurs `specs`/`tasks`/`audits`, bouton `Ouvrir fiche` et cross-link `Voir sessions` (`navigateTo("metrics", { metricsProject: p.id })`).
- `Historique` (`renderMetricsUnifiedView`) simplifie la hiérarchie à 2 niveaux (`Sessions` | `Synthèse & Audits`), filtre par dépôt touché (`workspaces`), enrichit les cartes sessions (`agents`, `max_depth`, `workspace_share_pct`, `current_phase`) et ouvre le détail session + audits agents en **slide-over** (`#g-slideover`).
- `CHANGELOG.md` reçoit son entrée `## [Unreleased]` directement dans ce worktree.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/mcp/ui/views_js.py` *(code)*
  - `plugin/mcp/ui/metrics_views_js.py` *(code)*
  - `tests/test_mcp_server.py` *(test, non-code)*
  - `tests/test_ui_live_and_charts.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree, non-code)*
- **Exclu :** `plugin/dashboard/providers/*`, `plugin/mcp/server.py`, `plugin/scripts/validate.py`, aucun `git commit`/`push`/`tag`.

## Ancres exactes
- `plugin/mcp/ui/views_js.py::VIEWS_JS (~L1-L579)` — supprimer le doublon `fmtPct` et le code mort `renderWorkflowView` / `renderArchitectSvgChart` ; refondre `renderArchitectView` (**Projets** : grille cartes dépôts Git/WIP/vagues + cross-link `Voir sessions`, sous-onglets `Vagues & Tasks` groupés par `wave` avec badges profil/dépendances, `Spécifications`, `Audits Code`) ; épurer `renderOverviewView` (**Système**) et `renderModuleView`.
- `plugin/mcp/ui/metrics_views_js.py::METRICS_VIEWS_JS (~L1-L696)` — refondre `renderMetricsUnifiedView` (**Historique** : `<select id="g-metrics-project">` alimenté par `workspaces`, 2 sous-onglets `Sessions` | `Synthèse & Audits`, bandeau `pending` cliquable, cartes sessions enrichies agents/profondeur/dépôts/phase, comparateur A/B, actions DIP `Mettre à jour` / `Éditer` / `Ignorer` / `Supprimer`) et déporter `renderSessionDetail` (avec `renderAgentTree` + Inspecteur + `toggle-aux-pane`) et lecteur `Audits Agents` dans le **slide-over**.
- `tests/test_mcp_server.py (~L144-L161, ~L903-L1055)` — vérifier les tokens requis du bundle HTML et mettre à jour le test DOM Node.js `test_metrics_ui_bundle_dom_renderers_and_actions` pour couvrir le nouveau rendu `Historique` + slide-over + `Projets`.
- `tests/test_ui_live_and_charts.py (~L275-L317)` — vérifier le budget final HTML `< 150 KiB`, les nouvelles classes CSS/symboles JS et la syntaxe complète `node --check`.
- `CHANGELOG.md (~L1-L25)` — ajouter sous `## [Unreleased]` (`### Changed` / `### Fixed`) la refonte UI/UX du dashboard unifié et les correctifs providers.

## Invariants à respecter
- Branche `dev` ; zéro `git commit`, `git push` ou `tag`.
- 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF `\n` ; HTML rendu `< 150 KiB`.
- Zéro `innerHTML`, `http://`, `https://`, `window.confirm`, `window.alert`, `window.prompt`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `Projets` affiche cartes dépôts (Git/WIP/compteurs + lien `Voir sessions` vers `Historique` filtré), `Vagues & Tasks` groupés par vague, `Spécifications` et `Audits Code`.
- [ ] `Historique` filtre les sessions par dépôt touché (`workspaces`), affiche le détail session (avec Arbre + Mini-frise + Inspecteur) et les audits en **slide-over** sans perdre le scroll de la liste.
- [ ] Bundle HTML final strictement `< 150 KiB` et `node --check` vert.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md`.
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Mode `caveman ultra` : fournir `last_verified.patch`, fichiers modifiés, taille HTML finale en octets, résultat exact des 3 vérifications et entrée `CHANGELOG.md`.
