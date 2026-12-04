# Task — `gravity` : UI Dashboard `.md` slide-over, `Reprendre en direct`, mode continu & worktrees

- **Task ID :** `TASK-UX-32`
- **Spec ID :** `SPEC-UX-10`
- **Spec source :** `specs/2026-12-02-gravity-field-reliability.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`, `AC-5`
- **Date / Statut :** `2026-12-02` — `done`
- **Vague :** `3`
- **Nom de vague :** `Métriques Diaulos & UI Fiabilité`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-02-w2-architect-worktrees-spi`, `2026-12-02-w2-gravity-mcp-md-and-live-backend`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Brancher dans l'interface MCP App du Dashboard Gravity les fonctionnalités backend de Vague 2 : fallback `.md` dans `state.slideOver` en vue globale, bouton **« Reprendre en direct »** (`reopen`), rendu du mode **`Session continue`** (barres d'activité sans stepper linéaire), alerte contexte `>= 250k` (`/compact` + `/caveman`), et affichage des worktrees actifs dans l'onglet `Projets`.

## Décisions figées
- `openMarkdownFile(uri)` essaie `com.google.antigravity/toggle-aux-pane` en premier ; sur `isError` ou exception, appelle `gravity_read_markdown_file` et rend le Markdown dans `state.slideOver` en DOM pur (`0` `innerHTML`) avec bouton **« Copier le chemin »**.
- En `Session` Live et `Historique`, si `session_mode === "continuous"`, remplacer le stepper séquentiel 4 phases par le badge **`Session continue`** et les barres de répartition par activité (% durée et tokens).
- Si `compact_recommended` (`last_context_tokens >= 250_000`), afficher une notice discrète recommandant `/compact` et `/caveman`.
- Conserver impérativement le budget HTML compilé `<= 145 000 B` (`< 150 KiB`), `0` `innerHTML`, `0` `.tab-count`, et les 24 `_JS_TESTED_SYMBOLS` intacts.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/mcp/ui/app_js.py` *(code)*
  - `plugin/mcp/ui/live_views_js.py` *(code)*
  - `plugin/mcp/ui/metrics_views_js.py` *(code)*
  - `plugin/mcp/ui/views_js.py` *(code)*
  - `plugin/mcp/ui/styles.py` *(code)*
  - `tests/test_ui_live_and_charts.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/mcp/server.py`, `plugin/mcp/tools_schema.py`, `plugin/dashboard/*`.

## Ancres exactes
- `plugin/mcp/ui/app_js.py::dispatchMetricsCliAction (~L197-L220)`, `openMarkdownFile (~L221-L226)` & `renderSlideOver (~L295-L325)` — *fallback `gravity_read_markdown_file` + copie chemin + action `reopen`*
- `plugin/mcp/ui/live_views_js.py::_renderPhaseStepper (~L21-L45)` & `renderLiveView (~L241-L284)` — *mode `Session continue` + alerte `>= 250k` (`/compact` / `/caveman`)*
- `plugin/mcp/ui/metrics_views_js.py::renderMetrics (~L39, ~L269)` — *bouton `Reprendre en direct` (`reopen`) + détail ventilation continue*
- `plugin/mcp/ui/views_js.py::renderArchitectView (~L164-L214)` — *section worktrees secondaires actifs dans l'onglet `Projets`*
- `plugin/mcp/ui/styles.py::WIDGET_CSS (~L1-L144)` — *styles compacts `.md-preview`, barres d'activité, alerte `>= 250k`, lignes worktrees*
- `tests/test_ui_live_and_charts.py` — *assertions DOM/JS/CSS, `node --check`, budget `<= 145 000 B`, `0` `innerHTML`*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, `0` `innerHTML`/`outerHTML`/`eval`, HTML final `<= 145 000 B`, plafonds lignes (`live_views_js.py < 600`, `metrics_views_js.py < 800`, `views_js.py < 800`).
- Ne pas exécuter `git commit`/`git push` depuis le worktree.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `openMarkdownFile` bascule automatiquement dans `state.slideOver` sur `isError` avec bouton copier le chemin.
- [ ] Bouton `Reprendre en direct` déclenche `reopen`, alerte `>= 250k` visible quand `compact_recommended`, worktrees affichés dans `Projets`, et vue `Session continue` rendue sans stepper forcé.
- [ ] HTML généré `<= 145 000 B`, `node --check` RC=0, `0` `innerHTML`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check --repos gravity && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, taille exacte en octets de `render_dashboard_html()`, nombre de lignes des fichiers UI, résumé des tests ajoutés/passés et confirmation de l'entrée `CHANGELOG.md`.
