# Écosystème Gravity

<!-- AUTO:START:ecosystem-meta -->
- **Espace de conception :** atelier courant *(lecture seule stricte sur les dépôts suivis)*
- **Dernier snapshot :** [`tracking/snapshots/ecosystem_snapshot.md`](tracking/snapshots/ecosystem_snapshot.md) *(2026-11-24)*
- **CLI locale `agy` :** `1.5.14` · **Plugins installés :** `gdrive@0.0.11`, `gemini-api@2.9.0`, `gravity@0.3.0`, `gravity-architect@0.5.1`, `gravity-bridge@0.3.1`, `gravity-metrics@0.5.1`, `gravity-workflow@0.4.0`, `gsheets@0.0.8`
- **Charte :** [`AGENTS.md`](AGENTS.md) · **Archives :** [`archives/README.md`](archives/README.md)
<!-- AUTO:END:ecosystem-meta -->

## 1. État des projets suivis

<!-- AUTO:START:ecosystem-projects -->
| Projet | Release (`main`) | Branche `dev` | Installé local | WIP | Fiche |
|---|---|---|---|---|---|
| **Gravity Core** (`../gravity`) | `v0.3.0` (`b7995a4`) | `0.3.0` (+5 vs `main`, +5 post-tag) | `0.3.0` *(aligné)* | **Propre** | [`gravity.md`](tracking/projects/gravity.md) |
| **Gravity Architect** (`../gravity-architect`) | `v0.5.1` (`d1dc3c9`) | `0.5.1` (+7 vs `main`, +7 post-tag) | `0.5.1` *(aligné)* | **Propre** | [`gravity-architect.md`](tracking/projects/gravity-architect.md) |
| **Gravity Workflow** (`../gravity-workflow`) | `v0.4.0` (`658d8b9`) | `0.4.0` (+5 vs `main`, +5 post-tag) | `0.4.0` *(aligné)* | **Propre** | [`gravity-workflow.md`](tracking/projects/gravity-workflow.md) |
| **Gravity Bridge** (`../gravity-bridge`) | `v0.3.1` (`bdcd9f7`) | `0.3.1` (+2 vs `main`, +2 post-tag) | `0.3.1` *(aligné)* | **Propre** | [`gravity-bridge.md`](tracking/projects/gravity-bridge.md) |
| **Gravity Metrics** (`../gravity-metrics`) | `v0.5.1` (`773f4c6`) | `0.5.1` (+5 vs `main`, +5 post-tag) | `0.5.1` *(aligné)* | **Propre** | [`gravity-metrics.md`](tracking/projects/gravity-metrics.md) |
<!-- AUTO:END:ecosystem-projects -->

## 2. Veille Antigravity

<!-- AUTO:START:ecosystem-antigravity -->
| Surface | Dernière release | Versions archivées | Détails |
|---|---|---|---|
| **Antigravity App** | `v2.35.0` | `v2.35.0`, `v2.34.0`, `v2.33.0`, `v2.32.2`, `v2.32.1` | [`tracking/antigravity/releases/app.md`](tracking/antigravity/releases/app.md) |
| **Antigravity CLI** | `v1.5.15` | `v1.5.15`, `v1.5.14`, `v1.5.13`, `v1.5.12`, `v1.5.11` | [`tracking/antigravity/releases/cli.md`](tracking/antigravity/releases/cli.md) |
| **IDE Extensions** | `v1.13.0` | `v1.13.0`, `v1.12.0`, `v1.11.0`, `v1.10.0`, `v1.9.0` | [`tracking/antigravity/releases/ide-extensions.md`](tracking/antigravity/releases/ide-extensions.md) |
| **Antigravity SDK** | `v0.1.24` | `v0.1.24`, `v0.1.23`, `v0.1.22`, `v0.1.21`, `v0.1.18` | [`tracking/antigravity/releases/sdk.md`](tracking/antigravity/releases/sdk.md) |
| **Antigravity IDE** | `v2.8.0` | `v2.8.0`, `v2.7.0`, `v2.6.0`, `v2.5.5`, `v2.5.2` | [`tracking/antigravity/releases/ide.md`](tracking/antigravity/releases/ide.md) |
<!-- AUTO:END:ecosystem-antigravity -->

Impact : [`IMPACT.md`](tracking/antigravity/IMPACT.md) · Audits : [`agents`](audits/agents/README.md) · [`code`](audits/code/README.md).

## 3. Spécifications & Tasks

<!-- AUTO:START:ecosystem-artifacts -->
- **Spécifications actives (`specs/`) :**
  - [`2026-11-23-backlog-idees-v0.3.md`](specs/2026-11-23-backlog-idees-v0.3.md) (`backlog`, cible : `gravity | gravity-workflow | gravity-metrics | gravity-bridge | gravity-architect`) — *Backlog d'idées futures — Écosystème Gravity (`v0.3+` / `v0.5+`)*
- **Spécifications archivées (`specs/archive/`) :** 26 *(ex. [`2026-11-24-gravity-userflow-v1.md`](specs/archive/2026-11-24-gravity-userflow-v1.md))*
- **Tasks en attente (`tasks/`) :** aucune *(modèle : [`tasks/_TEMPLATE.md`](tasks/_TEMPLATE.md))*.
- **Tasks archivées (`tasks/archive/`) :** 63 *(dernière : [`2026-11-24-w2-workflow-studio-evals.md`](tasks/archive/2026-11-24-w2-workflow-studio-evals.md))*
<!-- AUTO:END:ecosystem-artifacts -->

## 4. Hygiène & Pistes

### Alertes
<!-- AUTO:START:ecosystem-hygiene -->
- `gravity` : `dev` a 5 commit(s) d'avance sur `main` (`v0.3.0`).
- `gravity` : 5 commit(s) non tagué(s) sur `dev` après `v0.3.0` (`[Unreleased]`).
- `gravity-architect` : `dev` a 7 commit(s) d'avance sur `main` (`v0.5.1`).
- `gravity-architect` : 7 commit(s) non tagué(s) sur `dev` après `v0.5.1` (`[Unreleased]`).
- `gravity-workflow` : `dev` a 5 commit(s) d'avance sur `main` (`v0.4.0`).
- `gravity-workflow` : 5 commit(s) non tagué(s) sur `dev` après `v0.4.0` (`[Unreleased]`).
- `gravity-bridge` : `dev` a 2 commit(s) d'avance sur `main` (`v0.3.1`).
- `gravity-bridge` : 2 commit(s) non tagué(s) sur `dev` après `v0.3.1` (`[Unreleased]`).
- `gravity-metrics` : `dev` a 5 commit(s) d'avance sur `main` (`v0.5.1`).
- `gravity-metrics` : 5 commit(s) non tagué(s) sur `dev` après `v0.5.1` (`[Unreleased]`).
- `agy` local (`1.5.14`) en retrait par rapport à Google Antigravity CLI (`v1.5.15`).
- Plugins locaux : dossier(s) sans `plugin.json` (`android-cli-plugin`).
<!-- AUTO:END:ecosystem-hygiene -->

### Pistes
- **Clôturée (`2026-11-24`) :** [`2026-11-24-gravity-userflow-v1.md`](specs/archive/2026-11-24-gravity-userflow-v1.md) — `10` tasks / `2` vagues (`dev` + réinstall `--strict` `5/5`).
- **Backlog SRP & Releases :** `metrics/collector.py` (`3 124 L`), `bridge/core/store.py` (`2 191 L`), `workflow/python_ast.py` (`1 976 L`), `release_check.py` ; releases `main` sur accord humain.
