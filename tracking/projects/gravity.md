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
- **Plugin Core (`plugin/`) :** manifeste 9 champs, contrat `module.json` (`4` modules), `/gravity` (+ `update`/`--check-updates` via `core/updater.py` & `sources.json`), `rules/AGENTS.md` (`<= 600 o`), validateur D4 + UX (`EXPECTED_MCP_TOOLS` = `7`), 100 % stdlib Python 3.10+.
- **Registre, Cockpit & Export (`registry.py`, `bundle.py`, `dashboard/`, `mcp/`) :** `$GRAVITY_HOME/<mod>/`, `/gravity export`/`import` (`sources.json` exclu), MCP App `open_gravity_dashboard` (`4` onglets + arbre agents Live/Metrics, `0` lecture live Bridge).
- **CLI & audit (`init_env.py`, `ecosystem_install.py`, `audit_ecosystem.py`) :** `--overview` RO, `--update`/`--check-updates`, `--pull` opt-in, `--verify-parallel` (`4/4` dépôts), `4` guides `docs/`, `audit_checks.py`.

## 2. Dernière release (`v0.3.0` — `2026-11-24`)
- **`v0.3.0` (`main`, `b7995a4`) :** Dashboard MCP App (`open_gravity_dashboard` + `bridge`/`architect` RO), 4 guides UX `docs/`, `audit_ecosystem.py`, `install.py --strict` (`11/11`), `63/63` tests ([CHANGELOG](../../archives/changelogs/gravity-CHANGELOG.md)).
- **`0.2.0` (`cb5d169`) :** `ecosystem_install.py` (`--tier`/`--modules`), `--migration-plan` RO, D4.

## 3. Invariants (source unique)
- Branche **`dev`** ; Git/versioning chef d'orchestre ; **KISS, YAGNI, DRY, SOLID, CUPID** ; **100 % stdlib Python 3.10+**.
- Zéro dépendance codée en dur vers les modules compagnons (découverte par contrat `config/module.json` uniquement).
- Vérifications : `python plugin/scripts/validate.py --strict`, `agy plugin validate ./plugin --strict`, `python -m unittest discover -s tests -p "test_*.py" -v`.

## 4. Tasks & Pistes actives
<!-- AUTO:START:project-tasks:gravity -->
- **Tasks en attente (`tasks/`) :**
  - [`2026-11-25-w1-gravity-core-docs-swarm-default.md`](../../tasks/2026-11-25-w1-gravity-core-docs-swarm-default.md) (`ready`) — *Task — `gravity` : Alignement documentaire Swarm optimisé par défaut*
- **Tasks archivées (`tasks/archive/`) :**
  - [`2026-11-26-w1-gravity-dashboard-providers-fix.md`](../../tasks/archive/2026-11-26-w1-gravity-dashboard-providers-fix.md) (`done`)
  - [`2026-11-26-w2-gravity-dashboard-ui-core-and-live.md`](../../tasks/archive/2026-11-26-w2-gravity-dashboard-ui-core-and-live.md) (`done`)
  - [`2026-11-26-w3-gravity-dashboard-ui-projects-and-history.md`](../../tasks/archive/2026-11-26-w3-gravity-dashboard-ui-projects-and-history.md) (`done`)
  - *(+21 plus anciennes dans `tasks/archive/`)*
<!-- AUTO:END:project-tasks:gravity -->

### Pistes actives
- `dev` (`854114e`, `+22`) livre `/gravity update` & Dashboard v2 (`Session`/`Projets`/`Historique`/`Système`, Arbre+Frise+Inspecteur, slide-over, `aux_pane`, `141 036 o`) ; backlog : `init_env.py`/`validate.py` SRP, release `main`.
