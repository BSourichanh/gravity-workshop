# Task — `gravity-ui` : Intégration MCP, Studio UI badge Externe, CLI & Docs

- **Task ID :** `TASK-UI-08`
- **Spec ID :** `SPEC-UI-02`
- **Spec source :** `specs/2026-12-04-gravity-ui-external-https.md`
- **Acceptance Criteria Covered :** `AC-3`, `AC-4`, `AC-5`
- **Date / Statut :** `2026-12-04` — `ready`
- **Vague :** `2` *(Intégration MCP, Studio UI badge Externe, CLI & Docs)*
- **Nom de vague :** `Intégration MCP, Studio UI badge Externe, CLI & Docs`
- **Dépôt cible :** `gravity-ui` (../gravity-ui)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-04-w1-gravity-ui-external-https-policy-proxy`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Brancher la politique `validate_target_url()` et le mode `external` lecture seule dans le serveur MCP App (`tools_schema.py`, `server.py`), afficher un indicateur visuel clair **`Externe · Lecture seule`** dans la barre source du Studio (`studio_js.py`, `styles.py`), exposer les nouveaux attributs dans `cli.py inspect-url`, et aligner les règles, skills, documentation et tests associés.

## Décisions figées
- `_meta.ui.csp.frameDomains` et `connectDomains` restent strictement `["http://127.0.0.1:<P>"]` (aucune origine externe exposée directement à l'iframe Studio).
- Conservation de `target.path_query` dans `proxy_url` et `open_url` (séparateur `&` si `?` présent sinon `?` avant `__ux_sid`/`__ux_tok`).
- `view_name` par défaut : `target.host` si `target.scheme == "https" and target.port == 443`, sinon `f"{target.host}:{target.port}"`.
- **Contrainte `validate.py::EXT_URL_RE` :** interdiction absolue d'écrire une URL externe littérale (`https://...`) dans `plugin/mcp/ui/*.py` (même en placeholder ou commentaire). Utiliser `"http://localhost:5173 ou domaine HTTPS"` en placeholder.
- Injection optionnelle de `ctx.get("url_resolver")` dans `GravityUiMcpServer` pour tester les cibles externes 100 % hors ligne sans résolution DNS réelle.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/mcp/tools_schema.py` *(code)*
  - `plugin/mcp/server.py` *(code)*
  - `plugin/mcp/ui/studio_js.py` *(code)*
  - `plugin/mcp/ui/styles.py` *(code)*
  - `plugin/scripts/cli.py` *(code)*
  - `plugin/rules/AGENTS.md` *(doc/règle, <= 600 o, 0 frontmatter)*
  - `plugin/skills/gravity-ui/SKILL.md` *(doc/skill, description <= 160 car.)*
  - `AGENTS.md` *(doc racine, <= 2 500 o, 3 `##`)*
  - `README.md` & `plugin/README.md` *(docs)*
  - `tests/test_mcp_server.py`, `tests/test_studio_ui.py`, `tests/test_cli.py` *(tests, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5`)*
- **Exclu :** `plugin/core/*` et `plugin/proxy/*` *(traités en Vague 1 `TASK-UI-07`)*.

## Ancres exactes
- `plugin/mcp/tools_schema.py::build_tool_definitions (~L46-L65, ~L133-L149)` — mettre à jour les descriptions `open_gravity_ui_studio` et `ui_load_source` (loopback `http`/`https` ou domaine public `https` en lecture seule).
- `plugin/mcp/server.py::_validate_url_arg (~L161-L165), _build_session_response (~L208-L220), _tool_open_studio (~L295-L303), _tool_load_source (~L331-L339)` — utiliser `validate_target_url(..., resolver=self.ctx.get("url_resolver"))`, persister `session.url_scope = target.scope`, préserver `target.path_query` dans `proxy_url`/`open_url`, et conserver `frameDomains` sur `127.0.0.1:<P>`.
- `plugin/mcp/ui/studio_js.py::hydrateSession (~L287-L307), renderSourceBar (~L373-L398)` — hydrater `url_scope` dans `state.session`, afficher badge `.scope-badge.external` (`"Externe · Lecture seule"`, `title="Site externe HTTPS proxifié en lecture seule (GET/HEAD, sans cookies)"`) si `source_type === "url" && url_scope === "external"`, placeholder `"http://localhost:5173 ou domaine HTTPS"` (0 littéral `https://...`) et `aria-label="URL localhost ou HTTPS externe"`.
- `plugin/mcp/ui/styles.py::STUDIO_CSS (~L24)` — ajouter `.scope-badge` et `.scope-badge.external` (tokens `--g-warn` / `--g-warn-bg`).
- `plugin/scripts/cli.py::_cmd_inspect_url (~L87-L93), HELP_COMMANDS (~L25-L32)` — basculer sur `validate_target_url` et exposer `"scope"`, `"is_external"`, `"read_only"`.
- `plugin/rules/AGENTS.md`, `plugin/skills/gravity-ui/SKILL.md`, `AGENTS.md`, `README.md`, `plugin/README.md` — documenter le support `https://` public en lecture seule (avec maintien blocage LAN/metadata).
- `tests/test_mcp_server.py`, `tests/test_studio_ui.py`, `tests/test_cli.py` — tests offline (`url_resolver` mocké, badge Studio, `EXT_URL_RE`, `inspect-url` JSON).
- `CHANGELOG.md` — entrée `[Unreleased]` en worktree.

## Invariants à respecter
- Branche `dev` uniquement (exécution en worktree isolé, aucun commit/push/tag par le worker).
- 100 % stdlib Python 3.10+, `< 800` lignes par fichier `.py`, UTF-8 sans BOM, LF.
- Budgets stricts : `plugin/rules/AGENTS.md <= 600 o` (0 frontmatter), `AGENTS.md <= 2 500 o` (exactement 3 `##`), `SKILL.md` description `<= 160` car., zéro `innerHTML`/`eval`/URL externe dans `plugin/mcp/ui/*.py`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `open_gravity_ui_studio` et `ui_load_source` acceptent une URL HTTPS externe (via `url_resolver` mocké), persistent `url_scope="external"` et conservent `path_query` dans `proxy_url`/`open_url` tout en gardant `frameDomains` sur `127.0.0.1:<P>`.
- [ ] Le Studio affiche le badge `Externe · Lecture seule` pour `url_scope === "external"` et passe le contrôle `EXT_URL_RE` de `validate.py --strict`.
- [ ] `cli.py inspect-url --json` expose `scope`, `is_external`, `read_only` et rejette `http://` public, LAN et metadata cloud.
- [ ] Budgets taille règles/docs respectés (`plugin/rules/AGENTS.md <= 600 o`, `AGENTS.md <= 2 500 o`, `SKILL.md` desc `<= 160` car.).
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, vérification exacte des tailles de fichiers règles/docs, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
