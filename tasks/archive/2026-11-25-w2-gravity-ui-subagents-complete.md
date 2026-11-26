# Task — `gravity` : UI complète sous-agents (`En direct` & `Métriques`)

- **Vague :** `2`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-25-w1-gravity-live-subagents-backend`
- **Profil workflow :** `quick`
- **Spec source :** `specs/2026-11-25-dashboard-complete-subagent-tracking.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Mettre à jour le rendu DOM de `open_gravity_dashboard` (`../gravity`) pour exploiter les données complètes de Vague 1 :
1. **Onglet `En direct` (`live_views_js.py`) :** conserver la vue par statuts enrichie en 4 groupes distincts (`Actifs`, `En attente`, `Erreurs`, `Terminés`), afficher **tous** les agents terminés sans aucune troncature (bloc repliable au clic si liste longue), et enrichir chaque carte avec badge de source (`Racine`, `Swarm`, `Subagent`, `Workflow`), filiation (`↳ parent` + profondeur `N<depth>`), appels `LLM`/`Outils`, durée et erreurs.
2. **Tiroir Détail Session `Métriques` (`metrics_views_js.py`) :** supprimer `agents.slice(0, 30)`, corriger la lecture de schéma (`ag.model || primaryByModel(ag.by_model)`, `ag.tool_calls_total ?? ag.tool_calls`), compléter `ROLE_LABELS_FR` (`orchestration`, `discovery`, `build`, `verification`, `other`) et afficher source, filiation, statut (`Terminé`/`Erreur`/`Interrompu`), durée, anomalies et coût secondaire.

## Décisions figées
- **Factorisation UI (`charts_js.py`) :** mutualiser les helpers compacts (résolution modèle dominant `by_model`, total outils `tool_calls_total ?? tool_calls`, badge `source`, libellé filiation `↳ parent · N<depth>`) entre `live_views_js.py` et `metrics_views_js.py` pour garder le bundle HTML compact.
- **Zéro troncature des `Terminés` (`live_views_js.py`) :** rendre 100 % des agents `done` ; si `done.length > 6`, proposer un repli/dépli CSS/DOM au clic sur l'en-tête du groupe (ou bouton `Tout afficher/Replier`) sans jamais supprimer d'agent du DOM ou du comptage.
- **Séparation `Erreurs` (`live_views_js.py`) :** extraire `status === "error"` hors du groupe `Actifs` vers son propre groupe `Erreurs` affiché avec priorité visuelle si non vide.
- **Compatibilité tests mockés (`test_mcp_server.py`) :** conserver le fallback `ag.model` et `ag.tool_calls` lorsque `by_model`/`tool_calls_total` ne sont pas fournis.
- **Budget HTML (`validate.py` & `test_ui_live_and_charts.py`) :** zéro `innerHTML`/`http(s)://`/`window.confirm|alert|prompt` ; relever le seuil souple de `test_ui_live_and_charts.py` de `130 * 1024` à `150 * 1024` (toujours largement sous `MCP_HTML_MAX_BYTES = 200 * 1024`).
- **Clôture `CHANGELOG.md` :** ajouter une entrée consolidée sous `## [Unreleased]` couvrant W1 + W2 dans ce worktree.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/mcp/ui/charts_js.py` *(code)*
  - `plugin/mcp/ui/live_views_js.py` *(code)*
  - `plugin/mcp/ui/metrics_views_js.py` *(code)*
  - `plugin/mcp/ui/styles.py` *(code)*
  - `tests/test_ui_live_and_charts.py` *(test, non-code)*
  - `tests/test_mcp_server.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` consolidée W1+W2 en worktree, non-code)*
- **Exclu :** `plugin/dashboard/providers/*` (Vague 1), `../gravity-metrics/*`.

## Ancres exactes
- `plugin/mcp/ui/charts_js.py::fmtTokens (~L1-L266)` — *ajouter helpers partagés `resolveAgentModel`, `resolveAgentToolCalls`, `renderSourceBadge`, `renderFiliationLabel`.*
- `plugin/mcp/ui/live_views_js.py::_renderAgentCard (~L136-L174)` — *afficher badge source (`Racine`/`Swarm`/`Subagent`/`Workflow`), filiation (`↳ parent` + `N<depth>`), appels `LLM`/`Outils`, erreurs et statut exact.*
- `plugin/mcp/ui/live_views_js.py::_renderAgentGroupsPanel (~L176-L197)` — *4 groupes `Actifs`, `En attente`, `Erreurs`, `Terminés` avec liste complète des terminés (repliable si longue).*
- `plugin/mcp/ui/live_views_js.py::renderLiveView (~L252-L364)` — *adapter résumé bandeau (compteur `Erreurs` distinct + état vide propre lorsque aucune session en cours).*
- `plugin/mcp/ui/metrics_views_js.py::ROLE_LABELS_FR (~L6-L10)` — *ajouter `orchestration`, `discovery`, `build`, `verification`, `other`.*
- `plugin/mcp/ui/metrics_views_js.py::_renderSessionDetailDrawer (~L256-L402)` — *supprimer `agents.slice(0, 30)` (`~L333`), corriger `model`/`tool_calls_total`, ajouter source, filiation, statut (`Terminé`/`Erreur`/`Interrompu`), durée, anomalies et coût discret.*
- `plugin/mcp/ui/styles.py::WIDGET_CSS (~L1-L703)` — *styles compacts pour badges source (`root`/`swarm`/`subagent`/`workflow`), badge `error`, filiation `↳` et toggle repliable `Terminés` (sans overflow horizontal en `aux_pane`).*
- `tests/test_ui_live_and_charts.py (~L163-L257)` — *tester rendu DOM des 4 groupes Live, filiation/source/LLM+Outils, > 30 agents sans coupe + `by_model`/`tool_calls_total` dans Détail Métriques, et relever le seuil test HTML à `150 * 1024`.*
- `tests/test_mcp_server.py (~L1000-L1030)` — *vérifier compatibilité du mock existant et enrichir/tester un agent schéma rapport (`by_model` + `tool_calls_total`).*
- `CHANGELOG.md (~L6-L14)` — *entrée `[Unreleased]` consolidée W1+W2 produite en worktree.*

## Invariants à respecter
- Branche **`dev`**, 100 % stdlib Python 3.10+, UTF-8 sans BOM + LF.
- Zéro `innerHTML`, `http://`, `https://`, `window.confirm`, `window.alert`, `window.prompt` dans `plugin/mcp/ui/*.py`.
- Bundle `render_dashboard_html()` syntaxiquement valide en JS et `< 150 KiB` (strict `< 200 KiB`).
- Fichiers Python `< 800` lignes (`audit_ecosystem.py`).

## Critères d'acceptation & Vérifications obligatoires
- [ ] `En direct` affiche les 4 groupes (`Actifs`, `En attente`, `Erreurs`, `Terminés`), 100 % des terminés sans coupe, source, filiation et appels LLM/Outils.
- [ ] Détail Session (`Métriques`) affiche tous les agents retournés (`> 30` testés), avec modèle (`by_model`), total outils (`tool_calls_total`), rôle traduit, source, filiation et statut exact.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, taille exacte en octets de `render_dashboard_html()`, résumé des tests DOM/unitaires ajoutés et résultat exact des 3 vérifications + confirmation `CHANGELOG.md`.
