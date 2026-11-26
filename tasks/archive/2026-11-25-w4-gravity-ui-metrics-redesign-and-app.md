# Task — `gravity` : Refonte sous-vues `Métriques` & contrôleur `app_js.py`

- **Vague :** `4`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-25-w3-gravity-ui-design-system-and-live`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-25-unified-metrics-live-dashboard.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Finaliser l'interface unifiée de `gravity` Core : implémenter les 3 sous-vues ergonomiques de l'onglet **Métriques** (`metrics_views_js.py`) centrées 100 % sur le coût technique des agents, rebrancher `views_js.py` et le contrôleur `app_js.py` (4 onglets `En direct | Métriques | Atelier | Système`, polling live 2 s avec `since_signature`, actions CLI en 1 clic avec confirmation inline, mise à jour DOM ciblée sans perte de scroll ni focus), et actualiser `docs/` + tests.

## Décisions figées
- **Sous-vues `Métriques` (`metrics_views_js.py`) :**
  1. **Vue d'ensemble technique :** KPIs techniques (Tokens utiles, Taux Cache Hit, Pression contexte & pics `>128k/200k`, Effort agents & parallélisme, Thinking/Compactions/Latence `p95`, Gaspillages & Erreurs), Répartition par Dossier/Workspace distinguant **Atelier (orchestration)** vs **Dépôts code cibles**, Répartition par Modèle, Répartition par Rôle/Catégorie.
  2. **Sessions (Maître/Détail en `global`, empilé sans scroll horizontal en `aux_pane`) :**
     - Bandeau/filtre « À enregistrer » + « Ignorées » + « Enregistrées » + recherche/tri par tokens/contexte/date/erreurs.
     - Fiche détail à 3 sous-onglets : **Synthèse technique** (inclut note discrète secondaire `$` en info de bas de fiche uniquement), **Agents & Outils** (cartes/lignes expansibles sans scroll horizontal, zéro sigle cryptique), **Diagnostic** (anomalies, rewinds, doublons, compactions, thinking, erreurs).
     - Boutons actions en 1 clic via `gravity_metrics_action` : **Enregistrer**, **Mettre à jour** (avec badge fraîcheur `+N appels`), **Éditer** (label/projet/note inline), **Ignorer/Restaurer**, **Supprimer** (confirmation inline deux clics, zéro `window.confirm`).
     - **Comparateur A/B** intégré : sélection de 2 sessions et tableau delta technique (tokens utiles, cache %, contexte max, appels, latence, erreurs, compactions).
  3. **Audits Agents :** liste et lecture complète en ligne via `gravity_read_audit` + ouverture `.md` via `toggle-aux-pane` si disponible.
- **Zéro toggle `2026/2027` :** retiré du header et des vues.
- **Contrôleur `app_js.py` :**
  - 4 onglets principaux (`live` | `metrics` | `architect` | `overview`) ; alias `workflow -> live`.
  - Polling `live` toutes les `2000 ms` quand `tab === "live"` et `document.visibilityState === "visible"` et non en pause, avec verrou `pollInFlight` et `since_signature`.
  - Préservation de la position de scroll et du focus des champs de recherche/édition lors des rafraîchissements.
- **Documentation (`docs/`) :** retirer mentions `transition-mcp` / `open_metrics_dashboard`, documenter l'interface unifiée.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/mcp/ui/metrics_views_js.py` *(nouveau, code)*
  - `plugin/mcp/ui/views_js.py` *(code)*
  - `plugin/mcp/ui/app_js.py` *(code)*
  - `plugin/mcp/widget_html.py` *(code)*
  - Docs : `docs/roadmap.md`, `docs/module-contract.md`, `docs/command-cheatsheet.md`, `plugin/README.md`, `CHANGELOG.md` *(non-code)*
  - Tests : `tests/test_mcp_server.py`, `tests/test_dashboard_providers.py` *(non-code)*
- **Exclu :** `plugin/dashboard/providers/*`, `plugin/mcp/server.py`, `../gravity-metrics/*`.

## Ancres exactes
- `plugin/mcp/ui/metrics_views_js.py::renderMetricsUnifiedView (~L1-L520)` — *3 sous-vues Métriques (Vue d'ensemble technique, Sessions + Comparateur A/B + détail Synthèse/Agents/Diagnostic + actions CLI inline, Audits Agents).*
- `plugin/mcp/ui/views_js.py::renderMetricsView (~L283-L601)` & `renderOverviewView (~L603-L790)` — *remplacer l'ancien rendu `$` par délégation vers `metrics_views_js.py`, retirer mentions `transition-mcp` et toggle `2026/2027`, garder vue `Système` + `Atelier` propres.*
- `plugin/mcp/ui/app_js.py::state (~L9-L635)` — *onglets `live`/`metrics`/`architect`/`overview`, polling live 2 s (`since_signature`, Pause/Play), dispatch `gravity_metrics_action` + `gravity_read_audit`, préservation scroll/focus.*
- `plugin/mcp/widget_html.py::render_dashboard_html (~L8-L39)` — *injecter `METRICS_VIEWS_JS` dans l'assemblage HTML.*
- `docs/roadmap.md`, `docs/module-contract.md`, `docs/command-cheatsheet.md`, `CHANGELOG.md` — *aligner sur le dashboard unifié et ajouter entrée `[Unreleased]`.*
- `tests/test_mcp_server.py` & `tests/test_dashboard_providers.py` — *vérifier taille HTML `< 200 KiB`, absence de `innerHTML`/`http(s)://`/`window.confirm`/`Tarif 2026`, présence des 4 onglets et outils.*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF.
- Zéro `innerHTML`, `http://`, `https://`, `window.confirm`, `window.alert`, `window.prompt`.
- Taille finale `render_dashboard_html() < 200 KiB` (`MCP_HTML_MAX_BYTES = 204_800`).

## Critères d'acceptation & Vérifications obligatoires
- [ ] Les 4 onglets (`En direct`, `Métriques`, `Atelier`, `Système`) et les 3 sous-vues `Métriques` fonctionnent sans `innerHTML` ni débordement horizontal en largeur étroite.
- [ ] Aucun toggle `2026/2027` ni KPI principal en `$` ; l'onglet `En direct` rafraîchit sans perdre scroll/focus.
- [ ] Taille totale HTML strictement `< 200 KiB` et `validate.py --strict` + `agy plugin validate` + `unittest` 100 % verts.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Fichiers modifiés/créés, taille exacte en octets du HTML final, résumé des tests ajoutés/passés, résultat des 3 vérifications et confirmation `CHANGELOG.md`.
