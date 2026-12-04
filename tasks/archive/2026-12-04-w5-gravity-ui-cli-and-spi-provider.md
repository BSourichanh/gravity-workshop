# Task — `gravity-ui` : CLI `cli.py` & Fournisseur `SPI-1` (`dashboard_provider.py`)

- **Task ID :** `TASK-UI-05`
- **Spec ID :** `SPEC-UI-01`
- **Spec source :** `specs/2026-12-04-gravity-ui-module.md`
- **Acceptance Criteria Covered :** `AC-2`, `AC-5`, `AC-6`
- **Date / Statut :** `2026-12-04` — `done`
- **Vague :** `5`
- **Nom de vague :** `CLI, SPI-1 & enregistrement écosystème 5/5`
- **Dépôt cible :** `gravity-ui` (`../gravity-ui`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-04-w4-gravity-ui-mcp-server-and-loopback-proxy`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Implémenter l'interface CLI 0-token (`plugin/scripts/cli.py`) et le fournisseur `SPI-1` lecture seule (`plugin/scripts/dashboard_provider.py`) consommé dynamiquement par `gravity` Core (`--view health`, `--view ui-summary`), puis préparer l'activation finale `5/5` avec le lot compagnon de `gravity`.

## Décisions figées
- Décision 1 : `cli.py` expose `status`, `inspect-url`, `export-overlay`, `pins list|clear`, `sessions list|clean` et `help` avec `--json` sur chaque sous-commande et confinement `_shared.path_safety`.
- Décision 2 : `dashboard_provider.py` supporte `--view health` et `--view ui-summary` en lecture seule stricte (`0` écriture sous `$GRAVITY_HOME/ui/`), respecte l'isolation `gemini_home` / env explicite et le timeout `< 15 s` ; si `$GRAVITY_HOME/ui/` est absent/vide, retourne un payload sain avec compteurs à zéro et avertissement non bloquant.

## Périmètre (`<= 5` fichiers code hors plomberie/tests/docs)
- **Inclus :**
  - `plugin/scripts/cli.py` *(code — CLI `--json`)*
  - `plugin/scripts/dashboard_provider.py` *(code — fournisseur `SPI-1` RO)*
  - `tests/test_cli.py` *(test, non-code)*
  - `tests/test_dashboard_provider.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** les modifications du dépôt central traitées en parallèle dans le lot compagnon de la Vague 5

## Ancres exactes
- *(Création de nouveaux fichiers sous `plugin/scripts` — aucune ancre préexistante requise.)*

## Invariants à respecter
- Branche `dev` (`../gravity-ui`), 100 % stdlib Python 3.10+, `< 800 L`/`.py`, `0` écriture disque en `SPI-1`, UTF-8 sans BOM, LF.

## Critères d'acceptation & Vérifications obligatoires
- [ ] Toutes les sous-commandes `cli.py --json` (`export-overlay`, `inspect-url`, `pins`, `sessions`, `status`) et `dashboard_provider.py` (`health`, `ui-summary`) validées par tests unitaires.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir sorties JSON de test CLI/`SPI-1`, résultats complets de la suite unitaire et confirmation `CHANGELOG.md`.
