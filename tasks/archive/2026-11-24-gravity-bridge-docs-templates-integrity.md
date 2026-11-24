# Handoff — `gravity-bridge` : Alignement docs `--no-fix-python`, `AGENTS.md` & `validate.py`

- **Dépôt cible :** `gravity-bridge` (`../gravity-bridge`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-24-docs-templates-ecosystem-integrity.md`
- **Date / Statut :** `2026-11-24` — `ready`

---

## Contexte & Objectif
1. Mettre à jour la documentation (`DOC-07`, `TPL-10`) : `README.md` encore titré `v0.3.0` (`0.3.1` actuel), `--no-fix-python` absent de la liste des "11 drapeaux communs" dans `README.md` et `plugin/README.md`, et bloc ```powershell dans `AGENTS.md`.
2. Aligner `plugin/scripts/validate.py` sur le contrat écosystème (`INT-01`, `INT-03`, `INT-06`).
3. Vérifier et signaler l'état Git du dépôt pour la préparation release (aucune branche locale `main` et worktree résiduel `workflow-builder-7cd58ed0` observés lors de l'audit).

## Décisions figées
- Ne pas toucher à `plugin/core/store.py` (chantier SRP dédié au backlog).
- Ne pas exécuter de `commit`/`push`/`tag` ni de nettoyage destructif de branches/worktrees sans validation humaine : se limiter aux fichiers du lot et rapporter l'état Git exact dans le retour.

## Périmètre
- **Inclus :**
  - `README.md` & `plugin/README.md` (`DOC-07`) : passer `README.md:1` à `v0.3.1` et inclure `--no-fix-python` dans la liste des drapeaux communs d'`install.py` (dans `README.md` et `plugin/README.md`).
  - `AGENTS.md` (`TPL-10`, rester `<= 2 500 o`) : remplacer le fence ```powershell par des puces ou ```bash neutres avec mention `python3` POSIX / `python` Windows.
  - `plugin/scripts/validate.py` (`INT-01`, `INT-03`, `INT-06`) :
    - Valider `ui.mode` contre l'enum officiel `{"none", "core", "transition-sidecar", "transition-mcp", "mcp-app"}` (actuellement libre non vide).
    - Étendre le contrôle UTF-8 sans BOM + LF à tous les `.py`, `.md`, `.json` du plugin (pas uniquement 4 fichiers).
    - Valider `suggestedPrompts` (`3` entrées, `<= 100` caractères, format `/cmd — résumé`) en erreur bloquante.
  - `CHANGELOG.md` (`[Unreleased]`) & tests associés sous `tests/`.
- **Exclu :** découpage `plugin/core/store.py`, tout `commit`/`push`/`tag`/`git worktree prune`.

## Fichiers probables
- `README.md`, `plugin/README.md`, `AGENTS.md`, `CHANGELOG.md`
- `plugin/scripts/validate.py`
- `tests/test_packaging_install.py` (ou test validateur dédié sous `tests/`)

## Invariants à respecter
- **Branche `dev` uniquement** (0 `commit`, 0 `git push`, 0 `tag` autonome).
- KISS/YAGNI/DRY/SOLID/CUPID, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF ; 0 `hooks.json` permanent ; 0 fichier workspace ; `"command": "python3"` dans `mcp_config.json` ; tests isolés `TemporaryDirectory`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `README.md`, `plugin/README.md`, `AGENTS.md` et `CHANGELOG.md` (`[Unreleased]`) synchronisés (`v0.3.1`, `--no-fix-python`, 0 `powershell`, liens relatifs OK, 0 chemin absolu)
- [ ] `validate.py --strict` vérifie `ui.mode`, BOM/LF exhaustif et `suggestedPrompts <= 100 c`
- [ ] Tests unitaires isolés (`TemporaryDirectory`, 0 lecture/écriture sur `~/.gemini/`)
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Fournir : fichiers modifiés, résultats exacts des vérifications, état `git branch -a` / `git worktree list`, entrée `CHANGELOG.md` proposée et `file_refs` relatifs (`<= 20`, 0 sous-dispatch si `depth >= 1`).
