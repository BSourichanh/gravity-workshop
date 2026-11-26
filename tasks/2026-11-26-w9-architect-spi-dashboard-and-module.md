# Task — `gravity-architect` : Fournisseur `SPI-1` `dashboard_provider.py` & contrat `module.json` (`SPI-1`/`SPI-2`)

- **Task ID :** `TASK-ARCH-03b`
- **Spec ID :** `SPEC-ARCH-01`
- **Spec source :** `specs/2026-11-26-spec-arch-01-architect-refonte-and-spi.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `ready`
- **Vague :** `9`
- **Nom de vague :** `M4 Architect — SPI Dashboard & Module Contract`
- **Dépôt cible :** `gravity-architect` (../gravity-architect)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w8-architect-core-wip-and-locks`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Créer `plugin/scripts/dashboard_provider.py` (`< 550` L) implémentant le contrat `SPI-1` (`--view architect --since-signature <sig> --json`) avec parsing FR/EN et lecture RO stricte de `$GRAVITY_HOME/architect/ateliers.json` + `gravity-workshop` (remplaçant `architect_provider.py` retiré de `gravity`), et déclarer les blocs `dashboard` (`SPI-1`) et `capture_policy` (`SPI-2`) dans `plugin/config/module.json`.

## Décisions figées
- Décision 1 : `dashboard_provider.py` opère en lecture seule absolue et supporte le fast-path `since_signature` (`unchanged: true`).
- Décision 2 : `plugin/config/module.json` déclare `capture_policy` (`commands: ["/gravity-architect"]`, `exclude_subcommands: ["init", "add", "sync", "status", "archive", "audit"]`, `consultative_bypass: true`, `label_prefix: "architect"`).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/scripts/dashboard_provider.py` *(code, 1/5)*
  - `plugin/config/module.json` *(code/config JSON, 2/5)*
  - `tests/test_dashboard_provider.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** modification directe de `gravity` ou `gravity-metrics`.

## Ancres exactes
- `plugin/scripts/dashboard_provider.py::get_architect_view (~L1-L480)` — *new file : fournisseur `SPI-1` CLI `--view architect --since-signature --json` (< 550 L, parsing FR/EN, RO stricte)*
- `plugin/config/module.json::schema_version (~L1-L45)` — *déclarer `dashboard` (`SPI-1`) et `capture_policy` (`SPI-2`)*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `< 550` L, `validate.py --strict` vert (`dashboard_provider` autorisé dans `_shared.validator_core`).

## Critères d'acceptation & Vérifications obligatoires
- [ ] `dashboard_provider.py --view architect --json` retourne le payload conforme `SPI-1` et gère `since_signature`.
- [ ] `validate.py --strict` et `agy plugin validate ./plugin --strict` verts.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest discover -s tests -p "test_*.py"
  python3 plugin/scripts/validate.py --strict
  ```

## Retour attendu pour l'atelier
Fournir taille `dashboard_provider.py`, payload exemple `SPI-1`, résultats tests et confirmation `CHANGELOG.md`.
