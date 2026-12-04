# Graphe AST Python, Audit God Nodes, Blast Radius & Typage Context Pack

- **Spec ID :** `SPEC-AST-01`
- **Date :** 2026-12-01
- **Statut :** `done`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`, `AC-4`, `AC-5`
- **Projets impactés :** `gravity-architect` | `gravity-workflow`
- **Tasks :**
  - [`2026-12-01-w1-architect-code-graph-and-blast-radius.md`](../tasks/2026-12-01-w1-architect-code-graph-and-blast-radius.md)
  - [`2026-12-01-w1-workflow-context-pack-confidence.md`](../tasks/2026-12-01-w1-workflow-context-pack-confidence.md)

---

## 1. Problème & Critères de succès

Lors de l'audit de dépôts et de la planification/exécution par vagues (`waves.py` → `context_pack.py`), les agents manquent aujourd'hui de visibilité structurelle sur les dépendances inter-modules (couplages forts, cycles, appelants hors périmètre) et sur le degré de certitude des extraits de code fournis en contexte.

- **`AC-1` (Moteur AST stdlib) :** `gravity-architect/plugin/core/code_graph.py` (100 % stdlib Python 3.10+, `<= 450` lignes, anti-symlink via `_shared.path_safety.is_symlink_or_junction`, tolérant `SyntaxError`) construit le graphe d'imports et d'appelants Python d'un dépôt sans dépendance externe ni écriture disque dans le dépôt cible.
- **`AC-2` (Audit God Nodes & couplages) :** `gravity-architect/plugin/scripts/code_graph_audit.py` (`--repo <path> [--json|--md] [--top N] [--fan-in-warn K] [--fan-out-warn K]`, RO strict) identifie les *God Nodes* (fan-in / fan-out), les cycles d'imports (DFS) et les modules isolés, et est référencé par `/gravity-architect audit` (`SKILL.md <= 160` lignes) et `install.py::EXEC_SCRIPTS`.
- **`AC-3` (Blast radius pré-vague) :** `waves.py::validate_waves` remonte dans `warnings[]` (non bloquant par défaut) les fichiers Python du dépôt cible hors `target_files` qui importent un module modifié ou appellent un symbole ancré `::symbole` ; le flag CLI `--strict-blast-radius` convertit ces alertes en `errors[]` fail-closed. `waves.py` reste strictement `<= 650` lignes (budget `test_core_structure.py`).
- **`AC-4` (Typage `EXTRACTED` / `INFERRED`) :** `gravity-workflow/plugin/workflows/context_pack.py` annote chaque tranche/section générée avec son niveau de certitude (`[EXTRACTED]` pour imports et définitions/symboles AST résolus, `[INFERRED]` pour plages `~L` brutes, repli `SyntaxError`, texte non-Python ou appels dynamiques `getattr`/`importlib`/`subprocess` détectés dans la tranche) tout en préservant le plafond `<= 24 000` octets UTF-8 et les garanties anti-traversal/anti-symlink.
- **`AC-5` (Qualité & non-régression) :** suites `unittest` dédiées et validations strictes (`validate.py --strict`, `agy plugin validate`, `test_core_structure.py`) 100 % vertes, zéro fichier généré en workspace cible, entrées `CHANGELOG.md` `[Unreleased]` rédigées en worktree.

---

## 2. Capacités existantes vérifiées

- `../gravity-architect/plugin/core/waves.py` (`635` lignes) vérifie déjà le DAG, l'unicité dépôt/vague, le plafond `<= 5` fichiers code et le format syntaxique des ancres (`::` / `~L`), mais n'inspecte aucun AST du dépôt cible et retourne toujours `warnings: []`.
- `../gravity-workflow/plugin/workflows/context_pack.py` (`288` lignes) extrait déjà les imports top-level et symboles AST (`<= 24 000` octets) sans annotation de provenance ni détection de dynamisme.
- Aucun audit de couplage inter-modules, *God Nodes* ou cycles d'imports n'existe dans `gravity-architect/plugin/scripts/` ni dans `../gravity/scripts/audit_ecosystem.py`.

---

## 3. Options & Arbitrage

| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A.** `code_graph.py` local dans `gravity-architect/plugin/core/` + CLI `code_graph_audit.py` + warning `waves.py` (`--strict-blast-radius`) + typage mono-fichier dans `context_pack.py` | Zéro dépendance externe, respect strict `stdlib` 3.10+, n'alourdit pas `gravity_shared/` ni `gravity-metrics`, préserve `waves.py <= 650 L` | Le blast radius n'est pas projeté automatiquement dans `context_pack.py` (reste ciblé sur ancres) | **Retenue** |
| **B.** Placer `code_graph.py` dans `gravity/shared/gravity_shared/` | Réutilisable par `context_pack.py` et `audit_ecosystem.py` | Propage du code d'analyse AST dans `gravity-metrics` et les 4 dépôts via `sync_shared.py` | Rejetée |
| **C.** Intégrer `Graphify` (`tree-sitter` / `networkx`) | Couverture multi-langages et clustering Leiden | Casse l'invariant 100 % stdlib et l'invariant zéro artefact/dépendance en workspace cible | Rejetée |

---

## 4. Architecture retenue

### 4.1 Moteur AST `gravity-architect/plugin/core/code_graph.py`
- **`build_python_graph(repo_root: Path, *, exclude_dirs=...) -> dict`** : parcourt les `.py` du dépôt en ignorant `.git`, `__pycache__`, `node_modules`, `.venv`, `build`, `dist` et en rejetant tout symlink/junction (`is_symlink_or_junction`). Parse chaque fichier via `ast.parse` (tolère `SyntaxError` en enregistrant le fichier dans `parse_errors` sans planter). Résout les imports relatifs (`level > 0`) et absolus vers les modules internes du dépôt, et collecte les symboles définis/appelés (`ast.Call`, `ast.Attribute`, `ast.Name`).
- **`detect_god_nodes_and_cycles(graph, *, top=10, fan_in_warn=5, fan_out_warn=8) -> dict`** : calcule `fan_in` (modules dépendants) et `fan_out` (modules importés), classe les *God Nodes* dépassant les seuils ou dans le top `N`, et détecte les cycles d'imports par DFS 3 couleurs.
- **`compute_blast_radius(graph, target_files: list[str], anchors: dict[str, list[str]]) -> dict`** : identifie les fichiers Python internes hors `target_files` qui importent un des `target_files` ou référencent/appellent un symbole ciblé par une ancre `::symbole`.
- **`evaluate_waves_blast_radius(tasks, project_specs, *, strict=False) -> tuple[list[str], list[str]]`** : appelé en fin de `waves.py::validate_waves` pour chaque task dont `repo_root` existe localement. Retourne `(warnings, errors)` ; en mode défaut, remonte uniquement des `warnings`, et sous `--strict-blast-radius` (`strict=True`), bascule ces alertes en `errors` fail-closed.

### 4.2 CLI d'audit `gravity-architect/plugin/scripts/code_graph_audit.py`
- CLI 100 % lecture seule (`--repo`, `--json`, `--md`, `--top`, `--fan-in-warn`, `--fan-out-warn`).
- Enregistré dans `install.py::EXEC_SCRIPTS` et documenté dans `plugin/skills/gravity-architect/SKILL.md` sous `audit [repo|all]` (en restant `<= 160` lignes).

### 4.3 Typage `EXTRACTED` / `INFERRED` dans `gravity-workflow/plugin/workflows/context_pack.py`
- **`extract_python_slices(...)` / helper dédié** : conserve sa compatibilité d'appel et identifie le statut de certitude de chaque tranche :
  - `[EXTRACTED]` : imports top-level et symboles (`def`/`async def`/`class`/`Assign`/`AnnAssign`) résolus par `ast.parse` sans appel dynamique suspect dans les nœuds extraits.
  - `[INFERRED]` : plages `~L` brutes sans ancre symbole, repli `SyntaxError`, fichier non-Python (Markdown/texte/CHANGELOG), ou présence d'appels dynamiques (`getattr`, `setattr`, `importlib.import_module`, `__import__`, `subprocess.*`, `eval`, `exec`) dans l'AST extrait.
- **`build_context_pack(...)`** : ajoute une légende concise de 1 ligne en en-tête et annote chaque section `## \`rel_str\` [EXTRACTED]` ou `[INFERRED]` (ou par bloc si mixte), tout en garantissant `_truncate_markdown_bytes(..., max_bytes)` (`<= 24 000` octets).

---

## 5. Impacts & Invariants vérifiés

- **Veille & compatibilité (`tracking/antigravity/IMPACT.md`) :** 100 % Python 3.10+ stdlib, `"python3"` conservé, aucun impact négatif sur `agy` `1.5.17` ni les MCP Apps.
- **Standard dépôts (`templates/repo-standard.md`, `tracking/projects/gravity-architect.md`, `tracking/projects/gravity-workflow.md`) :**
  - `test_core_structure.py` : tous les modules `plugin/core/*.py` strictement `<= 650` lignes, UTF-8 sans BOM, LF. `waves.py` (`635` lignes) ne reçoit qu'un câblage minimal (`<= 15` lignes nettes ou compaction) pour rester `<= 650` lignes.
  - `audit_ecosystem.py` : tous les fichiers `plugin/**/*.py` strictement `<= 800` lignes.
  - Zéro fichier généré dans les dépôts cibles ou le workspace utilisateur lors de l'audit ou de `--check-waves`.

---

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-AST-01` | `1` | `gravity-architect` | [`2026-12-01-w1-architect-code-graph-and-blast-radius.md`](../tasks/2026-12-01-w1-architect-code-graph-and-blast-radius.md) | Moteur `code_graph.py`, CLI `code_graph_audit.py` et blast radius dans `waves.py` |
| `TASK-AST-02` | `1` | `gravity-workflow` | [`2026-12-01-w1-workflow-context-pack-confidence.md`](../tasks/2026-12-01-w1-workflow-context-pack-confidence.md) | Typage `[EXTRACTED]` / `[INFERRED]` dans `context_pack.py` et tests |
