# Handoff — `gravity-workflow` : Migration complète `gravity` -> `gravity-workflow` (`v0.2.0`)

- **Dépôt cible :** `gravity-workflow` (`../gravity-workflow`)
- **Branche attendue :** `dev` *(puis release `v0.2.0` sur `main` sur accord utilisateur)*
- **Spec source :** `specs/2026-11-22-ecosystem-hub-and-gravity-workflow-migration.md` *(Hub `BSourichanh/gravity`)*
- **Date / Statut :** `2026-11-22` — `done` *(Lot 3)*

---

## Contexte & Objectif
Le nom `gravity` devient celui du dépôt hub public de l'écosystème (`BSourichanh/gravity`). Le harnais multi-agents/workflows/garde-fous doit migrer intégralement vers **`gravity-workflow` (`v0.2.0`)**, en incluant le WIP `0.1.4` déjà présent sur `dev`, en conservant tout l'historique Git et les tags `v0.1.0..v0.1.3` sur le nouveau remote `https://github.com/BSourichanh/gravity-workflow.git`.

## Décisions figées
- **Remote Git & historique :** basculer `origin` vers `https://github.com/BSourichanh/gravity-workflow.git` en conservant intégralement l'historique Git et les tags `v0.1.0..v0.1.3`. La release `v0.2.0` englobe les changements `0.1.4` déjà sur `dev`.
- **Renommage du plugin & skills :**
  - `gravity-plugin/` -> `gravity-workflow-plugin/`
  - `gravity-workflow-plugin/plugin.json` : `name: "gravity-workflow"`, `displayName: "Gravity Workflow"`, `version: "0.2.0"`, URLs `homepage` et `repository` sur `https://github.com/BSourichanh/gravity-workflow`, `suggestedPrompts` mis à jour sur `/gravity-workflow` (et `/caveman`).
  - `skills/gravity/` -> `skills/gravity-workflow/` (commande principale `/gravity-workflow`) ; le skill compagnon `/caveman` (`skills/caveman/`) est **conservé** dans `gravity-workflow`.
- **Chemins runtime, `.gitignore` & registre :**
  - `.agents/gravity/` -> `.agents/gravity-workflow/` dans `workspace-template/`, `scripts/init_workspace.py`, `hooks/`, `observability/`, `evals/`, `scripts/validators/`, `docs/` et `AGENTS.md`.
  - Ajouter `.agents/` au `.gitignore` du dépôt.
  - Registre Live Widget : `~/.gravity/live_workspaces.json` -> `~/.gemini/gravity-workflow/live_workspaces.json` (et adaptation cohérente dans `observability/state_writer.py`, `sidecars/live-widget/server.py`, `uninstall.py`, `docs/`, `tests/`).
- **Zéro shim legacy runtime + nettoyage propre à l'installation :**
  - Aucun shim de compatibilité `.agents/gravity/` ou `/gravity` dans les hooks, scripts ou moteur runtime.
  - En revanche, `install.py` et `uninstall.py` doivent détecter et nettoyer proprement l'ancien plugin installé `~/.gemini/config/plugins/gravity` (et le cas échéant `.agents/plugins/gravity` / ancien registre `~/.gravity/live_workspaces.json` ou alerter proprement selon les flags), avec un **guide de migration** clair dans `README.md` et `CHANGELOG.md`.

## Périmètre
- **Inclus :**
  - Bascule du remote `origin` (sur accord utilisateur pour les opérations remote/push).
  - Renommage complet `gravity-plugin/` -> `gravity-workflow-plugin/`, `skills/gravity/` -> `skills/gravity-workflow/`, `.agents/gravity/` -> `.agents/gravity-workflow/`, registre `~/.gemini/gravity-workflow/live_workspaces.json`, manifeste `v0.2.0`, `.gitignore`, `install.py`, `uninstall.py`, `AGENTS.md`, `README.md`, `CHANGELOG.md`, `docs/` et `tests/`.
  - Nettoyage de l'ancien plugin installé `gravity` dans `install.py`/`uninstall.py` + documentation de migration `v0.1.x` -> `v0.2.0`.
  - Exécution de toute la suite de vérifications obligatoires.
- **Exclu :**
  - Rétrocompatibilité runtime / double chemin `.agents/gravity/`.
  - Modification directe de `../gravity/projects.json` depuis ce dépôt (à signaler au retour pour mise à jour côté hub).

## Fichiers probables
- `gravity-workflow-plugin/` *(renommé depuis `gravity-plugin/`)*, dont `plugin.json`, `skills/gravity-workflow/SKILL.md`, `scripts/init_workspace.py`, `scripts/validate.py`, `scripts/validators/*.py`, `scripts/test_unit.py`, `hooks/*.py`, `observability/*.py`, `sidecars/live-widget/server.py`, `evals/*`
- `workspace-template/` — *`.agents/gravity-workflow/`, `AGENTS.md`, `.agents/rules/*.md`*
- `install.py`, `uninstall.py`, `.gitignore`, `AGENTS.md`, `README.md`, `CHANGELOG.md`, `docs/*.md`, `tests/test_*.py`

## Invariants à respecter (`../gravity-workflow/AGENTS.md`)
- Branche `dev` obligatoire pour tout développement (jamais directement sur `main`) ; conventions Git & versioning par le chef d'orchestre uniquement (*Conventional Commits*, SemVer `0.2.0` synchronisé `gravity-workflow-plugin/plugin.json` + `CHANGELOG.md`, tag annoté `v0.2.0` sur `main` lors de la release).
- **100 % bibliothèque standard Python 3** dans `gravity-workflow-plugin/`, `workspace-template/`, `install.py`, `uninstall.py` et `tests/`.
- **Documentation vivante :** mettre à jour les fiches impactées dans `docs/` dans le même lot.
- Conserver `"python3"` portable dans `hooks.json` et `sidecar.json` côté dépôt source.
- Zéro jargon interdit (`Module XX`) dans `skills/` et `docs/`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] Remote `origin` pointant vers `https://github.com/BSourichanh/gravity-workflow.git` avec historique et tags `v0.1.0..v0.1.3` préservés.
- [ ] Zéro shim legacy dans le code runtime ; détection/nettoyage propre de `~/.gemini/config/plugins/gravity` dans `install.py` / `uninstall.py` et guide de migration documenté.
- [ ] `.agents/` présent dans `.gitignore`.
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python gravity-workflow-plugin/scripts/validate.py --strict
  python gravity-workflow-plugin/scripts/validate.py --workspace workspace-template --strict
  python gravity-workflow-plugin/scripts/test_unit.py
  python -m unittest discover -s tests -p "test_*.py" -v
  agy plugin validate ./gravity-workflow-plugin
  ```

## Transmission & Retour attendu (`gravity` + `gravity-architect`)
- **Transmission possible via `/gravity-bridge` :** après feu vert humain unique avant tout `dispatch=true`.
- **Retour attendu pour le hub `gravity/` (`BSourichanh/gravity`) et `gravity-architect` :** fournir via `reply_thread` (ou à l'utilisateur) la liste des changements clés, le hash commit sur `dev` (et `main` / tag `v0.2.0` si release validée), les résultats exacts des 5 commandes de vérification et l'entrée `CHANGELOG.md` `v0.2.0`. **Action de suivi côté hub `../gravity/` :** mettre ensuite à jour `../gravity/projects.json` avec `"plugin_manifest": "gravity-workflow-plugin/plugin.json"` et `"validator_script": "gravity-workflow-plugin/scripts/validate.py"`, puis débloquer le Lot 4b (`gravity-metrics`).
