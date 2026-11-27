# Suivi Projet — Gravity Core (`gravity`)

<!-- AUTO:START:project-meta:gravity -->
- **Dépôt :** `../gravity`
- **Rôle :** Plugin Core, SSOT gravity_shared/ (SPI-4), registre modules ($GRAVITY_HOME) et MCP App unifiée (SPI-1)
- **Release (`main`) :** `v0.3.0` (`cfde38e`) — [`CHANGELOG.md`](../../../gravity/CHANGELOG.md)
- **Branche `dev` :** `a84cdbf` (`+28` vs `main`, +47 post-`v0.3.0`), manifeste `0.3.0`
- **Installé local :** `0.3.0` *(aligné)*
- **WIP en cours :** Propre (`0` fichier)
- **Dernière synchro :** `2026-11-27`
<!-- AUTO:END:project-meta:gravity -->

---

## 1. Architecture actuelle
- **Core (`plugin/`) :** 9 champs, `module.json` v1 (`SPI-1`), `hooks.json` (`PreInvocation`), `core/{doctor,overview,registry,bundle,updater}.py`, `_shared/` + `.shared_manifest.json`, 10 outils MCP, stdlib Python 3.10+.
- **Cockpit/SPI/Export (`dashboard/`, `mcp/`) :** `providers/{spi,core,generic,live}_provider.py` + `live_progress.py` (`"0/0"`, 0 legacy providers), `mcp/ui/*` (`< 150 KiB`, 0 `innerHTML`), `bundle.py` (`EC-4`).
- **CLI & audit (`scripts/`) :** `init_env.py` (CLI adapter), `validate.py` (323 L), `{sync_shared,ecosystem_install,audit_ecosystem,audit_checks}.py` (`<= 742 L`), `docs/` (Hexagonal/DDD), `196/196` tests PASS.

## 2. Dernière release (`v0.3.0` — `2026-11-24`)
- **`v0.3.0` (`b7995a4`, `main` refonte `d7ce83c`) :** `open_gravity_dashboard` `SPI-1`, `_shared/` SSOT, `audit_ecosystem` `--verify-parallel --strict` `12/12`, `191/191` tests ([CHANGELOG](../../../gravity/CHANGELOG.md)).
- **`0.2.0` (`cb5d169`) :** `ecosystem_install.py`, `--migration-plan` RO, D4.

## 3. Invariants (source unique)
- **`main` post-refonte (`d7ce83c`, `archive/pre-refonte-dev` `854114e` RO) ;** **KISS/YAGNI/DRY/SOLID/CUPID** ; **100 % stdlib 3.10+** ; SSOT `shared/gravity_shared/` (`SPI-4`) + découplage `SPI-1` (`dashboard_provider`).
- Vérifs : `sync_shared.py --check --repos gravity`, `validate.py --strict`, `agy plugin validate ./plugin --strict`, `audit_ecosystem.py --verify-parallel --strict`, `unittest`.

## 4. Tasks & Pistes actives
<!-- AUTO:START:project-tasks:gravity -->
- **Tasks en attente (`tasks/`) :** aucune.
- **Tasks archivées (`tasks/archive/`) :**
  - [`2026-11-27-w3-gravity-hexagonal-ddd-docs.md`](../../tasks/archive/2026-11-27-w3-gravity-hexagonal-ddd-docs.md) (`2026-11-27` — done`)
  - [`2026-11-27-w3-gravity-live-provider-spi-decoupling.md`](../../tasks/archive/2026-11-27-w3-gravity-live-provider-spi-decoupling.md) (`2026-11-27` — done`)
  - [`2026-11-27-w4-gravity-docs-refresh.md`](../../tasks/archive/2026-11-27-w4-gravity-docs-refresh.md) (`2026-11-27` — done`)
  - *(+54 plus anciennes dans `tasks/archive/`)*
<!-- AUTO:END:project-tasks:gravity -->

### Pistes actives
- **Post-M6 (`dev` @ `a84cdbf`, réinstallé) :** `SPEC-ARCH-02` (`doctor`/`overview` `SPI-1` `health`, `live_provider` `live-meta`) & `SPEC-DOC-02` (`docs/`, `plugin.json`, `SKILL.md`) livrées ; `196/196` tests PASS.
