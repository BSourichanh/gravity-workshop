# Handoff — `gravity` : Alignement `AGENTS.md` sur le squelette standard 3 sections

- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-22-ecosystem-standard-and-hot-cold-archiving.md` *(Gravity Architect)*
- **Date / Statut :** `2026-11-22` — `done` *(livré sur `dev` commit `996afbe`)*

---

## Contexte & Objectif
Dans le cadre de l'uniformisation structurelle des dépôts de l'écosystème Gravity (pour réduire le coût en tokens et homogénéiser les audits automatiques), il faut restructurer le fichier racine `AGENTS.md` de `gravity` selon le squelette canonique à **3 sections** et **≤ 2 500 octets**, sans perdre aucun des invariants existants.

## Décisions figées
1. Conserver la taille de `AGENTS.md` **≤ 2 500 octets** (UTF-8).
2. Structurer `AGENTS.md` autour de exactement ces **3 sections H2 (`##`)** :
   - `## Périmètre & Architecture` — rôle du harnais (`gravity-plugin/`, `workspace-template/`, `install.py`, `uninstall.py`, `docs/`), séparation stricte de périmètre avec `../gravity-metrics` (coûts/tokens/cache exclus).
   - `## Invariants` — reprendre **100 % des invariants existants** :
     - branche `dev` obligatoire (jamais de développement direct sur `main`) ;
     - conventions Git & versioning réservées au chef d'orchestre uniquement (`dev` / branches dédiées, jamais de commit/push direct sur `main`, *Conventional Commits*, SemVer synchronisé dans `gravity-plugin/plugin.json` + `CHANGELOG.md` *Keep a Changelog*, tags annotés `vX.Y.Z` lors des releases ; jamais exécuté par `planner`, `builder`, `reviewer` ni workers `swarm`) ;
     - **100 % bibliothèque standard Python 3** (`gravity-plugin/`, `workspace-template/`, `install.py`, `uninstall.py`, `tests/`) ;
     - documentation vivante [`docs/`](docs/README.md) mise à jour dans le même lot ;
     - intégrité du socle (`gravity-plugin/` & `workspace-template/` modifiés sur demande explicite uniquement, `"python3"` conservé dans `hooks.json` et `sidecar.json` du dépôt source) ;
     - zéro jargon interdit (`Module XX` proscrit dans `gravity-plugin/skills/` et `docs/`).
   - `## Vérifications obligatoires` — lister les 4 commandes exactes de validation et tests.

## Périmètre
- **Inclus :** `AGENTS.md` uniquement.
- **Exclu :** ne modifier ni `gravity-plugin/`, ni `workspace-template/`, ni `install.py`, ni `uninstall.py`, ni `docs/`, ni créer de release/tag dans ce lot (sauf demande explicite de l'utilisateur).

## Fichiers probables
- `AGENTS.md` — *restructuration en 3 sections sous 2 500 octets*

## Invariants à respecter
- Travailler sur la branche `dev` (jamais directement sur `main`).
- 100 % des règles actuelles de `AGENTS.md` doivent rester présentes et sans ambiguïté.
- Taille finale vérifiée `<= 2500` octets en UTF-8.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `AGENTS.md` contient les 3 sections (`## Périmètre & Architecture`, `## Invariants`, `## Vérifications obligatoires`) et pèse `<= 2500` octets.
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python gravity-plugin/scripts/validate.py --strict
  python gravity-plugin/scripts/validate.py --workspace workspace-template --strict
  python gravity-plugin/scripts/test_unit.py
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour Gravity Architect
Fournir à l'utilisateur : la taille en octets de `AGENTS.md`, le hash du commit éventuel sur `dev`, et le résultat des vérifications.
