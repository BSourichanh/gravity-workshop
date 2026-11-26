# Suivi Projet — Gravity Core (`gravity`)

<!-- AUTO:START:project-meta:gravity -->
- **Dépôt :** `../gravity`
- **Rôle :** Plugin Core : initialisation d'environnement ($GRAVITY_HOME), registre/contrat modules et future UI/UX unifiée
- **Release (`main`) :** `v0.3.0` (`b7995a4`) — [`gravity-CHANGELOG.md`](../../archives/changelogs/gravity-CHANGELOG.md)
- **Branche `dev` :** `854114e` (`+22` vs `main`, +22 post-`v0.3.0`), manifeste `0.3.0`
- **Installé local :** `0.3.0` *(aligné)*
- **WIP en cours :** Propre (`0` fichier)
- **Dernière synchro :** `2026-11-26`
<!-- AUTO:END:project-meta:gravity -->

---

## 1. Architecture actuelle
- **Core (`plugin/`) :** 9 champs, `module.json` v1 (`4` modules), `/gravity` (`core/updater.py` & `sources.json`), `AGENTS.md <= 600 o`, D4+UX (`EXPECTED_MCP_TOOLS=7`), stdlib Python 3.10+.
- **Registre/Cockpit/Export (`registry.py`, `bundle.py`, `dashboard/`, `mcp/`) :** `$GRAVITY_HOME/<mod>/`, `export`/`import`, `open_gravity_dashboard` (`4` onglets + arbre, `0` Bridge).
- **CLI & audit (`init_env.py`, `ecosystem_install.py`, `audit_ecosystem.py`) :** `--overview` RO, `--update`/`--check-updates`/`--pull`, `--verify-parallel` (`4/4`), `4` docs, `audit_checks.py`.

## 2. Dernière release (`v0.3.0` — `2026-11-24`)
- **`v0.3.0` (`b7995a4`) :** `open_gravity_dashboard`, `4` docs UX, `audit_ecosystem.py`, `install --strict` `11/11`, `63/63` tests ([CHANGELOG](../../archives/changelogs/gravity-CHANGELOG.md)).
- **`0.2.0` (`cb5d169`) :** `ecosystem_install.py`, `--migration-plan` RO, D4.

## 3. Invariants (source unique)
- **`refonte/socle`** (base `main`, archive `dev` `854114e` RO) ; **KISS/YAGNI/DRY/SOLID/CUPID** ; **100 % stdlib 3.10+** ; SSOT `shared/gravity_shared/` (`SPI-4`) + découplage `SPI-1` (`dashboard_provider`).
- Vérifs : `sync_shared.py --check`, `validate.py --strict`, `agy plugin validate ./plugin --strict`, `unittest discover -s tests`.

## 4. Tasks & Pistes actives
<!-- AUTO:START:project-tasks:gravity -->
- **Tasks en attente (`tasks/`) :** en cours de génération M2–M6 (`TASK-WS-01` réconciliation).
- **Tasks archivées (`tasks/archive/`) :**
  - [`2026-11-25-w1-gravity-core-docs-swarm-default.md`](../../tasks/archive/2026-11-25-w1-gravity-core-docs-swarm-default.md) (`superseded -> TASK-CORE-04`)
  - [`2026-11-25-w1-gravity-live-progress-backend.md`](../../tasks/archive/2026-11-25-w1-gravity-live-progress-backend.md) (`superseded -> TASK-CORE-01b`)
  - [`2026-11-25-w2-gravity-ui-live-progress.md`](../../tasks/archive/2026-11-25-w2-gravity-ui-live-progress.md) (`superseded -> TASK-CORE-02`)
  - [`2026-11-26-w1-gravity-dashboard-providers-fix.md`](../../tasks/archive/2026-11-26-w1-gravity-dashboard-providers-fix.md) (`done`)
  - [`2026-11-26-w2-gravity-dashboard-ui-core-and-live.md`](../../tasks/archive/2026-11-26-w2-gravity-dashboard-ui-core-and-live.md) (`done`)
  - [`2026-11-26-w3-gravity-dashboard-ui-projects-and-history.md`](../../tasks/archive/2026-11-26-w3-gravity-dashboard-ui-projects-and-history.md) (`done`)
  - *(+29 plus anciennes dans `tasks/archive/`)*
<!-- AUTO:END:project-tasks:gravity -->

### Pistes actives
- `DEC-ARCH-01` (`refonte/socle`) : extraction `shared/gravity_shared/` + `sync_shared.py` (M3), dispatcher `SPI-1`, split `init_env.py`/`validate.py` (`< 800 L`), portage `bundle.py`/`updater.py` & `audit_checks.py` (M4).
