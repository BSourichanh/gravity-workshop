# Task — `gravity` : Alignement documentaire Swarm optimisé par défaut

- **Vague :** `4`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `quick`
- **Spec source :** `specs/archive/2026-11-25-swarm-default-orchestration-v1.md`
- **Date / Statut :** `2026-11-26` — `superseded` *(absorbé dans `TASK-CORE-04`, M4, `SPEC-CORE-02`)*

---

## Contexte & Objectif
Aligner la documentation utilisateur, l'architecture, le guide de parcours et le `SKILL.md` de `gravity` Core pour refléter la bascule de la Phase 3 Production vers Swarm optimisé par défaut, tout en conservant `run_workflow` (`wave_runner.py`) documenté comme moteur opt-in explicite et moteur d'évaluations.

## Décisions figées
- Décision 4 : mise à jour documentaire uniquement dans `gravity` (`0` modification de code Python dans `scripts/`, `dashboard/` ou `mcp/`, déjà compatibles `swarm`).
- Préserver les notes de dépannage `run_workflow` (`docs/troubleshooting-and-lifecycle.md`) en précisant son statut opt-in.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :** `plugin/skills/gravity/SKILL.md`, `README.md`, `plugin/README.md`, `docs/command-cheatsheet.md`, `docs/user-journey.md`, `docs/architecture.md`, `docs/getting-started.md`, `docs/README.md`, `docs/roadmap.md`, `docs/troubleshooting-and-lifecycle.md`, `CHANGELOG.md`.
- **Exclu :** toute modification de `plugin/dashboard/`, `plugin/mcp/`, `plugin/scripts/`, `tests/`, aucun `git commit`/`push`/`tag`.

## Ancres exactes
- `plugin/skills/gravity/SKILL.md (~L31)` — inverser la priorité en faveur de `/swarm` optimisé par défaut (`run_workflow` opt-in & `evals`), en conservant le budget concis du skill.
- `README.md (~L19, ~L104)` — présenter `/swarm` optimisé par défaut et `run_workflow` (`wave_runner.py`) en opt-in / evals.
- `plugin/README.md (~L25)` — aligner la ligne `gravity-workflow` du tableau des modules sur `/swarm` par défaut (`run_workflow` opt-in).
- `docs/command-cheatsheet.md (~L52-L53, ~L61, ~L70)` — placer `/swarm` comme orchestration par défaut (Palier 3) et `run_workflow` (`wave_runner.py`) en opt-in / evals.
- `docs/user-journey.md (~L12, ~L29, ~L40)` — mettre à jour le diagramme Mermaid et le Palier 3 sur `/swarm` optimisé par défaut + `run_workflow` opt-in.
- `docs/architecture.md (~L13, ~L77)` — aligner la description de `gravity-workflow` et du flux d'orchestration sur `/swarm` par défaut.
- `docs/getting-started.md (~L27)` — aligner le Palier 3 sur `/swarm` par défaut (`run_workflow` opt-in).
- `docs/README.md (~L21, ~L26)` — aligner le sommaire et le rappel `gravity-workflow`.
- `docs/roadmap.md (~L17)` — refléter `/swarm` optimisé par défaut et `run_workflow` opt-in.
- `docs/troubleshooting-and-lifecycle.md (~L72)` — préciser que `wave_runner.py` / `review_pipeline.py` concernent le moteur opt-in `run_workflow` (et ajouter une courte note worktrees Swarm si pertinent).
- `CHANGELOG.md (~L6-L45)` — ajouter une entrée sous `## [Unreleased]` (`### Changed`).

## Invariants à respecter
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- UTF-8 sans BOM, LF `\n`, aucun lien Markdown cassé dans `docs/`, `README.md` ou `plugin/README.md`.
- Conserver `plugin/skills/gravity/SKILL.md` dans la limite de taille validée par `validate.py --strict`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] Tous les guides et `SKILL.md` présentent `/swarm` optimisé par défaut et `run_workflow` en opt-in explicite / evals.
- [ ] Aucun lien cassé ni régression de validation stricte.
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Mode `caveman ultra` : fournir `changed_files` (`1..20`), sortie exacte des 3 commandes et entrée `CHANGELOG.md` proposée.
