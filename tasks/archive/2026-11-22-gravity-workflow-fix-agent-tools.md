# `gravity-workflow` : fix doublons `tools:` agents (`v0.2.1`)

- **Dépôt cible :** `gravity-workflow` (`../gravity-workflow`)
- **Branche attendue :** `dev` *(préparer `0.2.1` sur `dev` ; aucun merge `main`, tag ni `git push`)*
- **Spec source :** *(correctif ciblé issu d'un crash observé en exécution réelle sur `invoke_subagent(TypeName="planner")`)*
- **Date / Statut :** `2026-11-22` — `done` *(livré sur `dev` commit `66813c0`)*

---

## Contexte & Objectif
Lors de l'invocation de `planner` via `invoke_subagent`, le runtime Antigravity rejette immédiatement l'agent avec l'erreur :
`failed to construct executor: tool name conflict: multiple tools resolved with name "read_file"`.

**Cause exacte :** les 3 définitions d'agents dans `plugin/agents/` listent **simultanément** les anciens alias et les noms natifs canoniques dans `tools:` :
- `plugin/agents/planner.md` et `plugin/agents/reviewer.md` déclarent `view_file` **et** `read_file`.
- `plugin/agents/builder.md` déclare `view_file` **et** `read_file`, `write_to_file` **et** `write_file`, ainsi que `replace_file_content`, `multi_replace_file_content` **et** `edit_file`.

Cet incident bloque l'usage de `planner`, `builder` et `reviewer` (et de `review_pipeline.py`), forçant l'agent appelant à contourner `/gravity-workflow`. L'objectif est de dédupliquer `tools:` sur les noms canoniques uniques, d'ajouter un garde-fou statique dans `validate_agent_file` et de livrer un patch `0.2.1` sur `dev`.

---

## Décisions figées
1. **Nettoyage des 3 fiches agents (`plugin/agents/`) — noms canoniques uniques uniquement :**
   - `plugin/agents/planner.md` : retirer `view_file` → conserver `read_file`, `grep_search`, `find_by_name`, `list_dir`, `send_message`.
   - `plugin/agents/reviewer.md` : retirer `view_file` → conserver `read_file`, `grep_search`, `find_by_name`, `list_dir`, `send_message`.
   - `plugin/agents/builder.md` : retirer `view_file`, `write_to_file`, `replace_file_content`, `multi_replace_file_content` → conserver `read_file`, `grep_search`, `find_by_name`, `list_dir`, `write_file`, `edit_file`, `run_command`, `send_message`.
2. **Ne pas modifier les matchers de hooks :**
   - Conserver intacts `REQUIRED_PRETOOL_MATCHERS` dans `plugin/scripts/validators/base.py` et `plugin/hooks/hooks.json` : les matchers `PreToolUse`/`PostToolUse` couvrent intentionnellement les alias historiques et ne provoquent aucun conflit d'outils d'agent.
3. **Garde-fou anti-collision dans `plugin/scripts/validators/base.py` (`validate_agent_file`) :**
   - Définir un mapping `CANONICAL_TOOL_ALIASES` :
     - `"view_file": "read_file"`
     - `"write_to_file": "write_file"`
     - `"replace_file_content": "edit_file"`
     - `"multi_replace_file_content": "edit_file"`
   - Dans `validate_agent_file()`, vérifier que `tools:` d'un agent ne contient :
     - ni doublon exact (`read_file` deux fois),
     - ni collision d'alias canonique (`view_file` + `read_file`, `write_to_file` + `write_file`, `replace_file_content`/`multi_replace_file_content` + `edit_file`, etc.).
   - Émettre `report.error(...)` explicite dès qu'un doublon ou une collision est détecté.
4. **Documentation vivante, version et tests :**
   - Mettre à jour `docs/agents-and-workflows.md` (lignes 9–11 du tableau des 3 agents) pour refléter les noms d'outils canoniques exacts.
   - Mettre à jour `plugin/plugin.json` (`"version": "0.2.1"`, strictement 9 champs officiels, UTF-8 sans BOM) et ajouter l'entrée `## [0.2.1] - 2026-11-22` (`### Fixed` / `### Added`) dans `CHANGELOG.md`.
   - Ajouter des tests unitaires de non-régression (dans `plugin/scripts/test_unit.py` ou `tests/`) vérifiant que `validate_agent_file` rejette les doublons exacts et les collisions d'alias (`view_file` + `read_file`, `write_to_file` + `write_file`, `replace_file_content` + `edit_file`) et valide sans erreur/avertissement les 3 fiches du plugin.

---

## Périmètre
- **Inclus :** `plugin/agents/{planner,builder,reviewer}.md`, `plugin/scripts/validators/base.py`, `docs/agents-and-workflows.md`, `plugin/plugin.json`, `CHANGELOG.md`, `plugin/scripts/test_unit.py` (ou `tests/`).
- **Exclu :** modification des hooks `PreToolUse` / `REQUIRED_PRETOOL_MATCHERS`, modification des modèles (`pro`/`flash`) ou des workflows `review_pipeline.py`, merge `main`, tag Git ou `git push`.

## Fichiers probables
- `plugin/agents/planner.md` — suppression de `view_file` dans `tools:`.
- `plugin/agents/reviewer.md` — suppression de `view_file` dans `tools:`.
- `plugin/agents/builder.md` — suppression de `view_file`, `write_to_file`, `replace_file_content`, `multi_replace_file_content` dans `tools:`.
- `plugin/scripts/validators/base.py` — ajout de `CANONICAL_TOOL_ALIASES` et contrôle de collision/doublon dans `validate_agent_file`.
- `docs/agents-and-workflows.md` — mise à jour du tableau des outils des 3 sous-agents.
- `plugin/plugin.json` & `CHANGELOG.md` — bump `0.2.1` + note de correction.
- `plugin/scripts/test_unit.py` (ou `tests/`) — tests unitaires sur `validate_agent_file`.

---

## Invariants à respecter
- Branche **`dev`** obligatoire ; *Conventional Commits* ; Git & versioning gérés par le chef d'orchestre uniquement (jamais par sous-agents/`swarm`).
- **100 % bibliothèque standard Python 3** dans `plugin/`, `workspace-template/`, `install.py`, `uninstall.py`, `tests/`.
- Encodage **UTF-8 sans BOM** et fins de ligne **LF** ; principes **KISS, YAGNI, DRY, SOLID, CUPID**.
- Zéro `Module XX` dans `plugin/skills/` et `docs/` ; préserver `"python3"` dans `hooks.json` et `sidecar.json` ; garder `docs/` synchronisé.

## Critères d'acceptation & Vérifications obligatoires
- [ ] Aucun des 3 agents (`planner.md`, `builder.md`, `reviewer.md`) ne contient de doublon ni de collision d'alias canonique dans `tools:`.
- [ ] `validate_agent_file` échoue (`report.error`) sur tout doublon exact ou collision d'alias (`view_file`+`read_file`, etc.), prouvé par tests unitaires isolés.
- [ ] Toutes les commandes ci-dessous passent avec `0` erreur après la dernière édition :
  ```powershell
  python plugin/scripts/validate.py --strict
  python plugin/scripts/validate.py --workspace workspace-template --strict
  agy plugin validate ./plugin --strict
  python plugin/scripts/test_unit.py
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

---

## Transmission & Retour attendu (`gravity` + `gravity-architect`)
- **Transmission possible via `/gravity-bridge` :** après **feu vert humain unique** avant tout `dispatch=true`.
- **Retour attendu pour l'atelier `gravity-studio` :** fournir via `reply_thread` (ou directement à l'utilisateur) la liste des fichiers modifiés, le hash commit sur `dev`, la sortie exacte des 5 vérifications obligatoires et l'entrée `CHANGELOG.md` (`0.2.1`).
