# Refonte responsabilités modules Gravity — Contrat DIP & Autonomie

- **Date :** 2026-11-25
- **Statut :** `done`
- **Projets impactés :** `gravity-architect` | `gravity-workflow` | `gravity`
- **Tasks :**
  - [`2026-11-25-w1-gravity-architect-dip-wave-plan.md`](../../tasks/archive/2026-11-25-w1-gravity-architect-dip-wave-plan.md)
  - [`2026-11-25-w1-gravity-workflow-generic-wave-runner.md`](../../tasks/archive/2026-11-25-w1-gravity-workflow-generic-wave-runner.md)
  - [`2026-11-25-w1-gravity-dashboard-tasks-alignment.md`](../../tasks/archive/2026-11-25-w1-gravity-dashboard-tasks-alignment.md)

---

## 1. Problème & Critères de succès
L'audit de frontière entre `gravity-architect` (Palier 3) et `gravity-workflow` (Palier 1) révèle 4 frictions :
1. **Couplage Markdown FR implicite :** `gravity-workflow/plugin/workflows/wave_runner.py` parse en dur les libellés FR d'Architect (`Dépôt cible`, `Branche attendue`, `Profil workflow`) et présume `../<repo>` (atelier `gravity-studio`), tout en ignorant `Vague`, `Dépendances`, `Statut` et `projects.json`. Symétriquement, `gravity-architect` ne parse pas `Branche attendue` et ne valide pas `Profil workflow`.
2. **Contradiction sur le profil `quick` :** `profile_engine.py`, `review_pipeline.py` et `wave_runner.py` exécutent `Builder` + `Reviewer flash` (`0` remédiation, `Planner` sauté), alors que `gravity-workflow/plugin/skills/gravity-workflow/SKILL.md` et `references/05-workflows-and-routing.md` indiquent « reviewer sauté ».
3. **Dépendance documentaire d'Architect sans repli solo :** les templates, `SKILL.md` et `references/workflows-and-hygiene.md` d'Architect prescrivent `wave_runner.py` et embarquent des détails internes de `gravity-workflow` (`caveman ultra`, `last_verified.patch`, watchdogs `15m`/`6m`, `skip_separate_planner=True`, `apply_on_pass=True`, `$GRAVITY_HOME/workflow/worktrees/`) sans documenter de repli autonome natif.
4. **Dérive du dashboard Core `gravity` :** `architect_provider.py`, `api.py`, `server.py` et `views_js.py` lisent et exposent encore `handoffs/` alors que `gravity-architect` et `gravity/docs/architecture.md` utilisent `tasks/`.

**Critères de succès mesurables :**
- `gravity-architect` compile une vague validée en manifeste JSON neutre `wave_plan_v1` (`core/waves.py --export-wave <N>`), sans dépendre de l'implémentation interne de `gravity-workflow`.
- `gravity-workflow` (`wave_runner.py`) consomme `wave_plan_v1` (ou `args["tasks"]` structurés avec `repo_root`) sans regex FR ni supposition `WS_ROOT.parent / ...`.
- Profil `quick` aligné partout : `Builder` + `Reviewer flash` (`0` remédiation) ; `--no-verify`/`unsafe` seul saute `Reviewer`.
- `gravity-architect` documente un mode dégradé autonome en Phase 3 (worktrees + sous-agents natifs / `/swarm`) si `gravity-workflow` est absent.
- Le dashboard `gravity` Core lit `tasks/` (`tasks` + `archived_tasks_count`) avec fallback lecture seule sur `handoffs/` uniquement si `tasks/` est absent.
- 100 % des validations (`validate.py --strict`, `agy plugin validate --strict`, `unittest`) passent sur les 3 dépôts.

## 2. Capacités existantes vérifiées
- `gravity-architect/plugin/core/waves.py` valide déjà le DAG, l'unicité par dépôt/vague, le plafond `<= 5` fichiers code et les ancres hybrides.
- `gravity-workflow/plugin/workflows/wave_runner.py::parse_task_spec()` accepte déjà un `dict` structuré (`repo_root`, `expected_branch`, `level`, `plan_file`/`plan`), ce qui permet une migration directe vers le contrat `wave_plan_v1`.
- Compatibilité conservée : zéro changement des commandes slash (`/gravity`, `/gravity-architect`, `/gravity-workflow`, `/caveman`, `/gravity-metrics`), des identifiants `module.json`, du stockage `$GRAVITY_HOME` ni des outils MCP `EXPECTED_MCP_TOOLS`.

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A. Contrat d'interface neutre `wave_plan_v1` (DIP)** | Découplage strict producteur/consommateur, 0 duplication worktree, compatibilité commandes/`$GRAVITY_HOME` | Adaptation des tests `wave_runner.py` et `test_init_and_install.py` | **Retenue** |
| B. Migrer `wave_runner.py` dans `gravity-architect` | `gravity-workflow` strictement mono-dépôt | Duplication mécanique worktree/`patch_apply.py` et coupure observabilité `workflow` | Rejetée |
| C. Conserver parsing Markdown FR dans `wave_runner.py` | Moins de changements immédiats | Maintient le couplage implicite de schéma et deux parseurs divergents | Rejetée |

## 4. Architecture retenue
### 4.1 Contrat JSON `wave_plan_v1` (DIP)
Produit par `gravity-architect` (`core/waves.py::export_wave()` / `--export-wave <N> [--out <PATH>]`) :
```json
{
  "schema_version": "wave_plan_v1",
  "workspace": "/abs/path/atelier",
  "wave": 1,
  "tasks": [
    {
      "id": "2026-11-25-w1-exemple",
      "title": "Titre concis",
      "repo_id": "gravity-architect",
      "repo_root": "/abs/path/repo",
      "expected_branch": "dev",
      "profile": "standard",
      "plan_file": "/abs/path/tasks/2026-11-25-w1-exemple.md",
      "target_files": ["plugin/core/waves.py"],
      "status": "ready"
    }
  ]
}
```
- **Garde-fous producteur (`gravity-architect`) :** `validate_waves()` vérifie optionnellement `workflow_profile` (`quick|standard|deep` si renseigné) et résout `id -> (repo_root, expected_branch)` depuis `projects.json` (défaut branche `default_dev_branch` ou `"dev"`). `export_wave()` est *fail-closed* : échoue si `validate_waves()` échoue, si la vague `<N>` est vide, si un `repo_root` est introuvable, ou si une task ciblée a un statut bloqué (`draft`, `done`, `archived`, `cancelled`).
- **Garde-fous consommateur (`gravity-workflow`) :** `wave_runner.py` accepte `args["wave_plan"]` (dict `wave_plan_v1` ou chemin fichier JSON) ou `args["tasks"]` (liste de dicts structurés avec `repo_root` explicite). Il rejette tout `schema_version != "wave_plan_v1"`, toute chaîne brute sans `repo_root`, tout `repo_root` absent/invalide, et tout `status` dans `{"draft", "done", "archived", "cancelled"}`. Les regex FR (`_TARGET_REPO_RE`, `_BRANCH_RE`, `_PROFILE_RE`) et le repli `WS_ROOT.parent / ...` sont supprimés.

### 4.2 Unification profil `quick` & autonomie solo Architect
- **Source unique profils :** `gravity-workflow` documente `quick` = `Builder` + `Reviewer flash` (`0` remédiation, `Planner` sauté) ; `--no-verify`/`unsafe` seul saute `Reviewer`.
- **Autonomie `gravity-architect` :** retrait des références internes (`caveman ultra`, `last_verified.patch`, watchdogs `15m`/`6m`, `skip_separate_planner=True`, `apply_on_pass=True`, `$GRAVITY_HOME/workflow/worktrees/`) des templates/skills/README d'Architect. Phase 3 documente l'exécution via contrat neutre `wave_plan_v1` (moteur optionnel recommandé `gravity-workflow`) avec repli autonome natif (worktrees isolés + sous-agents natifs ou `/swarm`) si absent. Budget strict `plugin/rules/AGENTS.md <= 513 o` inchangé.

### 4.3 Alignement dashboard `gravity` Core (`handoffs/` → `tasks/`)
- `architect_provider.py::get_architect_state()` lit `tasks/` et `tasks/archive/` en priorité ; si et seulement si `tasks/` est absent (`not tasks_dir.exists()`), repli lecture seule sur `handoffs/` et `handoffs/archive/`.
- Clés JSON exposées : `"tasks"` et `"archived_tasks_count"` ; alignement de `api.py`, `mcp/server.py` et `mcp/ui/views_js.py` sans modifier `EXPECTED_MCP_TOOLS`.

### 4.4 Hors périmètre
- `gravity-metrics` (`collector.py` / `pre_invocation_metrics.py`), `gravity-workflow/plugin/evals/cases.json` (`CASE-13..17`), règles cross-repo `audit_ecosystem.py`, et découpage des monolithes `> 1 500 L`.

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/gravity.md`](../../tracking/projects/gravity.md), [`tracking/projects/gravity-architect.md`](../../tracking/projects/gravity-architect.md) et [`tracking/projects/gravity-workflow.md`](../../tracking/projects/gravity-workflow.md) :
  - 100 % stdlib Python 3.10+, UTF-8 sans BOM + LF, branche `dev`, `<= 5` fichiers code par task, `gravity-architect/plugin/rules/AGENTS.md <= 513 o`, `SKILL.md <= 6 000 o`, `templates/AGENTS.md <= 2 500 o`.

## 6. Découpage en tasks (vagues)
1. [`2026-11-25-w1-gravity-architect-dip-wave-plan.md`](../../tasks/archive/2026-11-25-w1-gravity-architect-dip-wave-plan.md) — *Vague 1 — Export `wave_plan_v1`, parsing branche/profil, autonomie Phase 3 et templates.*
2. [`2026-11-25-w1-gravity-workflow-generic-wave-runner.md`](../../tasks/archive/2026-11-25-w1-gravity-workflow-generic-wave-runner.md) — *Vague 1 — `wave_runner.py` générique sur `wave_plan_v1` et unification doc profil `quick`.*
3. [`2026-11-25-w1-gravity-dashboard-tasks-alignment.md`](../../tasks/archive/2026-11-25-w1-gravity-dashboard-tasks-alignment.md) — *Vague 1 — Bascule dashboard Core `handoffs/` → `tasks/` avec fallback RO legacy.*
