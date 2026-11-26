# Task — `gravity-metrics` : Retrait serveur MCP & bascule vers Gravity Core

- **Vague :** `2`
- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-25-w1-gravity-metrics-technical-and-cli`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-25-unified-metrics-live-dashboard.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Retirer complètement le serveur MCP et le widget HTML de `gravity-metrics` (`plugin/mcp_config.json` et tout le dossier `plugin/mcp/`), passer `config/module.json` en mode `"ui": {"mode": "none", "target": "gravity"}`, et rediriger le hook `PreInvocation` (`/gravity-metrics`), `validate.py`, `install.py` et la documentation vers l'interface unifiée `open_gravity_dashboard` (`gravity_dashboard`).

## Décisions figées
- **Suppression complète MCP côté `gravity-metrics` :** supprimer `plugin/mcp_config.json`, tout le dossier `plugin/mcp/` (`server.py`, `widget_html.py`, `ui/*`) et `tests/test_mcp_server.py`.
- **Contrat `module.json` :** `"ui": {"mode": "none", "target": "gravity"}` (conforme `audit_checks.py::ALLOWED_UI_MODES`).
- **Handoff `PreInvocation` :** dans `pre_invocation_metrics.py`, `/gravity-metrics` (ou `pending`/`record`/`stop`) génère un handoff vers `open_gravity_dashboard` sur le serveur `gravity_dashboard` avec `{"view": "metrics", ...}` (et `metrics_sub` / `target` si pertinent).
- **Budgets stricts docs :** `plugin/rules/AGENTS.md <= 600` octets UTF-8 (LF sans BOM) ; `plugin/skills/gravity-metrics/SKILL.md <= 6 000` octets ; `AGENTS.md` racine `<= 2 500` octets.
- **Nettoyage `validate.py` & `install.py` :** retirer `_validate_mcp_config`, `_run_mcp_dry_run`, `"mcp"` des dossiers requis, et `"mcp/server.py"` de `EXEC_SCRIPTS`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/config/module.json` *(code)*
  - `plugin/hooks/pre_invocation_metrics.py` *(code)*
  - `plugin/scripts/validate.py` *(code)*
  - `install.py` *(code)*
  - `plugin/mcp_config.json` *(supprimé, code)*
  - Suppression du dossier `plugin/mcp/` (`server.py`, `widget_html.py`, `ui/*`) et `tests/test_mcp_server.py`
  - Docs : `plugin/rules/AGENTS.md`, `plugin/skills/gravity-metrics/SKILL.md`, `plugin/README.md`, `README.md`, `AGENTS.md`, `CHANGELOG.md` *(non-code)*
  - Tests : `tests/test_hook.py`, `tests/test_lifecycle_and_ux_v050.py`, `tests/test_validate.py` *(non-code)*
- **Exclu :** `plugin/metrics/*`, `../gravity/*`.

## Ancres exactes
- `plugin/config/module.json::ui (~L18-L21)` — *basculer `"mode": "transition-mcp"` vers `"mode": "none"` en conservant `"target": "gravity"`.*
- `plugin/hooks/pre_invocation_metrics.py::_build_handoff_system_message (~L118-L138)` & `_run_metrics_command (~L141-L446)` — *remplacer `open_metrics_dashboard` / `gravity-metrics_dashboard` par `open_gravity_dashboard` / `gravity_dashboard` avec `view="metrics"` (et `metrics_sub`/`target`).*
- `plugin/scripts/validate.py::_run_hook_dry_runs (~L45-L50,L127-L194,L326-L578,L776,L857,L889)` — *retirer `"mcp"`, `"widget_html"`, `_validate_mcp_config`, `_run_mcp_dry_run`, et vérifier `open_gravity_dashboard` dans les dry-runs hook.*
- `install.py::EXEC_SCRIPTS (~L20-L26,L180-L181)` — *retirer `"mcp/server.py"` et mettre à jour le message d'accueil vers le tableau de bord Gravity Core.*
- `plugin/mcp_config.json::mcpServers (~L1-L8)` — *supprimer ce fichier ainsi que le dossier `plugin/mcp/`.*
- `tests/test_hook.py`, `tests/test_lifecycle_and_ux_v050.py`, `tests/test_validate.py` — *adapter les assertions sur `open_gravity_dashboard` et supprimer `tests/test_mcp_server.py`.*
- `plugin/rules/AGENTS.md`, `plugin/skills/gravity-metrics/SKILL.md`, `plugin/README.md`, `README.md`, `AGENTS.md`, `CHANGELOG.md` — *mettre à jour les références dashboard et ajouter entrée `[Unreleased]` (`plugin/rules/AGENTS.md <= 600` o).*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF.
- `plugin/rules/AGENTS.md <= 600` octets ; `AGENTS.md` `<= 2 500` octets ; `SKILL.md <= 6 000` octets.
- Zéro référence résiduelle active à `open_metrics_dashboard` ou `gravity-metrics_dashboard` dans le plugin.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `plugin/mcp/` et `plugin/mcp_config.json` n'existent plus ; `plugin/config/module.json` a `ui.mode == "none"`.
- [ ] `/gravity-metrics` génère un handoff `PreInvocation` vers `open_gravity_dashboard` (`gravity_dashboard`, `view="metrics"`).
- [ ] `plugin/rules/AGENTS.md` mesure `<= 600` octets.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin
  python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Confirmation de suppression de `plugin/mcp/` & `mcp_config.json`, taille exacte en octets de `plugin/rules/AGENTS.md`, résumé tests et résultat des 3 vérifications, confirmation `CHANGELOG.md`.
