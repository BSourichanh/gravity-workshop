# Intégration Architecture Hexagonale & DDD dans la documentation Gravity

- **Spec ID :** `SPEC-DOC-01`
- **Date :** 2026-11-27
- **Statut :** `validated`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`, `AC-4`, `AC-5`
- **Projets impactés :** `gravity-workshop` | `gravity` | `gravity-architect` | `gravity-workflow`
- **Tasks :**
  - [`2026-11-27-w3-workshop-hexagonal-ddd-docs.md`](../tasks/2026-11-27-w3-workshop-hexagonal-ddd-docs.md)
  - [`2026-11-27-w3-gravity-hexagonal-ddd-docs.md`](../tasks/2026-11-27-w3-gravity-hexagonal-ddd-docs.md)
  - [`2026-11-27-w3-architect-hexagonal-ddd-templates.md`](../tasks/2026-11-27-w3-architect-hexagonal-ddd-templates.md)
  - [`2026-11-27-w3-workflow-hexagonal-ddd-rules.md`](../tasks/2026-11-27-w3-workflow-hexagonal-ddd-rules.md)

---

## 1. Problème & Critères de succès

L'écosystème Gravity applique déjà de fait des frontières proches du **Domain-Driven Design (DDD)** et de l'**Architecture Hexagonale (Ports & Adapters)** (*Shared Kernel* `gravity_shared`, contrats `config/module.json`, ports `SPI-1..4`, façades et adapteurs CLI/MCP/hooks/$GRAVITY_HOME), mais ces concepts ne figurent nulle part dans la documentation ni dans les règles d'ingénierie (`KISS, YAGNI, DRY, SOLID, CUPID`).

**Critères d'acceptation :**
- **AC-1 (`gravity-workshop`) :** Créer la fiche Warm [`docs/architecture/hexagonal-and-ddd.md`](../docs/architecture/hexagonal-and-ddd.md) (`<= 4 000` o, frontmatter YAML conforme, `ssot: true`) cartographiant *Bounded Contexts*, langage ubiquitaire, *Shared Kernel*, ports `SPI-1..4`, adapteurs et matrice de proportionnalité KISS/YAGNI ; mettre à jour `docs/INDEX.md` (`<= 4 000` o), `docs/architecture/ecosystem-topology.md` (`<= 4 000` o) et `templates/repo-standard.md`.
- **AC-2 (`gravity`) :** Ajouter `## 6. Lecture DDD & Architecture Hexagonale pragmatique` dans `docs/architecture.md`, un point pragmatique sous `## 3. Règles d'ingénierie & qualité logicielle` dans `docs/repo-standard.md` et actualiser `docs/README.md`.
- **AC-3 (`gravity-architect`) :** Enrichir de façon légère et proportionnée `plugin/templates/spec-template.md` (`## 4. Architecture retenue`) et `plugin/templates/audit-code-template.md` (`## 2. Qualité d'ingénierie`).
- **AC-4 (`gravity-workflow`) :** Enrichir `06-engineering-principles.md` (`trigger: model_decision`, `0` token `always_on`) avec une section pragmatique Hexagonal/DDD alignée byte-à-byte entre `plugin/templates/` et `workspace-template/`, aligner `AGENTS.md` (templates), `plugin/agents/planner.md` (sans rendre Hexagonal/DDD bloquant `MAJOR` dans `reviewer.md`), `references/02-charter-and-rules.md` et `docs/safety-and-hooks.md`.
- **AC-5 (Parité & Hygiène) :** Maintenir la parité byte-à-byte entre `gravity-workshop/{specs/_TEMPLATE.md, audits/code/_TEMPLATE.md}` et `gravity-architect/plugin/templates/{spec-template.md, audit-code-template.md}` (`0` alerte de dérive), UTF-8 sans BOM, LF, budgets Hot/Warm respectés, 0 chemin absolu et 100 % des `verify_commands` au vert.

---

## 2. Capacités existantes vérifiées

- `gravity-workshop/docs/` expose la couche Warm IA-First (index `docs/INDEX.md`, topologie `ecosystem-topology.md`, `contracts/storage-and-signals.md`) plafonnée à `4 000` o/fiche.
- `gravity/docs/{architecture.md, repo-standard.md, README.md}` porte la documentation publique de référence et les principes `KISS, YAGNI, DRY, SOLID, CUPID`.
- `gravity-architect/plugin/templates/` détient la source canonique des gabarits vérifiés par `collect_atelier_hygiene_alerts()` (`spec-template.md`, `audit-code-template.md`).
- `gravity-workflow/` porte `06-engineering-principles.md` (`trigger: model_decision`, copié dans `workspace-template/` et vérifié byte-à-byte par `plugin_validator.py` et `tests/test_validators.py`).

---

## 3. Options & Arbitrage

| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Cartographie pragmatique + enrichissement `06-engineering-principles.md`** | `0` token `always_on`, aligne atelier + docs publiques + templates, protège contre la sur-ingénierie KISS/YAGNI | Demande une parité stricte entre templates `workshop`/`architect` et `plugin/templates`/`workspace-template` | **Retenue** |
| **B — Atelier `gravity-workshop` uniquement** | Coût minimal, zéro PR sur les plugins | Les développeurs et agents cibles via `/gravity-workflow init` ne voient pas le guide ni la règle | Rejetée |
| **C — Stack opt-in dédiée `--with-stack ddd` + `MAJOR` dans `reviewer.md`** | Forte visibilité DDD | Sur-ingénierie fréquente sur scripts stdlib légers, complexification CLI/validateurs | Rejetée |

---

## 4. Architecture retenue

### Cartographie DDD & Hexagonale de l'écosystème Gravity

| Concept DDD / Hexagonal | Traduction concrète dans Gravity |
|---|---|
| **Bounded Contexts** | 4 contextes autonomes (`core` `gravity`, `architect` `gravity-architect`, `workflow` `gravity-workflow`, `metrics` `gravity-metrics`) + plan de pilotage privé `gravity-workshop` |
| **Shared Kernel** | `gravity/shared/gravity_shared/` (`atomic_io`, `file_lock`, `path_safety`, `hook_runtime`, `installer_core`, `validator_core`, `transcript_reader`, `signal_bus`) projeté en RO vers `*/plugin/_shared/` |
| **Ports entrants / sortants (SPI)** | Contrats `config/module.json` (`SPI-1..4`), `scripts/dashboard_provider.py` (`SPI-1`), `capture_policy` (`SPI-2`), enveloppe `signal_v1` (`SPI-3`), schéma `wave_plan_v1` |
| **Adapteurs primaires & secondaires** | **Entrants :** CLI (`init_env.py`, `cli.py`, `sync_tracking.py`), serveur MCP (`mcp/server.py`), hooks Antigravity (`hooks/*.py`). **Sortants :** stockage `$GRAVITY_HOME/<mod>/`, fichiers JSONL/transcripts, `git worktree` |

### Règle de proportionnalité KISS / YAGNI
- **Appliquer** dès qu'un composant possède des règles métier complexes, plusieurs adapteurs I/O (CLI, MCP, hooks) ou une frontière partagée (`SPI`, contrat JSON).
- **S'abstenir** sur les scripts utilitaires linéaires, wrappers minces ou helpers mono-usage : ne jamais introduire de hiérarchie d'interfaces/repositories spéculative sans second adapteur ou besoin de test isolé avéré.

---

## 5. Impacts & Invariants vérifiés

- Contrôle effectué contre les fiches projet dans [`tracking/projects/`](../tracking/projects/_TEMPLATE.md) et [`docs/conception/00-INDEX.md`](../docs/conception/00-INDEX.md).
- **Budgets tokens :** `docs/INDEX.md`, `docs/architecture/ecosystem-topology.md`, `docs/architecture/hexagonal-and-ddd.md` restent strictement `<= 4 000` o ; `AGENTS.md` (atelier non touché ; templates workflow `<= 2 500` o) ; `06-engineering-principles.md` reste en `trigger: model_decision` (`0` token `always_on`).
- **Coexistence `SPEC-MET-06` :** les tasks de `SPEC-DOC-01` sont isolées en **Vague 3** sans chevauchement avec les Vagues 1 et 2 actives.

---

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-DOC-01a` | `3` | `gravity-workshop` | [`2026-11-27-w3-workshop-hexagonal-ddd-docs.md`](../tasks/2026-11-27-w3-workshop-hexagonal-ddd-docs.md) | Fiche Warm `hexagonal-and-ddd.md`, index/topologie, `repo-standard.md` et gabarits atelier |
| `TASK-DOC-01b` | `3` | `gravity` | [`2026-11-27-w3-gravity-hexagonal-ddd-docs.md`](../tasks/2026-11-27-w3-gravity-hexagonal-ddd-docs.md) | Guides `docs/architecture.md`, `docs/repo-standard.md`, `docs/README.md` + `CHANGELOG.md` |
| `TASK-DOC-01c` | `3` | `gravity-architect` | [`2026-11-27-w3-architect-hexagonal-ddd-templates.md`](../tasks/2026-11-27-w3-architect-hexagonal-ddd-templates.md) | Gabarits `spec-template.md` & `audit-code-template.md` + `CHANGELOG.md` |
| `TASK-DOC-01d` | `3` | `gravity-workflow` | [`2026-11-27-w3-workflow-hexagonal-ddd-rules.md`](../tasks/2026-11-27-w3-workflow-hexagonal-ddd-rules.md) | Règle `06-engineering-principles.md` (templates/workspace), `AGENTS.md`, `planner.md`, docs + `CHANGELOG.md` |
