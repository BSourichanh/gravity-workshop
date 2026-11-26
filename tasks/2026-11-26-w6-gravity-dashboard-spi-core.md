# Task — `gravity` : Dispatcher `SPI-1` & cœur providers (`spi`, `__init__`, `core`, `dashboard/__init__`, `api`)

- **Task ID :** `TASK-CORE-01a`
- **Spec ID :** `SPEC-CORE-01`
- **Spec source :** `specs/2026-11-26-spec-core-01-dashboard-spi-and-ui.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `ready`
- **Vague :** `6`
- **Nom de vague :** `M4 Gravity — Dashboard SPI Core`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w5-gravity-shared-signal-bus-and-spi`
- **Profil workflow :** `deep`

---

## Contexte & Objectif
Créer le dispatcher `SPI-1` (`plugin/dashboard/providers/spi.py`) exécutant les scripts compagnons `scripts/dashboard_provider.py` en sous-processus (`shell=False`, timeout `15s`) depuis `core/modules.json`, nettoyer les helpers SQLite legacy de `providers/__init__.py`, adapter `core_provider.py`, et mettre à jour atomiquement `dashboard/__init__.py` + `dashboard/api.py` (retrait de `get_bridge_state` et correction `"0/8"` -> `"0/0"`).

## Décisions figées
- Décision 1 : Aucun import direct de code interne compagnon ni lecture directe SQLite/`history.jsonl` dans `gravity/plugin/dashboard/providers/`.
- Décision 2 : Fallback texte/statut propre si un module n'expose pas encore `dashboard` (`SPI-1`) ou dépasse `15s` ; mise à jour atomique de `dashboard/__init__.py` et `dashboard/api.py` pour éviter tout `ImportError`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/dashboard/providers/spi.py` *(code, 1/5)*
  - `plugin/dashboard/providers/__init__.py` *(code, 2/5)*
  - `plugin/dashboard/providers/core_provider.py` *(code, 3/5)*
  - `plugin/dashboard/__init__.py` *(code, 4/5)*
  - `plugin/dashboard/api.py` *(code, 5/5)*
  - `tests/test_dashboard_spi.py`, `tests/test_dashboard_providers.py` *(tests, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** `generic_provider.py`, `live_provider.py`, `live_progress.py`, `mcp/server.py`, `mcp/tools_schema.py` (`TASK-CORE-01b`) et retrait `bridge_provider.py` (`TASK-CORE-01c`).

## Ancres exactes
- `plugin/dashboard/providers/spi.py::invoke_dashboard_provider (~L1-L240)` — *new file : exécution `shell=False` timeout `15s` (`--view`, `--since-signature`, `--action`, `--json`) via `core/modules.json`*
- `plugin/dashboard/providers/__init__.py::unchanged_response (~L56-L319)` — *retirer `open_sqlite_ro (~L204-L218)` et références legacy ; conserver `unchanged_response` & `enforce_payload_budget`*
- `plugin/dashboard/providers/core_provider.py::get_overview (~L60-L148)` — *exposer capacités `SPI-1` et statut `_shared` dans `get_overview`*
- `plugin/dashboard/__init__.py::__all__ (~L6-L27)` — *retirer l'import et l'export `get_bridge_state` (`~L9, ~L21`) atomiquement avec `dashboard/api.py`*
- `plugin/dashboard/api.py::build_initial_summary (~L16-L132)` — *retirer `get_bridge_state`, remplacer le repli `"0/8"` (`~L79`) par `"0/0"` et utiliser `spi.py`*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `< 600` L par module, plafond réponse `450 000` B, fast-path `unchanged: true`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `spi.py` exécute uniquement des chemins résolus sous `plugin_dir` sans `shell=True`, avec timeout `15s`.
- [ ] Plus aucun `"0/8"`, `open_sqlite_ro` ni `get_bridge_state` dans `dashboard/__init__.py`, `dashboard/api.py` et `providers/__init__.py`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest tests/test_dashboard_spi.py tests/test_dashboard_providers.py
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés/créés, résultats tests `SPI-1` et confirmation `CHANGELOG.md`.
