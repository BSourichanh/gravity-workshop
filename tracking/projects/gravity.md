# Suivi Projet — Gravity Core (`gravity`)

<!-- AUTO:START:project-meta:gravity -->
- **Dépôt :** `../gravity`
- **Rôle :** Plugin Core, SSOT gravity_shared/ (SPI-4), registre modules ($GRAVITY_HOME) et MCP App unifiée (SPI-1)
- **Release (`main`) :** `v0.4.0` (`72ed2b6`) — [`CHANGELOG.md`](../../../gravity/CHANGELOG.md)
- **Branche `dev` :** `2ea6a84` (`+4` vs `main`, +4 post-`v0.4.0`), manifeste `0.4.0`
- **Installé local :** `0.4.0` *(aligné)*
- **WIP en cours :** Propre (`0` fichier)
- **Dernière synchro :** `2026-11-27`
<!-- AUTO:END:project-meta:gravity -->

---

## 1. Architecture actuelle
- **Core (`plugin/`) :** 9 champs, `module.json` v1 (`SPI-1`), `hooks.json` (`PreInvocation`), `core/{doctor,overview,registry,bundle,updater}.py`, `_shared/` + `.shared_manifest.json`, 10 outils MCP, stdlib Python 3.10+.
- **Cockpit/SPI/Export (`dashboard/`, `mcp/`) :** `providers/{spi,core,generic,live}_provider.py` + `live_progress.py` (`4` phases + projection `archive_only`), `mcp/ui/*` (`151 615` o `< 150 KiB`, `<optgroup>` sessions, anti-fermeture, passerelle cockpit, pagination `X / Y`, 0 `innerHTML`), `bundle.py` (`EC-4`).
- **CLI & audit (`scripts/`) :** `init_env.py` (CLI adapter), `validate.py` (323 L), `{sync_shared,ecosystem_install,audit_ecosystem,audit_checks}.py` (`<= 742 L`), `docs/` (Hexagonal/DDD), `202/202` tests PASS.

## 2. Dernière release (`v0.4.0` — `2026-11-27`)
- **`v0.4.0` (`72ed2b6`, `main`):** `gravity_shared` (`SPI-4`), `SPI-1` (`health`/`live-meta`), `SPEC-ARCH-02`, `SPEC-DOC-02`, `audit_ecosystem --verify-parallel --strict` `12/12`, `196/196` tests ([CHANGELOG](../../../gravity/CHANGELOG.md)).
- **`v0.3.0` (`b7995a4`):** `open_gravity_dashboard` `SPI-1`, `_shared/`, `191/191` tests.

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
  - *(+58 plus anciennes dans `tasks/archive/`)*
<!-- AUTO:END:project-tasks:gravity -->

### Pistes actives
- **Sur `dev` (`2ea6a84`, +4 post-`v0.4.0`, réinstallé) :** `TASK-UX-05`/`06` (`SPEC-UX-01`) + `TASK-UX-08`/`09` (`SPEC-UX-02` sélection sessions Live `<optgroup>`/fallback `archive_only` & slide-over/pagination `< 150 KiB`) intégrées ; `202/202` tests PASS. Release `main` sur accord humain.
