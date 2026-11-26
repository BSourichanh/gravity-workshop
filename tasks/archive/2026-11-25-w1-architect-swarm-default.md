# Task — `gravity-architect` : Bascule Swarm optimisé par défaut

- **Vague :** `3`
- **Dépôt cible :** `gravity-architect` (`../gravity-architect`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `quick`
- **Spec source :** `specs/2026-11-25-swarm-default-orchestration-v1.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Faire de l'exécution `swarm` optimisée le mode par défaut de Phase 3 Production dans `gravity-architect` (skills, template `AGENTS.md`, READMEs et tests), tout en conservant le contrat neutre `wave_plan_v1` (`core/waves.py --export-wave`) et en reléguant `run_workflow` au statut d'opt-in explicite.

## Décisions figées
- Décision 1 : `SKILL.md` et `workflows-and-hygiene.md` instruisent explicitement l'appel de l'outil natif `swarm` par défaut en Phase 3 Production depuis `wave_plan_v1` ; `run_workflow` reste en opt-in explicite.
- Décision 3 : documenter dans `workflows-and-hygiene.md` la topologie optimisée (builders modèle rapide `Hydrogen`/`3.8 Flash` en worktree détaché, cache chaud `waiting` pour remédiation + `kill` post-apply, reviewer à froid sans `fork` adaptatif `quick` mutualisé vs `standard`/`deep` critique cross-model, zéro `@monitor` par défaut).
- Découplage strict : ne jamais citer de noms de scripts internes d'un plugin compagnon (`wave_runner.py`, `last_verified.patch`, `skip_separate_planner`, `apply_on_pass`, `caveman ultra` interdits par `tests/test_init_and_install.py`).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :** `plugin/skills/gravity-architect/SKILL.md`, `plugin/skills/gravity-architect/references/workflows-and-hygiene.md`, `plugin/templates/AGENTS.md`, `README.md`, `plugin/README.md`, `tests/test_init_and_install.py`, `CHANGELOG.md`.
- **Exclu :** modification de `plugin/core/waves.py`, `plugin/rules/AGENTS.md` (`<= 513 o`), aucun `git commit`/`push`/`tag`.

## Ancres exactes
- `plugin/skills/gravity-architect/SKILL.md (~L15, ~L27, ~L46)` — basculer Règle 2, Routage §0 Phase 3 et §4 `task` sur appel par défaut de `swarm` depuis `wave_plan_v1` (worktree isolé), `run_workflow` en opt-in explicite ; conserver tous les tokens requis (`wave_plan_v1`, `--export-wave`, `/swarm`, `quick`, `standard`) et **rester strictement `<= 6 000` octets UTF-8** (actuel `5 922` o, marge `78` o).
- `plugin/skills/gravity-architect/references/workflows-and-hygiene.md (~L5-L15, ~L73)` — détailler le flux Swarm optimisé par défaut (worktrees isolés / helper CLI `gravity-workflow` si installé, briefs publics compacts + Caveman 1 ligne, remédiation cache chaud, reviewer à froid adaptatif, `kill` post-apply) et reléguer `run_workflow` en opt-in explicite (sans citer de scripts internes de `gravity-workflow`).
- `plugin/templates/AGENTS.md (~L4, ~L6, ~L13)` — basculer sur `/swarm` par défaut (`wave_plan_v1`), `run_workflow` opt-in ; **rester strictement `<= 2 500` octets UTF-8** (actuel `2 481` o, marge `19` o).
- `README.md (~L90, ~L96, ~L99)` — remplacer mentions `run_workflow` par défaut / `wave_runner.py` par Swarm optimisé par défaut (`wave_plan_v1`, worktrees, `run_workflow` opt-in).
- `plugin/README.md (~L14, ~L19, ~L36-L38)` — aligner les descriptions de la Phase 3 et du flux `task` sur Swarm optimisé par défaut.
- `tests/test_init_and_install.py::TestInitAndInstall (~L792-L950)` — conserver les vérifications de budgets/tokens existantes et ajouter une assertion vérifiant la posture Swarm par défaut (et absence de régression `wave_runner.py`).
- `CHANGELOG.md (~L8-L40)` — ajouter une entrée sous `## [Unreleased]` (`### Changed`).

## Invariants à respecter
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF `\n`, zéro fuite privée.
- `plugin/skills/gravity-architect/SKILL.md <= 6 000` octets UTF-8 ; `plugin/templates/AGENTS.md <= 2 500` octets UTF-8 ; `plugin/rules/AGENTS.md <= 513` octets UTF-8.
- Zéro occurrence des chaînes interdites (`wave_runner.py`, `caveman ultra`, `last_verified.patch`, `skip_separate_planner`, `apply_on_pass`) dans les fichiers scannés par `tests/test_init_and_install.py` ni dans `README.md`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `SKILL.md` (`<= 6 000` o) et `templates/AGENTS.md` (`<= 2 500` o) instruisent `swarm` par défaut et `run_workflow` en opt-in.
- [ ] `workflows-and-hygiene.md`, `README.md` et `plugin/README.md` documentent la topologie Swarm optimisée sans mention `wave_runner.py`.
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Mode `caveman ultra` : fournir `changed_files` (`1..20`), tailles exactes en octets UTF-8 de `SKILL.md` et `plugin/templates/AGENTS.md`, sortie des 3 commandes et entrée `CHANGELOG.md` proposée.
