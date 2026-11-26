# Task — `gravity-metrics` : Ancrage capture `expected_prompt` & `--from-step` (`ACT-05-01`)

- **Vague :** `1`
- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-25-audit-05-p0-hardening-v1.md`
- **Date / Statut :** `2026-11-25` — `done` (`94bf14c`)

---

## Contexte & Objectif
Corriger l'anomalie P0 `AUD-05-01` qui a amputé `74.2%` du coût réel de la session `gravity-update-v1` (`4de96631`, `window_start_step=133` au lieu du step `54`). Lors d'un réveil réactif de tâche ou d'une reprise après redémarrage, `current_turn_start_step_in_transcript()` s'arrête dès le premier `PLANNER_RESPONSE` rencontré depuis la fin et renvoie `max_step + 1`. De plus, `cli.py record/archive` n'expose pas encore l'option `--from-step` nécessaire au ré-archivage ciblé.

## Décisions figées
- Décision A1 : livrer `ACT-05-01` seul dans `gravity-metrics` (sans modifier `pricing_catalog.json`, `collector.py` ni `workspace_resolver.py`, différés en Lots B–E).
- Décision A3 : `cli.py record/archive` doit exposer `--from-step <N>` (`>= 0`, incompatible avec `--full`) afin de permettre en Phase 4 le ré-archivage de `4de96631` depuis le `step 54`.
- Ne jamais muter `$GRAVITY_HOME/metrics/history.jsonl` ni les fichiers réels de `$GRAVITY_HOME/metrics/` pendant cette task (tests uniquement en répertoires temporaires).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus (`3` fichiers code + `2` tests + `1` doc) :** `plugin/metrics/lifecycle.py`, `plugin/hooks/pre_invocation_metrics.py`, `plugin/scripts/cli.py`, `tests/test_lifecycle_and_ux_v050.py`, `tests/test_hook.py`, `CHANGELOG.md`.
- **Exclu :** `plugin/config/pricing_catalog.json`, `plugin/metrics/collector.py`, `plugin/metrics/pricing.py`, `plugin/metrics/workspace_resolver.py`, aucun `git commit`/`push`/`tag`.

## Ancres exactes
- `plugin/metrics/lifecycle.py::current_turn_start_step_in_transcript (~L209-L250)` — ajouter le paramètre keyword-only `expected_prompt: Optional[str] = None` et un helper `_normalize_user_prompt()` retirant `<ADDITIONAL_METADATA>...</ADDITIONAL_METADATA>`, `<USER_SETTINGS_CHANGE>...</USER_SETTINGS_CHANGE>`, `</?USER_REQUEST>` et compressant les espaces. Si `expected_prompt` normalisé est non vide, remonter `entries` en sens inverse et retourner le `step_index` du dernier `USER_INPUT` correspondant (en traversant d'éventuels `PLANNER_RESPONSE`/`SYSTEM_MESSAGE` intermédiaires d'un réveil réactif) ; sinon (ou si aucune correspondance), conserver le repli exact actuel.
- `plugin/hooks/pre_invocation_metrics.py::_maybe_auto_start_architect_capture (~L474-L519)` — passer `expected_prompt=cleaned` lors de l'appel à `current_turn_start_step_in_transcript(tpath, expected_prompt=cleaned)`.
- `plugin/scripts/cli.py::_cmd_archive (~L272-L325)` & `plugin/scripts/cli.py::build_parser (~L522-L556)` — ajouter `--from-step` (`type=int`, `default=None`) sur le sous-parseur `record`/`archive`, rejeter `from_step < 0` ou la combinaison `--from-step` + `--full` via `_emit_error(args, ...)`, et transmettre `from_step=args.from_step` à `archive_conversation(...)`.
- `tests/test_lifecycle_and_ux_v050.py` & `tests/test_hook.py` — couvrir :
  1. Réveil réactif (`USER_INPUT` `/gravity-architect ...` au step `54` suivi de `PLANNER_RESPONSE` + `SYSTEM_MESSAGE` jusqu'au step `132`) avec `expected_prompt` → retourne `54` (et jamais `133`).
  2. Rétrocompatibilité quand `expected_prompt` est `None` ou absent du transcript.
  3. `cli.py record <cid> --from-step 54 --force` + rejet propre (`exit != 0`) pour `--from-step -1` et pour `--from-step 54 --full`.
- `CHANGELOG.md (~L1-L25)` — ajouter une entrée sous `## [Unreleased]` (`### Added` / `### Fixed`).

## Invariants à respecter
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- 100 % stdlib Python 3 ; UTF-8 sans BOM, LF `\n` ; 0 écriture dans le workspace utilisateur.
- Conserver `"python3"` dans `hooks.json` et le comportement non-interactif de `cli.py` (`--json`).

## Critères d'acceptation & Vérifications obligatoires
- [ ] `current_turn_start_step_in_transcript(..., expected_prompt=...)` ancre toujours sur le `USER_INPUT` correspondant même après réveil réactif.
- [ ] `cli.py record/archive` accepte `--from-step <N>` et rejette les combinaisons invalides.
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Mode `caveman ultra` : fournir `changed_files` (`1..20`), sortie exacte des 3 commandes de validation/tests et entrée `CHANGELOG.md` proposée.
