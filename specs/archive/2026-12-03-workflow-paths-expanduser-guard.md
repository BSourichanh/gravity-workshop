# Correction `RuntimeError` sur `Path.expanduser()` dans `policy/paths.py`

- **Spec ID :** `SPEC-WF-03`
- **Date :** 2026-12-03
- **Statut :** `validated`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`
- **Projets impactés :** `gravity-workflow`
- **Tasks :**
  - [`2026-12-03-w1-workflow-paths-expanduser-guard.md`](../../tasks/archive/2026-12-03-w1-workflow-paths-expanduser-guard.md)

---

## 1. Problème & Critères de succès
Lors de l'évaluation `PreToolUse` d'un appel `run_command` exécutant `python`/`python3` (ex. envoi Diaulos via `bridge.py send` ou script inline/heredoc) ou de l'analyse AST (`_inspect_pass2_ast_nodes`), `_segment_targets_harness()` et l'AST appellent `is_harness_protected()`, qui délègue à `_is_active_plugin_protected_path()` et `_is_active_plugin_root_path()` dans `plugin/hooks/policy/paths.py`.

Actuellement, ces deux fonctions appellent `Path(cleaned).expanduser()` en ne capturant que `(OSError, ValueError)`. Or, en Python 3, `Path("~10.1").expanduser()` (ou tout jeton débutant par `~` suivi d'un nom non résolvable en utilisateur système, comme `~80-250` ou `~1/15`) lève `RuntimeError: Could not determine home directory.`. Cette exception non capturée remonte jusqu'au garde-fou global de `plugin/hooks/pre_tool_guard.py`, qui bascule en mode *fail-closed* `force_ask` (*« Erreur interne hook (RuntimeError) : validation humaine requise. »*), provoquant des demandes d'approbation manuelle intempestives (12 occurrences observées dans une même session Diaulos).

- **`AC-1` :** Aucun `RuntimeError` ni `force_ask` parasite sur les appels `run_command` (`python`/`python3`) ou littéraux Python AST contenant des jetons tilde non résolvables (`~10.1`, `~80-250`, `~1/15`, `~unknownuser/foo`).
- **`AC-2` :** La protection du plugin actif reste 100 % active (`deny`) pour les chemins avec `~/` (et `~<user_existant>/`), les chemins absolus/relatifs et les tentatives de traversal passant par un segment tilde non résolvable (ex. `~10.1/../../.../<plugin_actif>/hooks/pre_tool_guard.py`), tant dans `_is_active_plugin_protected_path` que dans `_is_active_plugin_root_path`.
- **`AC-3` :** Suite de validation complète `gravity-workflow` (`validate.py --strict`, `validate.py --workspace workspace-template --strict`, `agy plugin validate ./plugin --strict`, `test_unit.py`, `unittest discover -s tests`) verte à 100 % avec couverture unitaire et sous-processus (`pre_tool_guard.py`), ainsi que mise à jour de `docs/safety-and-hooks.md` et `CHANGELOG.md` (`[Unreleased]`).

---

## 2. Capacités existantes vérifiées
- `os.path.expanduser()` (stdlib Python) laisse intacts les préfixes `~<inconnu>` sans lever `RuntimeError`, tout en étendant correctement `~`, `~/` et `~<user_valide>/`.
- `plugin/hooks/pre_tool_guard.py` assure déjà le filet *fail-closed* global (`force_ask` sur exception interne) et `tests/test_safety_paths.py` couvre déjà `_is_active_plugin_protected_path` et `_is_active_plugin_root_path` via monkeypatch de `safety_policy.HOOKS_DIR`.

---

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A.** Extraire `_resolve_candidate_path(cleaned, ws_root, hooks_dir)` dans `plugin/hooks/policy/paths.py` avec `os.path.expanduser(cleaned)` + `Path(expanded)` + `resolve()` et capture `(OSError, ValueError, RuntimeError)` | KISS/DRY (facteur commun aux 2 fonctions), conserve la résolution de traversal `~inconnu/../../<plugin_actif>`, défense en profondeur | Minime (`1` fichier code, zéro impact sur les autres modules) | **Retenue** |
| **B.** Ajouter uniquement `RuntimeError` dans `except (OSError, ValueError, RuntimeError)` et renvoyer `False` | Changement minimal | Duplique la logique dans 2 fonctions et court-circuite la résolution de traversal `~inconnu/../../<plugin_actif>` | Rejetée |
| **C.** Filtrer les jetons `~` uniquement dans `git_and_fs.py` | Aucun changement dans `paths.py` | Laisse non protégés les appels directs depuis `python_ast.py`, `inline_scripts.py` et `evaluate_tool_call` | Rejetée |

---

## 4. Architecture retenue
- **Helper centralisé (`plugin/hooks/policy/paths.py`) :**
  - `_resolve_candidate_path(path: str, ws_root: Optional[Path] = None, hooks_dir: Optional[Path] = None) -> Optional[Path]` :
    1. Nettoie `cleaned = str(path or "").strip().strip("\"'")`. Rejette les chaînes vides ou contenant `*?<>|\r\n\x00` -> `None`.
    2. Étend prudemment via `os.path.expanduser(cleaned)` : si un utilisateur n'existe pas, `os.path.expanduser` retourne `cleaned` inchangé sans exception.
    3. Construit `candidate = Path(expanded)` ; si non absolu, le résout par rapport à `ws_root if ws_root is not None else active_hooks_dir.parent`.
    4. Retourne `Path(os.path.normcase(str(candidate.resolve())))` sous `try ... except (OSError, ValueError, RuntimeError): return None`.
- **Fonctions consommatrices :**
  - `_is_active_plugin_protected_path(path, ws_root)` appelle `_resolve_candidate_path(path, ws_root, hooks_dir)` et vérifie l'appartenance à `hooks.json` ou `hooks/`.
  - `_is_active_plugin_root_path(path, ws_root)` appelle `_resolve_candidate_path(path, ws_root, hooks_dir)` et vérifie l'égalité avec la racine du plugin actif.
- **Façade & exports :** `safety_policy.py` reste strictement inchangé ; tous les symboles exportés depuis `policy.paths` restent identiques.
- **Plan de tests (`tests/test_safety_paths.py`) :**
  1. Jetons tilde non résolvables (`~10.1`, `~80-250`, `~1/15`, `~unknownuser/foo`) dans `run_command` (`python3 ...`) et dans un littéral AST `python -c` -> `allow`.
  2. Protection active préservée (`deny`) sur `~/...` (avec `HOME` simulé si besoin), chemins relatifs/absolus et traversal `~10.1/../../...` pointant vers `hooks/pre_tool_guard.py` ou la racine du plugin actif.
  3. Exécution en sous-processus de `plugin/hooks/pre_tool_guard.py` avec un `run_command` contenant `~80-250` -> `returncode == 0` et `decision == "allow"` (zéro `force_ask` / `RuntimeError`).

---

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`gravity-workflow.md`](../../tracking/projects/gravity-workflow.md), [`IMPACT.md`](../../tracking/antigravity/IMPACT.md) et [`repo-standard.md`](../../templates/repo-standard.md) :
  - **100 % stdlib Python 3.10+**, UTF-8 sans BOM, LF, `<= 5` fichiers code (`1` seul : `plugin/hooks/policy/paths.py`).
  - Aucune modification de `_shared/` ni de `hooks.json` ni des garde-fous de blocage existants.
  - Mise à jour de `docs/safety-and-hooks.md` et `CHANGELOG.md` (`[Unreleased]`) prévue dans le même lot en worktree.

---

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-WF-07` | `1` | `gravity-workflow` | [`2026-12-03-w1-workflow-paths-expanduser-guard.md`](../../tasks/archive/2026-12-03-w1-workflow-paths-expanduser-guard.md) | Tolérance tilde non résolvable (`os.path.expanduser` + `RuntimeError`) dans `policy/paths.py` et tests |
