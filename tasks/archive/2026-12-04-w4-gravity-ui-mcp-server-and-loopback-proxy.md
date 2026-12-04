# Task — `gravity-ui` : Serveur MCP App SEP-1865 & Reverse-Proxy Loopback

- **Task ID :** `TASK-UI-04`
- **Spec ID :** `SPEC-UI-01`
- **Spec source :** `specs/2026-12-04-gravity-ui-module.md`
- **Acceptance Criteria Covered :** `AC-3`, `AC-4`, `AC-6`
- **Date / Statut :** `2026-12-04` — `done`
- **Vague :** `4`
- **Nom de vague :** `Serveur MCP App & Proxy Loopback`
- **Dépôt cible :** `gravity-ui` (`../gravity-ui`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-04-w3-gravity-ui-cibler-and-studio-ui`
- **Profil workflow :** `deep`

---

## Contexte & Objectif
Implémenter le serveur MCP App stdio JSON-RPC 2.0 SEP-1865 (`mcp_config.json`, `tools_schema.py`, `server.py`) et le reverse-proxy HTTP loopback sécurisé (`html_injector.py`, `loopback_proxy.py`) branchés ensemble dès l'origine afin d'exposer `open_gravity_ui_studio` + 9 outils app-only, `ui://gravity-ui/studio.html`, le montage racine `127.0.0.1:<P>`, la protection anti-SSRF/`3xx`, la décompression `gzip`/CSP et la synchronisation navigateur externe `POST /__gravity_ui/pins`.

## Décisions figées
- Décision 1 : `plugin/mcp_config.json` conserve `"python3"` (jamais `"python"`) et lance `${PLUGIN_ROOT}/mcp/server.py` sous le nom `"studio"`.
- Décision 2 : `tools_schema.py` déclare `open_gravity_ui_studio` (`model` + `app`, entrypoints `aux_pane` et `global`, titre `Gravity UI`) et exactement 9 outils `visibility: ["app"]` (`ui_get_state`, `ui_load_source`, `ui_set_viewport`, `ui_set_theme`, `ui_set_scenario`, `ui_upsert_pin`, `ui_delete_pin`, `ui_clear_pins`, `ui_export_pins`).
- Décision 3 : `server.py` implémente `initialize`, `tools/list`, `tools/call`, `resources/read` (`ui://gravity-ui/studio.html`, MIME `text/html;profile=mcp-app`, `prefersBorder: false`), réserve le port loopback éphémère `127.0.0.1:<P>` déclaré dans `_meta.ui.csp.frameDomains`, valide tout `html_path` via `_shared.path_safety` (`<= 2 MiB`, `0` symlink), retourne `-32602` sur arguments invalides, et garantit un payload `<= 450 000 B`.
- Décision 4 : `html_injector.py` décompresse `gzip`, retire `X-Frame-Options` / `Content-Security-Policy-Report-Only`, supprime `frame-ancestors`, autorise `/__gravity_ui/overlay.js` sur `script-src`, injecte `<script src="/__gravity_ui/overlay.js?tok=<tok>">` et recalcule `Content-Length` (`EC-UI-6`). `loopback_proxy.py` bloque toute redirection `3xx` sortante (`EC-UI-1`), renvoie `502` propre si upstream injoignable (`10 s`/`15 s`, `EC-UI-2`), vérifie `tok` (`hmac.compare_digest`) + `Origin`/`Referer` loopback (zéro CORS `*`) et confine les previews sous `$GRAVITY_HOME/ui/previews/`.

## Périmètre (`<= 5` fichiers code hors plomberie/tests/docs)
- **Inclus :**
  - `plugin/mcp_config.json` *(code — configuration serveur MCP `"studio"`)*
  - `plugin/mcp/tools_schema.py` *(code — 10 outils `open_gravity_ui_studio` + 9 app-only)*
  - `plugin/mcp/server.py` *(code — JSON-RPC 2.0 stdio + cycle de vie proxy)*
  - `plugin/proxy/html_injector.py` *(code — `gzip`, CSP, injection `overlay.js`)*
  - `plugin/proxy/loopback_proxy.py` *(code — `ThreadingHTTPServer` `127.0.0.1:<P>`)*
  - `plugin/proxy/__init__.py` *(plomberie, hors quota)*
  - `tests/test_mcp_server.py` *(test, non-code)*
  - `tests/test_url_policy_and_proxy.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** CLI autonome et fournisseur dashboard réservés à la Vague 5

## Ancres exactes
- *(Création de nouveaux fichiers — aucune ancre préexistante requise.)*

## Invariants à respecter
- Branche `dev` (`../gravity-ui`), 100 % stdlib Python 3.10+, `< 800 L`/`.py`, `"python3"` dans `mcp_config.json`, loopback strict uniquement, zéro fuite d'en-têtes/secrets, UTF-8 sans BOM, LF.

## Critères d'acceptation & Vérifications obligatoires
- [ ] Tests JSON-RPC des 10 outils + `resources/read` (`_meta.ui.csp.frameDomains` incluant `http://127.0.0.1:<P>`) et budget `<= 450 000 B` validés.
- [ ] Proxy réel testé contre un serveur local loopback : injection, `gzip`, suppression `X-Frame-Options`/`frame-ancestors`, rejet `403` token invalide, `502` port fermé, blocage `302` externe, sync `POST /__gravity_ui/pins`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir fichiers créés, résumé des tests MCP & sécurité/proxy et confirmation `CHANGELOG.md`.
