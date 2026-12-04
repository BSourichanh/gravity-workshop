# Suivi Projet — Gravity UI (`gravity-ui`)

<!-- AUTO:START:project-meta:gravity-ui -->
- **Dépôt :** `../gravity-ui`
- **Rôle :** Studio UI/UX MCP App (aux_pane/global), Cibler UI SSOT [UX-PIN] v2 et reverse-proxy loopback sécurisé
- **Release (`main`) :** `aucune` (`ab72dc4`) — [`CHANGELOG.md`](../../../gravity-ui/CHANGELOG.md)
- **Branche `dev` :** `0a52e43` (`+5` vs `main`), manifeste `0.1.0`
- **Installé local :** `0.1.0` *(aligné)*
- **WIP en cours :** Propre (`0` fichier)
- **Dernière synchro :** `2026-12-04`
<!-- AUTO:END:project-meta:gravity-ui -->

---

## 1. Architecture actuelle
- **Domaine pur (`plugin/core/`) :** modèles `[UX-PIN]` v2 (`models.py`), politique anti-SSRF loopback (`url_policy.py`), persistance atomique `$GRAVITY_HOME/ui/` (`session_store.py`) et export `generative_ui` (`overlay_bundle.py`).
- **Studio MCP App & SSOT JS (`plugin/mcp/`) :** serveur stdio SEP-1865 (`server.py`, `tools_schema.py`, `mcp_config.json`) exposant `open_gravity_ui_studio` + 9 outils app-only + UI pur DOM (`cibler_ui_js.py`, `studio_js.py`, `styles.py`, `studio_html.py`, `< 450 Ko`).
- **Proxy loopback (`plugin/proxy/`) :** `ThreadingHTTPServer` sur `127.0.0.1:<P>`, décompression `gzip`, stripping `X-Frame-Options`/`frame-ancestors`, jeton `hmac.compare_digest` + `Origin` loopback (`/__gravity_ui/*`).
- **Outillage & SPI (`plugin/scripts/`) :** `cli.py --json`, `dashboard_provider.py` (`SPI-1` RO), `capture_policy` (`SPI-2`), `validate.py --strict`, `_shared/` SHA-256 (`SPI-4`), `44` tests PASS.

## 2. Dernière release (`planifiée v0.1.0`)
- Développement `v0.1.0` achevé sur `dev` (`origin/dev`) via `SPEC-UI-01` (`TASK-UI-01..05`, `44` tests OK, `audit_ecosystem --verify-parallel --strict --check-installed` `5/5` PASS) ; en attente d'accord humain pour release `main`.

## 3. Invariants (source unique)
- **Branche & Git :** `dev` pour les évolutions en worktree isolé, release `main` et tag sur accord humain explicite.
- **Qualité & dépendances :** 100 % stdlib Python 3.10+, `< 800 L`/fichier `.py`, 0 `innerHTML`/`eval`/URL externe, loopback strict, UTF-8 sans BOM, LF, `_shared/` SHA-256 synchronisé.
- **Vérifications obligatoires :** `sync_shared.py --check --repos gravity-ui`, `python plugin/scripts/validate.py --strict`, `agy plugin validate ./plugin --strict`, `python -m unittest discover -s tests -p "test_*.py"`.

## 4. Tasks & Pistes actives
<!-- AUTO:START:project-tasks:gravity-ui -->
- **Tasks en attente (`tasks/`) :** aucune.
- **Tasks archivées (`tasks/archive/`) :**
  - [`2026-12-04-w3-gravity-ui-cibler-and-studio-ui.md`](../../tasks/archive/2026-12-04-w3-gravity-ui-cibler-and-studio-ui.md) (`done`)
  - [`2026-12-04-w4-gravity-ui-mcp-server-and-loopback-proxy.md`](../../tasks/archive/2026-12-04-w4-gravity-ui-mcp-server-and-loopback-proxy.md) (`done`)
  - [`2026-12-04-w5-gravity-ui-cli-and-spi-provider.md`](../../tasks/archive/2026-12-04-w5-gravity-ui-cli-and-spi-provider.md) (`done`)
  - *(+2 plus anciennes dans `tasks/archive/`)*
<!-- AUTO:END:project-tasks:gravity-ui -->

### Pistes actives
- Dépôt poussé sur `origin/dev` (`0a52e43`) et installé (`0.1.0`) ; release `v0.1.0` sur `main` en attente d'accord humain.
