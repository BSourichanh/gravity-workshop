# Task — `gravity` : Documentation `/gravity update`, `SKILL.md` & `validate.py`

- **Vague :** `2`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-25-w1-gravity-core-updater-and-sources`
- **Profil workflow :** `quick`
- **Spec source :** `specs/2026-11-25-gravity-update-v1.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Exposer officiellement la sous-commande `/gravity update` (et ses flags `--check-updates`, `--force`, `--modules`, `--link`, `--repos-root`, `--offline`, `--dry-run`) dans `SKILL.md`, `plugin/rules/AGENTS.md`, le validateur `validate.py` et la documentation utilisateur (`docs/command-cheatsheet.md`, `docs/troubleshooting-and-lifecycle.md`), tout en respectant strictement les budgets d'octets (`AGENTS.md <= 600 o`, `SKILL.md <= 6 000 o`).

## Décisions figées
- `plugin/rules/AGENTS.md` doit rester `<= 600` octets (`RULES_EDITORIAL_TARGET_BYTES`) pour passer `validate.py --strict` sans warning.
- `plugin/scripts/validate.py::_validate_skills` vérifie la présence de `"update"` en plus des sous-commandes existantes dans `skills/gravity/SKILL.md`.
- `plugin/skills/gravity/SKILL.md` documente `/gravity update` dans le tableau des sous-commandes (titre, options clés, note sur `--check-updates` et `sources.json`) en restant `<= 6 000` octets.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :** `plugin/scripts/validate.py`, `plugin/skills/gravity/SKILL.md`, `plugin/rules/AGENTS.md`, `docs/command-cheatsheet.md`, `docs/troubleshooting-and-lifecycle.md`, `tests/test_validate.py`, `CHANGELOG.md`.
- **Exclu :** `plugin/core/`, `plugin/scripts/init_env.py`, aucun `git commit`/`push`/`tag`.

## Ancres exactes
- `plugin/scripts/validate.py::_validate_skills (~L390-L427)` — ajouter `"update"` au tuple des sous-commandes requises (`~L424`) dans `skills/gravity/SKILL.md`.
- `plugin/skills/gravity/SKILL.md (~L1-L30)` — ajouter `/gravity update` dans le tableau des sous-commandes et le titre (`<= 6 000` octets).
- `plugin/rules/AGENTS.md (~L1-L5)` — mentionner `--update` / `--check-updates` en restant strictement `<= 600` octets UTF-8.
- `docs/command-cheatsheet.md` — ajouter `/gravity update` et `ecosystem_install.py --pull`.
- `docs/troubleshooting-and-lifecycle.md` — documenter `/gravity update`, `sources.json` et `ecosystem_install.py --pull`.
- `tests/test_validate.py` — vérifier la validation de `"update"` dans `SKILL.md` et le budget `AGENTS.md <= 600 o`.
- `CHANGELOG.md` — compléter `[Unreleased]` avec l'exposition `/gravity update` et la documentation.

## Invariants à respecter
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- UTF-8 sans BOM, LF `\n`, `plugin/rules/AGENTS.md <= 600 o`, `plugin/skills/gravity/SKILL.md <= 6 000 o`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `plugin/scripts/validate.py --strict` passe avec 0 erreur et 0 warning (`AGENTS.md <= 600 o`).
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Mode `caveman ultra` : fournir `changed_files` (`1..20`), sortie exacte des 3 commandes et entrée `CHANGELOG.md` proposée.
