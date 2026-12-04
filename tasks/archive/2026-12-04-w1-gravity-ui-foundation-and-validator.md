# Task — `gravity-ui` : Socle dépôt, manifests, installeur, validateur & `_shared`

- **Task ID :** `TASK-UI-01`
- **Spec ID :** `SPEC-UI-01`
- **Spec source :** `specs/2026-12-04-gravity-ui-module.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-6`
- **Date / Statut :** `2026-12-04` — `done`
- **Vague :** `1`
- **Nom de vague :** `Socle dépôt & outillage SPI-4`
- **Dépôt cible :** `gravity-ui` (`../gravity-ui`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Initialiser le 5e dépôt autonome `../gravity-ui` (`main` + `dev`) conforme au standard `templates/repo-standard.md` (`DEC-ARCH-01`) avec ses manifests (`plugin.json`, `config/module.json`), sa documentation (`AGENTS.md`, `plugin/rules/AGENTS.md`, `SKILL.md`, `README.md`, `CHANGELOG.md`), son logo SVG 1:1, la projection initiale `_shared` (`sync_shared`), l'installeur `install.py` (`_shared.installer_core`) et le validateur `plugin/scripts/validate.py` (`_shared.validator_core` + check JS pur DOM).

## Décisions figées
- Décision 1 : Initialiser `../gravity-ui` avec une branche `main` portant le commit initial puis créer et basculer sur la branche `dev` pour toute l'exécution en worktree isolé.
- Décision 2 : Respecter strictement les budgets : `AGENTS.md <= 2 500 o` avec 3 sections `##`, `plugin/rules/AGENTS.md <= 600 o` sans frontmatter YAML, et description YAML de `plugin/skills/gravity-ui/SKILL.md <= 160` caractères.
- Décision 3 : Déclarer `ui.mode: "mcp-app"`, `SPI-1` (`scripts/dashboard_provider.py`), `SPI-2` (`capture_policy` `/gravity-ui` hors `status`/`help`/`overlay`) et `$GRAVITY_HOME/ui/` dans `plugin/config/module.json`.
- Décision 4 : Projeter `../gravity/shared/gravity_shared/` dans le worktree via `sync_shared._apply_repo` sans encore modifier `../gravity` (enregistré en Vague 5 `TASK-UI-06`).

## Périmètre (`<= 5` fichiers code hors plomberie/tests/docs)
- **Inclus :**
  - `plugin/plugin.json` *(code — manifeste 9 champs)*
  - `plugin/config/module.json` *(code — contrat `mcp-app`, `SPI-1`, `SPI-2`)*
  - `install.py` *(code — 11 flags `_shared.installer_core` + rollback)*
  - `plugin/scripts/validate.py` *(code — `_shared.validator_core` + check JS pur DOM)*
  - `.gitattributes` *(plomberie LF, hors quota)*
  - `.gitignore` *(plomberie, hors quota)*
  - `plugin/assets/logo.svg` *(asset SVG 1:1, hors quota)*
  - `plugin/.shared_manifest.json` *(projection `_shared`, hors quota)*
  - `AGENTS.md` *(doc, non-code)*
  - `README.md` *(doc, non-code)*
  - `plugin/README.md` *(doc, non-code)*
  - `plugin/rules/AGENTS.md` *(doc, non-code)*
  - `plugin/skills/gravity-ui/SKILL.md` *(doc, non-code)*
  - `tests/test_validate_and_install.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** tout code métier ou serveur réservé aux vagues suivantes

## Ancres exactes
- *(Création initiale du dépôt — aucune ancre préexistante requise.)*

## Invariants à respecter
- Dépôt `../gravity-ui` (`main` + `dev`), 100 % stdlib Python 3.10+, `< 800 L`/`.py`, UTF-8 sans BOM, LF, zéro chemin absolu machine.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `../gravity-ui` initialisé (`main` + `dev`), `_shared` synchronisé SHA-256, `install.py` et `validate.py --strict` opérationnels avec rollback testé.
- [ ] `AGENTS.md <= 2 500 o` (3 `##`), `plugin/rules/AGENTS.md <= 600 o` (0 frontmatter), `SKILL.md` (`description <= 160` car.), `CHANGELOG.md` (`[Unreleased]`).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir commits créés (`main` et `dev`), tailles exactes `AGENTS.md`/`rules/AGENTS.md`/`SKILL.md`, résultats de validation et confirmation `CHANGELOG.md`.
