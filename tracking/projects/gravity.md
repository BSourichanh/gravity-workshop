# Suivi Projet — Gravity Core (`gravity`)

<!-- AUTO:START:project-meta:gravity -->
- **Dépôt :** `../gravity`
- **Rôle :** Plugin Core, SSOT gravity_shared/ (SPI-4), registre modules ($GRAVITY_HOME) et MCP App unifiée (SPI-1)
- **Release (`main`) :** `v0.4.0` (`72ed2b6`) — [`CHANGELOG.md`](../../../gravity/CHANGELOG.md)
- **Branche `dev` :** `523239a` (`+40` vs `main`, +40 post-`v0.4.0`), manifeste `0.4.0`
- **Installé local :** `0.4.0` *(aligné)*
- **WIP en cours :** Propre (`0` fichier)
- **Dernière synchro :** `2026-12-04`
<!-- AUTO:END:project-meta:gravity -->

---

## 1. Architecture actuelle
- **Core (`plugin/`) :** 9 champs, `module.json` v1 (`SPI-1`), `hooks.json` (`PreInvocation`), `core/{doctor,overview,registry,bundle,updater}.py`, `_shared/` + `.shared_manifest.json` (`metrics_captures`, `diaulos_reader`, `token_efficiency`), 11 outils MCP, stdlib Python 3.10+.
- **Cockpit/SPI/Export (`dashboard/`, `mcp/`) :** `providers/{spi,core,generic,live}_provider.py` + `live_{phases,progress,sessions}.py` (caches verrouillés, `include_pending=False` SPI), `mcp/widget_html.py` + `ui/*` (HTML brut sans minifieur `~195 Ko < 512 Ko`, 0 `innerHTML`), `bundle.py`.
- **Scripts CLI (`scripts/`):** `init_env.py`, `validate.py`, `{sync_shared,ecosystem_install,audit_ecosystem,audit_checks}.py` (`<= 769 L`, `5` dépôts), `docs/`.

## 2. Dernière release (`v0.4.0` — `2026-11-27`)
- **`v0.4.0` (`72ed2b6`, `main`):** `gravity_shared` (`SPI-4`), `SPI-1` (`health`/`live-meta`), `SPEC-ARCH-02`, `SPEC-DOC-02`, `audit_ecosystem --verify-parallel --strict` `12/12`, `196/196` tests ([CHANGELOG](../../../gravity/CHANGELOG.md)).
- **`v0.3.0` (`b7995a4`):** `open_gravity_dashboard` `SPI-1`, `_shared/`, `191/191` tests.

## 3. Invariants (source unique)
- **`main` post-refonte (`d7ce83c`) ;** **KISS/YAGNI/DRY/SOLID/CUPID** ; **100 % stdlib 3.10+** ; SSOT `shared/gravity_shared/` (`SPI-4`) + découplage `SPI-1` (`dashboard_provider`).
- Vérifs : `sync_shared.py --check --repos gravity`, `validate.py --strict`, `agy plugin validate ./plugin --strict`, `audit_ecosystem.py --verify-parallel --strict`, `unittest`.

## 4. Tasks & Pistes actives
<!-- AUTO:START:project-tasks:gravity -->
- **Tasks en attente (`tasks/`) :** aucune.
- **Tasks archivées (`tasks/archive/`) :**
  - [`2026-12-04-w3-gravity-ui-unminified-and-contracts.md`](../../tasks/archive/2026-12-04-w3-gravity-ui-unminified-and-contracts.md) (`done`)
  - [`2026-12-04-w4-gravity-workspace-purge-mcp-and-512k-test.md`](../../tasks/archive/2026-12-04-w4-gravity-workspace-purge-mcp-and-512k-test.md) (`done`)
  - [`2026-12-04-w5-gravity-register-ui-module.md`](../../tasks/archive/2026-12-04-w5-gravity-register-ui-module.md) (`done`)
  - *(+92 plus anciennes dans `tasks/archive/`)*
<!-- AUTO:END:project-tasks:gravity -->

### Pistes actives
- **Sur `dev` (`523239a`, réinstallé) :** `SPEC-AUD-02`, `SPEC-UI-01` (`TASK-UI-06`) & `SPEC-CORE-03` (`TASK-CORE-01..02` : allègement Dashboard UX-PIN). Attente accord humain pour release `main`.
