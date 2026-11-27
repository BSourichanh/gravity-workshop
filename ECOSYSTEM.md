# Écosystème Gravity (`DEC-ARCH-01` · `main`)

<!-- AUTO:START:ecosystem-meta -->
- **Espace de conception :** atelier courant *(lecture seule stricte sur les dépôts suivis)*
- **Dernier snapshot :** [`tracking/snapshots/ecosystem_snapshot.md`](tracking/snapshots/ecosystem_snapshot.md) *(2026-11-27)*
- **CLI locale `agy` :** `1.5.17` · **Plugins installés :** `gdrive@0.0.11`, `gravity@0.4.0`, `gravity-architect@0.6.0`, `gravity-metrics@0.6.0`, `gravity-workflow@0.5.0`
- **Charte :** [`AGENTS.md`](AGENTS.md)
<!-- AUTO:END:ecosystem-meta -->

## 1. État des projets suivis (`DEC-ARCH-01` Option C2)

<!-- AUTO:START:ecosystem-projects -->
| Projet | Release (`main`) | Branche `dev` | Installé local | WIP | Fiche |
|---|---|---|---|---|---|
| **Gravity Core** (`../gravity`) | `v0.4.0` (`72ed2b6`) | `0.4.0` (+4 vs `main`, +4 post-tag) | `0.4.0` *(aligné)* | **Propre** | [`gravity.md`](tracking/projects/gravity.md) |
| **Gravity Architect** (`../gravity-architect`) | `v0.6.0` (`67dd3b5`) | `0.6.0` (+1 vs `main`, +1 post-tag) | `0.6.0` *(aligné)* | **Propre** | [`gravity-architect.md`](tracking/projects/gravity-architect.md) |
| **Gravity Workflow** (`../gravity-workflow`) | `v0.5.0` (`9d847de`) | `0.5.0` (+1 vs `main`, +1 post-tag) | `0.5.0` *(aligné)* | **Propre** | [`gravity-workflow.md`](tracking/projects/gravity-workflow.md) |
| **Gravity Metrics** (`../gravity-metrics`) | `v0.6.0` (`1811006`) | `0.6.0` (+3 vs `main`, +3 post-tag) | `0.6.0` *(aligné)* | **Propre** | [`gravity-metrics.md`](tracking/projects/gravity-metrics.md) |
<!-- AUTO:END:ecosystem-projects -->

## 2. Veille Antigravity

<!-- AUTO:START:ecosystem-antigravity -->
| Surface | Dernière release | Versions archivées | Détails |
|---|---|---|---|
| **Antigravity App** | `v2.35.2` | `v2.35.2`, `v2.35.1`, `v2.35.0`, `v2.34.0`, `v2.33.0` | [`tracking/antigravity/releases/app.md`](tracking/antigravity/releases/app.md) |
| **Antigravity CLI** | `v1.5.16` | `v1.5.16`, `v1.5.15`, `v1.5.14`, `v1.5.13`, `v1.5.12` | [`tracking/antigravity/releases/cli.md`](tracking/antigravity/releases/cli.md) |
| **IDE Extensions** | `v1.13.0` | `v1.13.0`, `v1.12.0`, `v1.11.0`, `v1.10.0`, `v1.9.0` | [`tracking/antigravity/releases/ide-extensions.md`](tracking/antigravity/releases/ide-extensions.md) |
| **Antigravity SDK** | `v0.1.24` | `v0.1.24`, `v0.1.23`, `v0.1.22`, `v0.1.21`, `v0.1.18` | [`tracking/antigravity/releases/sdk.md`](tracking/antigravity/releases/sdk.md) |
| **Antigravity IDE** | `v2.8.0` | `v2.8.0`, `v2.7.0`, `v2.6.0`, `v2.5.5`, `v2.5.2` | [`tracking/antigravity/releases/ide.md`](tracking/antigravity/releases/ide.md) |
<!-- AUTO:END:ecosystem-antigravity -->

Impacts : [`IMPACT.md`](tracking/antigravity/IMPACT.md) · Audits : [`agents`](audits/agents/README.md) · [`code`](audits/code/README.md).

## 3. Spécifications & Tasks

<!-- AUTO:START:ecosystem-artifacts -->
- **Spécifications actives (`specs/`) :** aucune *(modèle : [`specs/_TEMPLATE.md`](specs/_TEMPLATE.md))*.
- **Spécifications archivées (`specs/archive/`) :** 65 *(ex. [`2026-11-27-hexagonal-ddd-documentation.md`](specs/archive/2026-11-27-hexagonal-ddd-documentation.md))*
- **Tasks en attente (`tasks/`) :** aucune *(modèle : [`tasks/_TEMPLATE.md`](tasks/_TEMPLATE.md))*.
- **Tasks archivées (`tasks/archive/`) :** 171 *(dernière : [`2026-11-27-w4-workshop-docs-consistency.md`](tasks/archive/2026-11-27-w4-workshop-docs-consistency.md))*
<!-- AUTO:END:ecosystem-artifacts -->

## 4. Hygiène & Feuille de route (`M4–M6`)

### Alertes
<!-- AUTO:START:ecosystem-hygiene -->
- `gravity` : `dev` a 4 commit(s) d'avance sur `main` (`v0.4.0`).
- `gravity` : 4 commit(s) non tagué(s) sur `dev` après `v0.4.0` (`[Unreleased]`).
- `gravity-architect` : `dev` a 1 commit(s) d'avance sur `main` (`v0.6.0`).
- `gravity-architect` : 1 commit(s) non tagué(s) sur `dev` après `v0.6.0` (`[Unreleased]`).
- `gravity-workflow` : `dev` a 1 commit(s) d'avance sur `main` (`v0.5.0`).
- `gravity-workflow` : 1 commit(s) non tagué(s) sur `dev` après `v0.5.0` (`[Unreleased]`).
- `gravity-metrics` : `dev` a 3 commit(s) d'avance sur `main` (`v0.6.0`).
- `gravity-metrics` : 3 commit(s) non tagué(s) sur `dev` après `v0.6.0` (`[Unreleased]`).
<!-- AUTO:END:ecosystem-hygiene -->

### Pistes actives (`ROADMAP.md`)
- **`SPEC-UX-02` intégrée sur `dev` & réinstallée (`4/4` `PASS` `12/12` `check-installed`) :** fiabilisation & UX sélection sessions (`151 615` o `< 150 KiB`, `<optgroup>` Actives/Récentes/Archivées, anti-fermeture `<select>`, fallback SPI-1 `archive_only`, slide-over fiable, pagination `X / Y`, passerelle « Ouvrir cockpit », `live-meta` léger). En attente accord humain pour release `main`/tags.
- **`SPEC-UX-01` intégrée sur `dev` (`4/4` `PASS`):** refonte UI/UX cockpit, stepper 4 phases, 4 axes tokens, diff audits A/B, continuité `/gravity`, auto-clôture hybride.
- **Releases `2026-11-27` (`main`):** `gravity` `v0.4.0`, `gravity-workflow` `v0.5.0`, `gravity-architect` `v0.6.0`, `gravity-metrics` `v0.6.0`.
