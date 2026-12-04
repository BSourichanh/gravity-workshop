# Task — `gravity` : Design System, Garde-Fou HTML `512 Ko` & Vue `Session`

- **Task ID :** `TASK-UX-35`
- **Spec ID :** `SPEC-UX-12`
- **Spec source :** `specs/2026-12-04-dashboard-ux-refonte-v2.md`
- **Acceptance Criteria Covered :** `AC-3`, `AC-4`
- **Date / Statut :** `2026-12-04` — `done`
- **Vague :** `2`
- **Nom de vague :** `Design System, Garde-Fou HTML 512 Ko & Vue Session`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-04-w1-gravity-active-spans-and-mcp-filter`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Lever la contrainte bloquante `145/150 Ko` au profit d'un garde-fou large non bloquant (`512 Ko`), poser le Design System unifié Linear/Vercel/Datadog (`.g-chip` 4 états + 1 accent, zéro badge `Atelier`/`Code`, zéro prix USD) et refondre la vue `Session` (badge mode `Cycle 4 phases`/`Continu`, arbre L-connector aligné, mini-Gantt multi-span `active_spans`).

## Décisions figées
- Décision 1 : Dans `validate.py`, remplacer `MCP_HTML_WARN_BYTES = 145_000` et le rejet `>= 150 * 1024` par un seul seuil d'avertissement non bloquant `MCP_HTML_WARN_BYTES = 512 * 1024` (`512 Ko`) ; conserver strictement les erreurs sur HTML vide et sécurité CSP/XSS (`eval`, `innerHTML`, handlers inline, URL externe).
- Décision 2 : Système `.g-chip` strictement limité à 4 états (neutre + `ok`/`warn`/`error`) + 1 accent interactif `--g-accent` sur tokens sémantiques hôte. Supprimer `renderWorkspaceKindBadge`, `.badge.atelier`, `.badge.code` et tout prix USD en façade (tokens / quota uniquement).
- Décision 3 : Vue `Session` équipée du badge topbar `Cycle 4 phases` ou `Continu`, de l'arbre d'agents avec connecteurs en `L` + chevron `▾`/`▸` intégré (2 lignes propres), et de `renderTimelineBar` multi-span utilisant `ag.active_spans` (avec piste `.g-gantt-lifespan` et repli mono-barre si `active_spans` est absent).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/scripts/validate.py` *(code)*
  - `plugin/mcp/widget_html.py` *(code)*
  - `plugin/mcp/ui/styles.py` *(code)*
  - `plugin/mcp/ui/charts_js.py` *(code)*
  - `plugin/mcp/ui/live_views_js.py` *(code)*
  - `tests/test_validate.py` *(test, non-code)*
  - `tests/test_ui_live_and_charts.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/mcp/ui/metrics_views_js.py`, `plugin/mcp/ui/app_js.py`, `plugin/mcp/ui/views_js.py` (Vague 3).

## Ancres exactes
- `plugin/scripts/validate.py (~L59-L60, ~L274-L281)` — *passer `MCP_HTML_WARN_BYTES = 512 * 1024`, retirer le blocage `MCP_HTML_MAX_BYTES`, conserver HTML non vide + CSP/XSS*
- `plugin/mcp/widget_html.py::render_dashboard_html (~L650-L660)` — *mettre à jour le docstring sans plafond `145 000 B`*
- `plugin/mcp/ui/styles.py (~L48-L58, ~L79-L80, ~L104-L125)` — *`.g-chip` 4 états + `--g-accent`, retirer `.badge.atelier`/`.badge.code`/`--g-atelier`/`--g-code`, connecteurs arbre en L + chevron intégré, `.g-gantt-lifespan` + multi-span*
- `plugin/mcp/ui/charts_js.py (~L27, ~L42, ~L99-L114, ~L178-L224)` — *supprimer `renderWorkspaceKindBadge`, conserver ventilation par dépôt sans `Atelier`/`Code`, refondre `renderTimelineBar` (`active_spans` + `.g-gantt-lifespan`) et `renderAgentTree` (L-connector 2 lignes)*
- `plugin/mcp/ui/live_views_js.py (~L21-L52, ~L92-L143, ~L193-L293)` — *badge `Cycle 4 phases`/`Continu` en topbar session, zéro prix USD, zéro `Atelier`/`Code`, inspecteur sticky*
- `tests/test_validate.py (~L320-L340)` — *tester avertissement non bloquant `> 512 * 1024` et passage sans erreur sous `512 Ko`*
- `tests/test_ui_live_and_charts.py` — *supprimer assertion bloquante `<= 145000`, ajouter tests Node.js sur `.g-chip`, multi-span `active_spans`, absence `Atelier`/`Code`, badge `Cycle 4 phases`/`Continu`*
- `CHANGELOG.md (~L1-L40)` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev` (`../gravity`), 100 % stdlib Python 3.10+, `< 800 L`/fichier `.py`, 0 `innerHTML` / `eval` / handler inline / URL externe, typographie `>= 12px`, `prefers-reduced-motion`, UTF-8 sans BOM, LF.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `validate.py` applique `MCP_HTML_WARN_BYTES = 512 * 1024` non bloquant et `test_validate.py` passe (`AC-3`).
- [ ] Vue `Session` + `charts_js.py` + `styles.py` appliquent `.g-chip`, zéro `Atelier`/`Code`, zéro prix USD, badge `Cycle 4 phases`/`Continu`, arbre en L aligné et mini-Gantt multi-span `active_spans` (`AC-4`).
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check --repos gravity && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, taille en octets de `render_dashboard_html()`, résumé des tests Node/Python ajoutés et résultat exact des vérifications.
