# Task — `gravity-metrics` : `reopen`, `session_mode` & `--json` global CLI

- **Task ID :** `TASK-UX-26`
- **Spec ID :** `SPEC-UX-10`
- **Spec source :** `specs/2026-12-02-gravity-field-reliability.md`
- **Acceptance Criteria Covered :** `AC-2`, `AC-3`
- **Date / Statut :** `2026-12-02` — `done`
- **Vague :** `1`
- **Nom de vague :** `Socle Diaulos, Metrics, CLI & Reviewer`
- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Résoudre les blocages vécus sur le cycle de vie des sessions `gravity-metrics` : permettre de rouvrir une session archivée prématurément (`cli.py reopen <target>` + SPI `reopen`), persister le mode dual `session_mode` (`"cycle" | "continuous"`, drapeaux `--continuous` / `--no-phases`), et accepter `--json` aussi bien avant qu'après les sous-commandes dans `cli.py`.

## Décisions figées
- `reopen` reconvertit une entrée `archived` de `history.jsonl` vers `active_captures.json` atomiquement (`_shared/atomic_io.py` + `file_lock.py`) en préservant `from_step`, `label`, `project`, `full_conversation`, `session_mode`, sans perte de données ni résurrection non voulue (échec propre si une capture active existe déjà sur le même `conversation_id`).
- `session_mode` vaut `"cycle"` ou `"continuous"` (défaut rétrocompatible `"cycle"` pour les entrées historiques sans ce champ).
- `cli.py` accepte `--json` via un `parent_parser` partagé entre racine et sous-commandes (`cli.py --json list` et `cli.py list --json` fonctionnent tous deux).
- Tous les fichiers modifiés restent strictement `< 800` lignes.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/metrics/lifecycle.py` *(code)*
  - `plugin/metrics/store.py` *(code)*
  - `plugin/scripts/cli.py` *(code)*
  - `plugin/scripts/dashboard_provider.py` *(code)*
  - `tests/test_reopen_and_cli.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/metrics/milestone_analyzer.py`, `plugin/metrics/collector.py` *(couverts par `TASK-UX-30` en Vague 2)*, `../gravity/*`.

## Ancres exactes
- `plugin/metrics/lifecycle.py::load_session_meta (~L89-L120)` & `record_session_meta (~L106-L150)` — *helper de réouverture active et persistance `session_mode` (`"cycle" | "continuous"`)*
- `plugin/metrics/store.py::record_session_metrics (~L196-L282)`, `archive_conversation (~L283-L360)` & `apply_remove (~L505-L550)` — *fonction `reopen_session_metrics()` + préservation `session_mode`*
- `plugin/scripts/cli.py::build_parser (~L557-L735)` — *option globale `--json` avant/après sous-commande, sous-commande `reopen <target>`, drapeaux `--continuous` / `--no-phases`*
- `plugin/scripts/dashboard_provider.py::run_action (~L580-L650)` — *action SPI `reopen` et exposition `session_mode` (maintenir `< 800 L`)*
- `tests/test_reopen_and_cli.py` — *couverture unitaire (`reopen` nominal + conflit actif, `--json` pré/post sous-commande, `session_mode`)*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, `"python3"`, stockage exclusif dans `$GRAVITY_HOME/metrics/`, `0` fichier `<plugin> > 800 L`.
- Ne pas exécuter `git commit`/`git push` depuis le worktree.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `cli.py --json list` et `cli.py list --json` retournent tous deux un JSON valide sans erreur `argparse`.
- [ ] `cli.py reopen <target> [--json]` et `dashboard_provider.run_action("reopen", ...)` remettent une session archivée en capture active en conservant `from_step`, `label`, `project`, `full_conversation`, `session_mode`.
- [ ] `--continuous` / `--no-phases` persistent `session_mode="continuous"` (rétrocompatibilité `"cycle"` sur historique existant).
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, nombre de lignes de `cli.py`/`dashboard_provider.py` (`< 800`), résumé des tests ajoutés/passés, résultat exact des validations et confirmation de l'entrée `CHANGELOG.md`.
