# Task — `gravity-metrics` : Retrait serveur MCP legacy lot 1 (`plugin/mcp/*` cœur & `app_js`)

- **Task ID :** `TASK-MET-03b`
- **Spec ID :** `SPEC-MET-01`
- **Spec source :** `specs/2026-11-26-spec-met-01-metrics-collector-locks-and-spi.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `done` *(commit `refonte/socle` : `d15cd76`)*
- **Vague :** `10`
- **Nom de vague :** `M5 Metrics — Retire Legacy MCP Core`
- **Dépôt cible :** `gravity-metrics` (../gravity-metrics)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w9-metrics-install-validate-cli-resolver`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Retirer la première tranche des modules MCP autonomes hérités de `main` (`plugin/mcp/__init__.py`, `plugin/mcp/server.py`, `plugin/mcp/widget_html.py`, `plugin/mcp/ui/__init__.py`, `plugin/mcp/ui/app_js.py`, totalisant `3 487` L sur `main` et déjà retirés sur `archive/pre-refonte-dev`) ainsi que `tests/test_mcp_server.py`, conformément à `DEC-ARCH-01` et `SPI-1` (`gravity_dashboard` unique dans `gravity`).

## Décisions figées
- Décision 1 : `gravity-metrics` n'expose plus aucun serveur MCP local (`ui.mode: "none"`, `ui.target: "gravity"`).
- Décision 2 : Conserver la séparation `<= 5` fichiers code en répartissant les retraits `plugin/mcp/*` entre `TASK-MET-03b` (`5` fichiers) et `TASK-MET-03c` (`5` fichiers).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/mcp/__init__.py` *(code supprimé, 1/5)*
  - `plugin/mcp/server.py` *(code supprimé, 2/5)*
  - `plugin/mcp/widget_html.py` *(code supprimé, 3/5)*
  - `plugin/mcp/ui/__init__.py` *(code supprimé, 4/5)*
  - `plugin/mcp/ui/app_js.py` *(code supprimé, 5/5)*
  - `tests/test_mcp_server.py` *(test supprimé, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** `plugin/mcp/ui/{charts,markdown_view,styles}.py`, `plugin/mcp_config.json`, `plugin/metrics/bridge_links.py` (`TASK-MET-03c`).

## Ancres exactes
- `plugin/mcp/__init__.py (~L1-L2)` — *suppression du package MCP autonome hérité de `main` (`<module>` docstring uniquement)*
- `plugin/mcp/server.py::handle_jsonrpc_message (~L1-L1154)` — *suppression du serveur MCP autonome (remplacé par `gravity_dashboard` `SPI-1`)*
- `plugin/mcp/widget_html.py::render_mcp_widget_html (~L7-L39)` — *suppression du générateur HTML MCP autonome*
- `plugin/mcp/ui/__init__.py::__all__ (~L1-L14)` — *suppression du sous-package UI MCP autonome*
- `plugin/mcp/ui/app_js.py::APP_JS (~L1-L2278)` — *suppression du monolithe UI JS hérité de `main`*

## Invariants à respecter
- Branche `refonte/socle`, 0 import vers `plugin/mcp` restant dans `gravity-metrics`.

## Critères d'acceptation & Vérifications obligatoires
- [x] Les 5 fichiers `plugin/mcp/*` listés et `tests/test_mcp_server.py` supprimés proprement.
- [x] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [x] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir liste des fichiers supprimés, résultat `unittest` et confirmation `CHANGELOG.md`.
