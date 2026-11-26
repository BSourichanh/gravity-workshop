# Task — `gravity` : Bus `signal_bus.py` (`signal_v1`) & validation `SPI-1..SPI-3`

- **Task ID :** `TASK-SHARED-05`
- **Spec ID :** `SPEC-SHARED-03`
- **Spec source :** `specs/2026-11-26-spec-shared-03-signal-bus-and-spi-contracts.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `ready`
- **Vague :** `5`
- **Nom de vague :** `M3 Socle Partagé — Signal Bus & SPI`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w2-gravity-shared-transcript-reader, 2026-11-26-w3-gravity-shared-installer-and-sync, 2026-11-26-w4-gravity-shared-validator-core`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Créer `shared/gravity_shared/signal_bus.py` (`signal_v1` sous `$GRAVITY_HOME/signals/<topic>/<slug>.json` via `atomic_io` + `file_lock` + `path_safety`) et formaliser la validation des blocs `SPI-1` (`dashboard`), `SPI-2` (`capture_policy`) et `SPI-3` (`signals`) dans `validator_core.py`, puis valider la projection `sync_shared.py --apply` / `--check` en clôture M3.

## Décisions figées
- Décision 1 : Enveloppe `signal_v1` strictement typée (`schema_version: 1`, `topic`, `producer`, `emitted_at`, `sample_count`, `window_size`, `payload`).
- Décision 2 : Rejet traversal/symlink sur tout `topic` ou `slug` passé à `signal_bus.py`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `shared/gravity_shared/signal_bus.py` *(code, 1/5)*
  - `shared/gravity_shared/validator_core.py` *(code, 2/5)*
  - `tests/test_shared_signal_bus.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** projection `*/plugin/_shared/` sur les compagnons avant M4/M5 (exécutée par orchestrateur / `sync_shared.py --apply`).

## Ancres exactes
- `shared/gravity_shared/signal_bus.py::publish_signal (~L1-L260)` — *new file : `publish_signal`, `read_signal`, `list_topic_signals` (`signal_v1` dans `$GRAVITY_HOME/signals/<topic>/<slug>.json`)*
- `shared/gravity_shared/validator_core.py::validate_module_contract (~L180-L320)` — *(créé en W4 / TASK-SHARED-04) formaliser validation schémas `dashboard` (`SPI-1`), `capture_policy` (`SPI-2`) et `signals` (`SPI-3`)*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `< 350` L pour `signal_bus.py`, `< 650` L pour `validator_core.py`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `signal_bus.py` rejette `..`, `/`, `\` et symlinks/jonctions ; écritures atomiques sous verrou fail-closed.
- [ ] `validator_core.py` valide `SPI-1`, `SPI-2` et `SPI-3` sans rejeter les modules sans bloc optionnel.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 -I -m unittest discover -s tests -p "test_shared_*.py"
  python3 scripts/sync_shared.py --apply && python3 scripts/sync_shared.py --check
  ```

## Retour attendu pour l'atelier
Fournir `signal_bus.py`, mise à jour `validator_core.py`, résultats `test_shared_*.py` + `sync_shared.py --check` et confirmation `CHANGELOG.md`.
