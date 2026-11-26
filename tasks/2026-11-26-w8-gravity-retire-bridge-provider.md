# Task — `gravity` : Retrait du fournisseur legacy `bridge_provider.py`

- **Task ID :** `TASK-CORE-01c`
- **Spec ID :** `SPEC-CORE-01`
- **Spec source :** `specs/2026-11-26-spec-core-01-dashboard-spi-and-ui.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `ready`
- **Vague :** `8`
- **Nom de vague :** `M4 Gravity — Retire Bridge Provider`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w7-gravity-dashboard-live-and-mcp`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Supprimer définitivement le fournisseur SQLite legacy `plugin/dashboard/providers/bridge_provider.py` (`450` L sur `main`) après le basculement atomique de `dashboard/__init__.py` + `dashboard/api.py` (`TASK-CORE-01a`) et de `mcp/server.py` + `live_provider.py` (`TASK-CORE-01b`), et nettoyer les derniers tests/assertions associés à `get_bridge_state`.

## Décisions figées
- Décision 1 : Aucun résidu d'import `bridge_provider` ou `get_bridge_state` ne doit subsister dans `plugin/` ou `tests/`.
- Décision 2 : Conserver le lot borné (`1/5` fichier code) afin de respecter le plafond `<= 5` fichiers code de `Porte 2`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/dashboard/providers/bridge_provider.py` *(code supprimé, 1/5)*
  - `tests/test_dashboard_providers.py`, `tests/test_mcp_server.py` *(tests nettoyés, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** suppression de `architect_provider.py` (`TASK-CORE-02a`), `metrics_provider.py` (`TASK-CORE-02b`), `workflow_provider.py` (`TASK-CORE-04`).

## Ancres exactes
- `plugin/dashboard/providers/bridge_provider.py::get_bridge_state (~L365-L450)` — *suppression complète du module SQLite legacy (`450` L sur `main`)*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, zéro import `bridge_provider` ou `get_bridge_state`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `plugin/dashboard/providers/bridge_provider.py` supprimé ; `import dashboard` et `import mcp.server` passent sans erreur.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest tests/test_dashboard_providers.py tests/test_mcp_server.py
  ```

## Retour attendu pour l'atelier
Fournir confirmation de suppression de `bridge_provider.py`, résultats `unittest` et confirmation `CHANGELOG.md`.
