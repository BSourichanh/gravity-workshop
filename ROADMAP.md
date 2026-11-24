# Roadmap — Écosystème Gravity

## Séquence active (Lots 1 → 4)

### Lot 1 — Hub public `BSourichanh/gravity`
- Structurer le dépôt hub public (`AGENTS.md`, `README.md`, `ECOSYSTEM.md`, `projects.json`, `templates/`, `tracking/`, `specs/`, `handoffs/`, `archives/`).
- Garantir l'hygiène publique (`tracking/snapshots/` gitignoré, chemins relatifs `../<projet>`, zéro fuite de configuration locale).

### Lot 2 — Finalisation `gravity-bridge v0.1.0`
- Finaliser la release `v0.1.0` sur `../gravity-bridge` (micro-sidecars `agentapi`, boîte aux lettres SQLite WAL, 9 outils MCP stdio, tests).
- Retirer `gravity-bridge-spec.md` du dépôt produit (conception centralisée dans le hub `gravity/specs/`).

### Lot 3 — Migration `gravity-workflow v0.2.0`
- Renommer `gravity` en `gravity-workflow` (`gravity-workflow-plugin/`, commandes `/gravity-workflow`, profil `.agents/gravity-workflow/`).
- Mettre à jour `projects.json` et la fiche `tracking/projects/gravity-workflow.md` après bascule effective.

### Lot 4 — Mode public `gravity-architect` & alignement `gravity-metrics`
- Ajouter le mode public / filtrage des données locales sensibles dans `gravity-architect` (`sync_tracking.py`).
- Supprimer le dossier local `gravity_projects/` de `../gravity-architect` une fois la bascule validée vers `gravity/`.
- Aligner les références documentaires et métriques de `../gravity-metrics` sur `gravity-workflow`.

---

## Backlog moyen terme

- **Méta-installeur multi-plugins** dans `gravity/` : installation/mise à jour groupée des 4 plugins Gravity en bibliothèque standard Python 3.
- **MCP App observabilité `gravity-workflow`** : remplacer ou compléter le sidecar HTTP `4789` par une MCP App native (`App v2.34.0+`).
- **Alignement modèles Gemini 4 (`Neon` / `Hydrogen` / `Carbon`)** : mise à jour de `LEVEL_PRESETS` (`gravity-workflow`) et `pricing_catalog.json` (`gravity-metrics`).
- **Corrélation `.agents/gravity-workflow/profile.json` × `gravity-metrics`** : mesurer le ROI tokens des modes `evo` et `/caveman`.
- **MCP App `gravity-bridge v0.2.0`** : interface visuelle pour la boîte aux lettres et les fils inter-workspaces.
