# Task — `gravity` : Lecteur RO optionnel Diaulos (`gravity_shared`)

- **Task ID :** `TASK-DIA-01`
- **Spec ID :** `SPEC-DIA-01`
- **Spec source :** `specs/2026-12-02-diaulos-observability.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-4`
- **Date / Statut :** `2026-12-02` — `done`
- **Vague :** `1`
- **Nom de vague :** `Socle Diaulos, Metrics, CLI & Reviewer`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Ajouter dans le socle partagé `gravity_shared` (`SPI-4`) un lecteur strictement en lecture seule et optionnel de `$AGENT_BRIDGE_HOME` (`~/.agent-bridge`), afin d'exposer les métadonnées des pairs actifs (`peers/*.json`) et les compteurs d'inbox (`inbox/<adresse>/*.json`) sans dépendance dure ni fuite de contenu de messages.

## Décisions figées
- Retourner silencieusement `{"available": False, "peers": [], "inbox_pending": {}}` lorsque `$AGENT_BRIDGE_HOME` (défaut `~/.agent-bridge`) est absent ou illisible (`0` exception, `0` subprocess).
- Borner la lecture à `<= 200` fichiers (`peers/*.json`, `inbox/*/*.json`) et ne **jamais** lire, stocker ou retourner les corps textuels des messages ni aucun secret.
- Projeter le module vers `plugin/_shared/diaulos_reader.py` via `scripts/sync_shared.py --repos gravity` (`SPI-4`) et maintenir `plugin/.shared_manifest.json` à jour.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `shared/gravity_shared/diaulos_reader.py` *(code SSOT, projeté vers `plugin/_shared/diaulos_reader.py` + `plugin/.shared_manifest.json`)*
  - `tests/test_diaulos_reader.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/dashboard/providers/*`, `plugin/mcp/ui/*`, `../gravity-metrics/*`.

## Ancres exactes
- `shared/gravity_shared/__init__.py (~L1-L25)` — *point de référence SSOT `gravity_shared` pour créer `shared/gravity_shared/diaulos_reader.py`*
- `scripts/sync_shared.py::main (~L258)` — *projection SHA-256 vers `plugin/_shared/diaulos_reader.py` et `plugin/.shared_manifest.json`*
- `tests/test_diaulos_reader.py` — *couverture unitaire (`~/.agent-bridge` absent, `peers/*.json` + `inbox/`, borne `<= 200`, 0 exposition du corps de message)*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, `0` écriture dans `~/.agent-bridge` ou dans un workspace cible.
- `sync_shared.py --check --repos gravity` doit passer sans écart SHA-256.
- Ne pas exécuter `git commit`/`git push` depuis le worktree.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `shared/gravity_shared/diaulos_reader.py` lit uniquement les métadonnées structurelles (`address`, `kind`, `workspace`, `live`, `pending_count`), sans corps de message ni secret, et retourne `available: False` proprement si absent.
- [ ] `plugin/_shared/diaulos_reader.py` et `plugin/.shared_manifest.json` synchronisés via `sync_shared.py`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check --repos gravity && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact de `sync_shared.py --check` et des validations, et confirmation de l'entrée `CHANGELOG.md`.
