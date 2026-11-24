# Handoff — `gravity` : Release `v0.1.3`, fusion `dev → main` & réinstallation locale

- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev` (puis fusion vers `main` pour release)
- **Spec source :** `specs/2026-11-22-sync-version-integrity-and-release-policy.md` *(Gravity Architect)*
- **Date / Statut :** `2026-11-22` — `done` *(livré en `v0.1.3` / `1b4222d` sur `main` & `dev`, installé et réactivé)*

---

## Contexte & Objectif
Le dépôt `gravity` cumule plusieurs décalages de version et de branches à résorber :
- `main` est resté bloqué en **`v0.1.0`** (`eb0e4eb`), alors que `v0.1.1` (`b23208d`) et `v0.1.2` (`566cd1c`) ont été tagués uniquement sur `dev` ;
- `dev` (`fb142ba`) contient **2 commits post-`v0.1.2`** (`## [Unreleased]` : alignement 3 sections de `AGENTS.md` + allowlist AST fail-closed pour `python -c` dans `safety_policy.py`) alors que `gravity-plugin/plugin.json` indique encore `0.1.2`.

Selon la règle actée dans l'écosystème Gravity (**tout tag release `vX.Y.Z` doit être posé sur `main` après fusion de `dev → main`**), l'objectif est de sortir proprement **`v0.1.3`**, aligner `main` et `dev` sur ce tag, et réinstaller le plugin local en `0.1.3`.

## Décisions figées
1. **Préparation de la release `v0.1.3` sur `dev` :**
   - Mettre à jour `gravity-plugin/plugin.json` : `"version": "0.1.2"` → `"0.1.3"`.
   - Dans `CHANGELOG.md`, transformer `## [Unreleased]` en `## [0.1.3] - 2026-11-22` (conserver toutes les entrées existantes sans les altérer).
   - Contrôler si `README.md`, `gravity-plugin/README.md` ou `docs/` mentionnent une version fixe devant être alignée sur `0.1.3`, et mettre à jour dans le même lot si nécessaire (sans employer le terme proscrit `Module XX`).
   - Committer sur `dev` au format *Conventional Commits* (ex. `chore(release): prepare Gravity v0.1.3`).
2. **Synchronisation `dev → main` et tag sur `main` (chef d'orchestre uniquement) :**
   - Après passage complet des 4 vérifications obligatoires sur `dev`, fusionner `dev` vers `main` (`git checkout main; git merge --ff-only dev`, ou merge propre si nécessaire), poser le tag annoté **`v0.1.3`** sur `main` (`git tag -a v0.1.3 -m "Release Gravity v0.1.3"`), puis revenir sur `dev`.
   - Vérifier que `main`, `dev` et le tag `v0.1.3` pointent exactement sur le même commit.
3. **Réinstallation locale & push distant :**
   - Lancer `python install.py` depuis la racine de `gravity` pour aligner `~/.gemini/config/plugins/gravity/` sur `0.1.3`.
   - **Ne pas exécuter `git push` automatiquement** sauf demande explicite de l'utilisateur ; rappeler aussi à l'utilisateur s'il souhaite réactiver `gravity` dans Antigravity (`~/.gemini/config/config.json` indique actuellement `"enabled": false`).

## Périmètre
- **Inclus :** bump `0.1.3` (`gravity-plugin/plugin.json`, `CHANGELOG.md`, docs éventuelles mentionnant une version figée), commit release sur `dev`, fusion `dev → main`, tag annoté `v0.1.3` sur `main`, `python install.py`.
- **Exclu :** aucune modification fonctionnelle du code des hooks, skills, agents ou `workspace-template/` ; aucun `git push` sans demande explicite.

## Fichiers probables
- `gravity-plugin/plugin.json` — *bump `"version"` vers `"0.1.3"`*
- `CHANGELOG.md` — *passage `## [Unreleased]` → `## [0.1.3] - 2026-11-22`*
- `README.md` / `docs/` — *vérification et alignement éventuel de mentions de version*

## Invariants à respecter
- Branche **`dev`** obligatoire pour tout développement ; fusion vers `main` uniquement pour la release.
- Conventions Git & versioning exécutées par le **chef d'orchestre uniquement** (jamais par `planner`, `builder`, `reviewer` ni workers `swarm`).
- **100 % bibliothèque standard Python 3** ; `"python3"` conservé dans `gravity-plugin/hooks.json` et `gravity-plugin/sidecars/live-widget/sidecar.json` du dépôt source (adaptation Windows via `install.py` sur la copie installée uniquement).
- Zéro `Module XX` dans `gravity-plugin/skills/` ni dans `docs/` ; documentation vivante maintue à jour dans le même lot.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `gravity-plugin/plugin.json` (`0.1.3`), `CHANGELOG.md` (`## [0.1.3] - 2026-11-22`) et la copie installée (`~/.gemini/config/plugins/gravity/plugin.json`) sont tous en `0.1.3`.
- [ ] `git log --oneline --decorate -n 5 main dev` montre `dev` et `main` alignés sur le commit portant le tag `v0.1.3`.
- [ ] Les 4 commandes obligatoires passent avec 0 erreur avant et après merge :
  ```powershell
  python gravity-plugin/scripts/validate.py --strict
  python gravity-plugin/scripts/validate.py --workspace workspace-template --strict
  python gravity-plugin/scripts/test_unit.py
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour Gravity Architect
Fournir à l'utilisateur : le hash du commit `v0.1.3` partagé par `main` et `dev`, la sortie des 4 vérifications + `install.py`, l'état du `git push` (fait sur demande ou en attente) et le récapitulatif de l'entrée `CHANGELOG.md`.
