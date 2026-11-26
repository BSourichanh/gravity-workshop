# Gravity Workshop

Atelier privé de conception, planification par vagues (`specs/`, `tasks/`) et suivi **Hot / Cold** de l'écosystème **Gravity** (`BSourichanh/gravity-workshop`, ex-`gravity-studio`).

> **Posture lecture seule stricte :** aucune modification directe dans les dépôts suivis (`../gravity`, `../gravity-architect`, `../gravity-workflow`, `../gravity-metrics`). Les évolutions sont spécifiées ici puis exécutées sur `dev` via `/swarm` + `swarm_wave.py` (ou `run_workflow` en opt-in).

## Dépôts suivis

| Dépôt | Chemin relatif | Rôle |
|---|---|---|
| **Gravity Core** | [`../gravity`](../gravity) | Socle `$GRAVITY_HOME`, registre modules, `/gravity update` et MCP App dashboard unifiée |
| **Gravity Architect** | [`../gravity-architect`](../gravity-architect) | Conception, suivi Hot/Cold, `sync_tracking.py`, veille Antigravity et audits code |
| **Gravity Workflow** | [`../gravity-workflow`](../gravity-workflow) | Orchestration Swarm / `run_workflow`, garde-fous `PreToolUse`, evals et `/caveman` |
| **Gravity Metrics** | [`../gravity-metrics`](../gravity-metrics) | Collecte coûts/tokens/sessions, jalons et résolution atelier/code |

## Arborescence clé & budgets Hot

- [`AGENTS.md`](AGENTS.md) *(<= 2 500 o)* — Charte chef de projet, cycle en 4 phases et invariants.
- [`ECOSYSTEM.md`](ECOSYSTEM.md) *(<= 6 000 o)* — Tableau de bord synthétique, alertes et pistes actives.
- [`ROADMAP.md`](ROADMAP.md) — Lots actifs et backlog moyen terme.
- [`projects.json`](projects.json) — Manifeste des dépôts suivis (chemins relatifs `../<projet>`), budgets Hot et veille.
- [`specs/`](specs/) & [`tasks/`](tasks/) — Spécifications actives et briefs autonomes par vagues (`archive/` en couche Cold).
- [`tracking/`](tracking/) — Fiches Hot [`projects/*.md`](tracking/projects/_TEMPLATE.md) *(<= 3 500 o)*, [`IMPACT.md`](tracking/antigravity/IMPACT.md) *(<= 6 000 o)* et snapshots locaux gitignorés (`tracking/snapshots/`).
- [`templates/repo-standard.md`](templates/repo-standard.md) — Standard structurel commun des dépôts plugins.
- [`audits/`](audits/agents/README.md) & [`archives/`](archives/README.md) — Couche Cold : audits agents (`audits/agents/`), audits code (`audits/code/`) et changelogs archivés.

## Commandes de pilotage

```powershell
# Synchroniser l'état local + delta éditorial (offline)
python "$HOME\.gemini\config\plugins\gravity-architect\scripts\sync_tracking.py" --workspace . --offline --print-delta

# Valider la conformité Hot/Cold et les tâches sans modifier les fichiers
python "$HOME\.gemini\config\plugins\gravity-architect\scripts\sync_tracking.py" --workspace . --offline --check
```

Sous Antigravity, utiliser `/gravity-architect` (lecture seule 0-token, `spec`, `task`, `sync`, `audit`, `archive`).
