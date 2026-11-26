# Task — `gravity` : Design system adaptatif & Vue Cockpit `En direct`

- **Vague :** `3`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-25-w2-gravity-mcp-server-and-validate`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-25-unified-metrics-live-dashboard.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Poser les fondations UI/UX de l'interface unifiée (`styles.py` + `charts_js.py`) et construire l'onglet prioritaire **En direct** (`live_views_js.py`) : mise en page responsive 1 colonne en panneau latéral (`aux_pane`, zéro scroll horizontal) / 2 colonnes en pleine page (`global`), cartes agents groupées par statut (`Actifs`, `En attente`, `Terminés`), jauges contexte, badges dépôt canonique (`Atelier` vs `Code`), panneau dépliable `Activité récente` et progression workflow.

## Décisions figées
- **Zéro `innerHTML` / `http(s)://` / `window.confirm|alert|prompt` :** 100 % création DOM via `el()`, `svgEl()`, `clearNode()`.
- **Budget HTML strict (`validate.py`) :** conserver le bundle HTML total nettement sous `MCP_HTML_MAX_BYTES = 200 KiB` (viser `< 140 KiB` après Vague 4).
- **Exemption monolithes `audit_ecosystem.py` :** garder tous les nouveaux modules JS/CSS directement sous `plugin/mcp/ui/*.py` (profondeur exacte).
- **Composants réutilisables (`charts_js.py`) :** jauges de contexte (`>128k` alerte ambre, `>200k` critique rouge), barres horizontales empilées tokens utiles vs cache vs thinking, sparklines latence/tendance, badges statut & dépôt (`Atelier` vs `Code`), formatters français clairs (`fmtTokens`, `fmtDuration`, `fmtPct`, zéro sigle cryptique).
- **Cockpit `En direct` (`live_views_js.py`) :**
  - Sélecteur de session active (auto-sélection sur la plus récente) + contrôle Live (Pause/Reprendre, indicateur de fraîcheur).
  - Bandeau santé technique : tokens utiles, cache hit %, pic contexte, nb agents actifs, erreurs, bouton d'action rapide `Enregistrer` / `Mettre à jour`.
  - Bloc progression `workflow` fusionné (étape courante, barre de progression, profil actif) si un workflow tourne sur le workspace.
  - Cartes agents groupées (`Actifs` / `En attente` / `Terminés`) : rôle, modèle, dépôt canonique (`Atelier` vs `Code`), tâche `plan.json` + dernier outil, jauge contexte, tokens/cache, durée.
  - Panneau dépliable `Activité récente` (derniers tool calls + messages `swarm/board.jsonl`).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/mcp/ui/styles.py` *(code)*
  - `plugin/mcp/ui/charts_js.py` *(nouveau, code)*
  - `plugin/mcp/ui/live_views_js.py` *(nouveau, code)*
  - `plugin/mcp/widget_html.py` *(code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** `plugin/mcp/ui/metrics_views_js.py` (Vague 4), `plugin/mcp/ui/views_js.py` / `app_js.py` (Vague 4), `../gravity-metrics/*`.

## Ancres exactes
- `plugin/mcp/ui/styles.py::WIDGET_CSS (~L1-L420)` — *design system moderne Antigravity (dark/light `--color-*`), grilles adaptatives `@container`/media query (`aux_pane` 1 col sans overflow-x vs `global` 2 col Maître/Détail), cartes agents, jauges contexte, badges `atelier`/`code`, toasts & confirmations inline.*
- `plugin/mcp/ui/charts_js.py::fmtTokens (~L1-L260)` — *helpers SVG/DOM réactifs (`renderContextGauge`, `renderStackedBars`, `renderWorkspaceBreakdown`, `renderMetricKpiCard`, formatters lisibles).*
- `plugin/mcp/ui/live_views_js.py::renderLiveView (~L1-L340)` — *rendu complet du Cockpit `En direct` (sélecteur session, bandeau santé + workflow, cartes agents par statut, panneau dépliable `Activité récente`).*
- `plugin/mcp/widget_html.py::render_dashboard_html (~L8-L39)` — *importer et injecter `CHARTS_JS` et `LIVE_VIEWS_JS` dans l'IIFE du document HTML (en préparant `renderLiveView` disponible pour Vague 4).*
- `CHANGELOG.md` — *entrée `[Unreleased]` produite en worktree.*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF.
- Zéro `innerHTML`, `http://`, `https://`, `window.confirm`, `window.alert`, `window.prompt` dans tout `plugin/mcp/ui/*.py`.
- `render_dashboard_html()` valide syntaxiquement en JavaScript et `< 200 KiB`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `render_dashboard_html()` génère un HTML valide sans erreur JS, sans `innerHTML`/`http(s)://`/`window.confirm`, et `< 200 KiB`.
- [ ] `charts_js.py` et `live_views_js.py` exposent des fonctions DOM pures testées sur les cas actifs/attente/terminés/vide.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Fichiers modifiés/créés, taille exacte en octets de `render_dashboard_html()`, résultat des 3 vérifications et confirmation `CHANGELOG.md`.
