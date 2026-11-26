---
id: documentation-standard
layer: warm
domain: workflows
scope: [gravity-workshop, gravity, gravity-architect, gravity-workflow, gravity-metrics]
ssot: true
depends_on: [docs-index]
files:
  - AGENTS.md
  - README.md
  - ECOSYSTEM.md
  - projects.json
  - templates/repo-standard.md
  - docs/INDEX.md
  - specs/_TEMPLATE.md
  - tasks/_TEMPLATE.md
---

# Standard Documentaire 3 Couches (IA-First)

Convention d'organisation, de budgets et de source unique de vérité (SSOT) pour `gravity-workshop`.
**Hors-périmètre :** standard structurel des dépôts plugins publics ([`templates/repo-standard.md`](../../templates/repo-standard.md)).

## Architecture 3 couches (Hot / Warm / Cold)

| Couche | Dossiers / Fichiers | Budget maximal | Rôle pour l'IA |
|---|---|---|---|
| **Hot** | `AGENTS.md` | `<= 2 500 o` | Charte chef de projet, posture RO, mono-workspace (`Porte 3`) |
| **Hot** | `ECOSYSTEM.md` | `<= 6 000 o` | Tableau de bord synthétique, alertes, pistes actives |
| **Hot** | `tracking/projects/*.md` | `<= 3 500 o` | État courant + dernière release + invariants par dépôt |
| **Hot** | `tracking/antigravity/IMPACT.md` | `<= 6 000 o` | Impacts plateforme Antigravity |
| **Hot** | `specs/*.md`, `tasks/*.md` | `<= 5` code/task | Conception (`Spec ID`) et lots actifs (`Task ID`, `Spec source`) |
| **Warm** | `docs/INDEX.md` + `docs/<domain>/*.md` | `<= 4 000 o` / fiche | Connaissance transverse stable, chargée à la demande |
| **Warm** | `docs/conception/00..05.md` | Hors plafond 4 000 o | Dossier de conception complet M1 (`DEC-ARCH-01`, `M2–M6`) |
| **Cold** | `audits/`, `specs/archive/`, `tasks/archive/`, `archives/`, `tracking/antigravity/releases/` | Non borné | Historique brut et audits séparés (`code` vs `agents`) |

## Schéma YAML obligatoire (`docs/<domain>/*.md` & `docs/INDEX.md`)

Chaque fiche Warm débute par ce frontmatter minimal :
- `id` : slug kebab-case unique globalement.
- `layer` : toujours `warm`.
- `domain` : `index | architecture | contracts | workflows | reference`.
- `scope` : liste parmi `gravity-workshop`, `gravity`, `gravity-architect`, `gravity-workflow`, `gravity-metrics`.
- `ssot` : `true` si la fiche fait autorité sur son sujet, `false` si synthèse/index.
- `depends_on` : liste d'`id` de fiches Warm prérequises.
- `files` : chemins relatifs à la racine de l'atelier (`../<repo>/...` ou locaux).

## Règles de rédaction & traçabilité (`Porte 1`)
- **Isolation `AGENTS.md` (`always_on`) :** garder `AGENTS.md` minimal (`<= 2 500 o`) ; procédures détaillées en Warm (`docs/`) et conception en `docs/conception/`.
- **Gabarits obligatoires :** toute spec déclare `Spec ID`, `Statut` (`draft|validated|superseded`), `Critères d'acceptation` et table `TASK-*` ([`specs/_TEMPLATE.md`](../../specs/_TEMPLATE.md)) ; toute task déclare `Task ID`, `Spec ID`, `Spec source`, `Acceptance Criteria Covered` et `## Ancres exactes` ([`tasks/_TEMPLATE.md`](../../tasks/_TEMPLATE.md)).
- **Zéro chemin machine :** aucun chemin absolu système ou utilisateur ; UTF-8 sans BOM, LF (`\n`), liens Markdown relatifs valides, 0 reliquat legacy.
- **Frontière SSOT :** `gravity-workshop/docs/` détient la vérité transverse ; `../<repo>/{README.md,docs/}` détient la doc utilisateur publique.
