# Task — `gravity-architect` : Support optionnel `Nom de vague` (`wave_name`)

- **Vague :** `1`
- **Nom de vague :** `Fondation nommage vagues et progression backend`
- **Dépôt cible :** `gravity-architect` (`../gravity-architect`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `quick`
- **Spec source :** `specs/archive/2026-11-25-live-workflow-tasks-waves-tracking.md`
- **Date / Statut :** `2026-11-26` — `superseded` *(absorbé dans `TASK-ARCH-03` / `TASK-ARCH-03a`, M4, `SPEC-ARCH-01`)*

---

## Contexte & Objectif
Les tasks et manifestes `wave_plan_v1` n'exposent aujourd'hui qu'un numéro de vague (`Vague 1`), rendant le suivi d'avancement peu lisible dans `atelier_status.py` et le dashboard Live. Cette task ajoute un champ optionnel `- **Nom de vague :**` (`wave_name`) dans le parseur, l'export `wave_plan_v1`, `atelier_status.py` et `task-template.md`, avec dérivation automatique lorsque le champ est absent.

## Décisions figées
- **`wave_name` optionnel + dérivation :** `parse_artifact_file()` extrait `wave_name` via `WAVE_NAME_LINE_RE` (`""` si absent ou jeton vide). `waves.py::export_wave()` résout le nom de la vague (premier `wave_name` non vide des tasks de la vague, ou dérivation lisible à partir des titres/dépôts) et l'expose en `"wave_name"` au niveau racine du manifeste `wave_plan_v1` et sur chaque entrée exportée ; si deux tasks d'une même vague déclarent des `wave_name` distincts non vides, conserver le premier ou émettre un avertissement dans `validate_waves()` sans bloquer les tasks existantes sans `Nom de vague`.
- **Contrainte stricte `<= 650` lignes sur `plugin/core/*.py` :** `plugin/core/io_utils.py` fait exactement `650 L` (`tests/test_core_structure.py`). Compacter des blocs redondants de `io_utils.py` pour que l'ajout de `WAVE_NAME_LINE_RE` / `wave_name` maintienne strictement `<= 650` lignes.
- **Compatibilité `atelier_status.py` :** conserver les clés `"Vague {w}"` / `"Sans vague"` dans `payload["tasks_by_wave"]` (assertées par `tests/test_hooks_and_status.py`), ajouter `"wave_names": {"Vague 1": "<nom>", ...}` dans le payload JSON et afficher `**Vague {w}** — <nom>` en Markdown uniquement si le nom est renseigné.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/core/io_utils.py` *(code)*
  - `plugin/core/waves.py` *(code)*
  - `plugin/scripts/atelier_status.py` *(code)*
  - `plugin/templates/task-template.md` *(template non-code)*
  - `tests/test_waves.py` *(test, non-code)*
  - `tests/test_hooks_and_status.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** `plugin/core/renderers.py`, `plugin/scripts/validate.py`, `../gravity/*`, `../gravity-workflow/*`.

## Ancres exactes
- `plugin/core/io_utils.py::parse_artifact_file (~L473, ~L579-L632)` — *ajouter `WAVE_NAME_LINE_RE`, extraire `wave_name` via `_clean_optional_field`, compacter pour rester strictement `<= 650` lignes.*
- `plugin/core/waves.py::export_wave (~L104-L236, ~L256-L329)` — *ajouter `resolve_wave_name()`, avertissement optionnel sur noms divergents dans `validate_waves()`, et champ `"wave_name"` dans `wave_plan_v1` (`export_wave`).*
- `plugin/scripts/atelier_status.py::_summarize_tasks (~L25-L42, ~L91-L193, ~L196-L245)` — *préserver clés `"Vague N"` dans `tasks_by_wave`, collecter `wave_names` et enrichir `format_status_markdown()`.*
- `plugin/templates/task-template.md (~L1-L12)` — *ajouter `- **Nom de vague :** \`...\` *(optionnel)*`.*
- `tests/test_waves.py` — *tester `parse_artifact_file` (`wave_name` présent/absent), `export_wave` avec `wave_name` explicite et dérivé.*
- `tests/test_hooks_and_status.py` — *vérifier conservation clés `Vague 1`/`Vague 2` sans `Nom de vague` et affichage `wave_names` quand présent.*
- `CHANGELOG.md` — *ajouter entrée `[Unreleased]` en worktree.*

## Invariants à respecter
- Branche **`dev`**, 100 % stdlib Python 3.10+, UTF-8 sans BOM et fins de ligne LF.
- Tous les modules `plugin/core/*.py` strictement `<= 650` lignes (`tests/test_core_structure.py`).
- Zéro régression sur les tasks sans `Nom de vague`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `parse_artifact_file()` et `export_wave()` exposent `wave_name` (explicite ou dérivé) sans casser les tasks sans `Nom de vague`.
- [ ] `plugin/core/io_utils.py` et tous `plugin/core/*.py` restent `<= 650` lignes.
- [ ] `atelier_status.py` conserve `"Vague N"` dans `tasks_by_wave` et expose `wave_names`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -v
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, nombre de lignes de `plugin/core/io_utils.py`, résumé des tests ajoutés/passés, résultat exact des 3 vérifications et confirmation de l'entrée `CHANGELOG.md`.
