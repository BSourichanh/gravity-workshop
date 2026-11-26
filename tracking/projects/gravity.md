# Suivi Projet — Gravity Core (`gravity`)

<!-- AUTO:START:project-meta:gravity -->
- **Dépôt :** `../gravity`
- **Rôle :** Plugin Core, SSOT `gravity_shared/` (`SPI-4`), registre modules (`$GRAVITY_HOME`) et MCP App unifiée (`SPI-1`)
- **Release (`main`) :** `v0.3.0` (`b7995a4`) — [`CHANGELOG.md`](../../../gravity/CHANGELOG.md)
- **Branche `dev` :** `854114e` (`+22` vs `main`, +22 post-`v0.3.0`), manifeste `0.3.0`
- **Installé local :** `0.3.0` *(aligné)*
- **WIP en cours :** Propre (`0` fichier)
- **Dernière synchro :** `2026-11-26`
<!-- AUTO:END:project-meta:gravity -->

---

## 1. Architecture actuelle
- **Core (`plugin/`) :** 9 champs, `module.json` v1 (`SPI-1`), `hooks.json` (`PreInvocation`), `core/{doctor,overview,registry,bundle,updater}.py`, `_shared/` + `.shared_manifest.json`, 10 outils MCP, stdlib Python 3.10+.
- **Cockpit/SPI/Export (`dashboard/`, `mcp/`) :** `providers/{spi,core,generic,live}_provider.py` + `live_progress.py` (`"0/0"`, 0 legacy providers), `mcp/ui/*` (`< 150 KiB`, 0 `innerHTML`), `bundle.py` (`EC-4`).
- **CLI & audit (`scripts/`) :** `init_env.py` (324 L), `validate.py` (323 L), `{sync_shared,ecosystem_install,audit_ecosystem,audit_checks}.py` (`<= 720 L`), `188/188` tests PASS.

## 2. Dernière release (`v0.3.0` — `2026-11-24`)
- **`v0.3.0` (`b7995a4`) :** `open_gravity_dashboard`, `4` docs UX, `audit_ecosystem.py`, `install --strict` `11/11`, `63/63` tests ([CHANGELOG](../../../gravity/CHANGELOG.md)).
- **`0.2.0` (`cb5d169`) :** `ecosystem_install.py`, `--migration-plan` RO, D4.

## 3. Invariants (source unique)
- **`refonte/socle`** (base `main`, archive `dev` `854114e` RO) ; **KISS/YAGNI/DRY/SOLID/CUPID** ; **100 % stdlib 3.10+** ; SSOT `shared/gravity_shared/` (`SPI-4`) + découplage `SPI-1` (`dashboard_provider`).
- Vérifs : `sync_shared.py --check --repos gravity`, `validate.py --strict`, `agy plugin validate ./plugin --strict`, `audit_ecosystem.py --repos gravity --verify-parallel --strict`, `unittest`.

## 4. Tasks & Pistes actives
<!-- AUTO:START:project-tasks:gravity -->
- **Tasks en attente (`tasks/`) :**
  - [`2026-11-26-w16-ecosystem-bare-stdlib-and-unit-tests.md`](../../tasks/2026-11-26-w16-ecosystem-bare-stdlib-and-unit-tests.md) (`ready`) — *Task — `5 dépôts` : Suites unitaires Python 3.10+ nu, analyse AST stdlib & propreté legacy*
  - [`2026-11-26-w17-ecosystem-e2e-audit-and-os-parity.md`](../../tasks/2026-11-26-w17-ecosystem-e2e-audit-and-os-parity.md) (`ready`) — *Task — `5 dépôts` : `sync_shared --check`, `audit_ecosystem --strict`, E2E Tiers 1–5 & parité Linux/Windows*
- **Tasks archivées (`tasks/archive/`) :**
  - [`2026-11-26-w7-gravity-dashboard-live-and-mcp.md`](../../tasks/archive/2026-11-26-w7-gravity-dashboard-live-and-mcp.md) (`done`)
  - [`2026-11-26-w8-gravity-retire-bridge-provider.md`](../../tasks/archive/2026-11-26-w8-gravity-retire-bridge-provider.md) (`done`)
  - [`2026-11-26-w9-gravity-dashboard-ui-base.md`](../../tasks/archive/2026-11-26-w9-gravity-dashboard-ui-base.md) (`done`)
  - *(+47 plus anciennes dans `tasks/archive/`)*
<!-- AUTO:END:project-tasks:gravity -->

### Pistes actives
- M3 (`gravity@f870405`) & M4 (`gravity@9815d61`, `188/188` tests) **DONE** sur `refonte/socle` ; suite : **M6** (`TASK-E2E-01/02`, Python 3.10+ nu, Tiers 1–5, `--check-installed`).
