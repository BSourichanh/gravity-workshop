# Suivi Projet — Gravity Core (`gravity`)

<!-- AUTO:START:project-meta:gravity -->
- **Dépôt :** `../gravity`
- **Rôle :** Plugin Core : initialisation d'environnement ($GRAVITY_HOME), registre/contrat modules et future UI/UX unifiée
- **Release (`main`) :** `v0.3.0` (`b7995a4`) — [`gravity-CHANGELOG.md`](../../archives/changelogs/gravity-CHANGELOG.md)
- **Branche `dev` :** `d15df43` (`+5` vs `main`, +5 post-`v0.3.0`), manifeste `0.3.0`
- **Installé local :** `0.3.0` *(aligné)*
- **WIP en cours :** Propre (`0` fichier)
- **Dernière synchro :** `2026-11-24`
<!-- AUTO:END:project-meta:gravity -->

---

## 1. Architecture actuelle
- **Plugin Core (`plugin/`) :** manifeste 9 champs (`gravity`), contrat `module.json`, `/gravity`, `rules/AGENTS.md`, validateur D4 + UX (`suggestedPrompts`/liens), 100 % stdlib Python 3.10+.
- **Registre & Export (`registry.py`, `bundle.py`, `dashboard/`) :** `$GRAVITY_HOME/<mod>/`, contrat v1, `/gravity export`/`import` (`sqlite3.backup()`, Drive), MCP App `open_gravity_dashboard` (`ateliers.json`, sonde `>= 2.34`, filtre `pending` RO).
- **CLI, guides & audit (`init_env.py`, `install.py`, `ecosystem_install.py`, `audit_ecosystem.py`) :** `--overview` `PreInvocation` RO, `--status`/`--check`/`--dashboard`/`--guide`, 4 guides UX (`docs/`), `audit_checks.py` (`rules/` + skip `.agents/`).

## 2. Dernière release (`v0.3.0` — `2026-11-24`)
- **`v0.3.0` (`main`, `b7995a4`) :** Dashboard MCP App (`open_gravity_dashboard` + `bridge`/`architect` RO), 4 guides UX `docs/`, `audit_ecosystem.py`, `install.py --strict` (`11/11`), `63/63` tests ([CHANGELOG](../../archives/changelogs/gravity-CHANGELOG.md)).
- **`0.2.0` (`cb5d169`) :** `ecosystem_install.py` (`--tier`/`--modules`), `--migration-plan` RO, D4.

## 3. Invariants (source unique)
- Branche **`dev`** ; Git/versioning chef d'orchestre ; **KISS, YAGNI, DRY, SOLID, CUPID** ; **100 % stdlib Python 3.10+**.
- Zéro dépendance codée en dur vers les modules compagnons (découverte par contrat `config/module.json` uniquement).
- Vérifications : `python plugin/scripts/validate.py --strict`, `agy plugin validate ./plugin --strict`, `python -m unittest discover -s tests -p "test_*.py" -v`.

## 4. Tasks & Pistes actives
<!-- AUTO:START:project-tasks:gravity -->
- **Tasks en attente (`tasks/`) :** aucune.
- **Tasks archivées (`tasks/archive/`) :**
  - [`2026-11-24-gravity-install-strict-flag.md`](../../tasks/archive/2026-11-24-gravity-install-strict-flag.md) (`done`)
  - [`2026-11-24-w1-gravity-overview.md`](../../tasks/archive/2026-11-24-w1-gravity-overview.md) (`done`)
  - [`2026-11-24-w2-gravity-export-integrity.md`](../../tasks/archive/2026-11-24-w2-gravity-export-integrity.md) (`done`)
  - *(+12 plus anciennes dans `tasks/archive/`)*
<!-- AUTO:END:project-tasks:gravity -->

### Pistes actives
- `dev` (`d15df43`) livre `PreInvocation` `--overview`, `bundle.py` export/import & skip racine `.agents/` ; release `main` sur accord humain ; alléger `init_env.py` (`1 452 L`).
