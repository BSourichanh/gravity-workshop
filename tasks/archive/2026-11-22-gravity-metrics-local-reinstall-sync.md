# Handoff — `gravity-metrics` : Réinstallation locale `v0.1.2` & purge reliquat HTML

- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev` (alignée avec `main` sur `v0.1.2` / `9d7c7ee`)
- **Spec source :** `specs/2026-11-22-sync-version-integrity-and-release-policy.md` *(Gravity Architect)*
- **Date / Statut :** `2026-11-22` — `done` *(réinstallé en `0.1.2` aligné)*

---

## Contexte & Objectif
Le dépôt source `gravity-metrics` est déjà propre, testé et aligné en **`v0.1.2`** (`9d7c7ee` sur `dev` et `main`), avec `gravity-metrics-plugin/plugin.json`, `CHANGELOG.md` et `AGENTS.md` à jour.
En revanche, la copie installée sur la machine (`~/.gemini/config/plugins/gravity-metrics/`) date du `2026-11-21 22:23` (ancienne build **`0.2.0`** antérieure au renumérotage `0.1.1`/`0.1.2`), avec des écarts de code sur `plugin.json`, `mcp/server.py` (`SERVER_VERSION = "0.2.0"`), `mcp/widget_html.py` (`appInfo.version = "0.2.0"`) et `README.md`, ainsi qu'un fichier obsolète `~/.gemini/gravity-metrics/dashboard.html` datant d'avant la suppression des exports HTML statiques.

L'objectif est de **réinstaller proprement la copie locale depuis le dépôt `v0.1.2`** sans modifier le code source du dépôt.

## Décisions figées
1. **Aucune modification de code ni nouvelle release dans le dépôt `gravity-metrics` :** `plugin.json`, `mcp/server.py`, `mcp/widget_html.py`, `CHANGELOG.md` et `AGENTS.md` restent inchangés en `0.1.2`.
2. **Réinstallation locale via `install.py` :**
   - Exécuter `python install.py` depuis la racine de `gravity-metrics` afin de déployer la `0.1.2` dans `~/.gemini/config/plugins/gravity-metrics/` (avec adaptation Windows sur la copie installée uniquement).
3. **Purge du reliquat statique HTML :**
   - Vérifier et supprimer `~/.gemini/gravity-metrics/dashboard.html` s'il est encore présent (en veillant à ne toucher ni `data/history.jsonl`, ni `METRICS.md`, ni `reports/`).
4. **Contrôle des versions installées :**
   - Vérifier que `plugin.json`, `mcp/server.py` (`SERVER_VERSION`) et `mcp/widget_html.py` (`appInfo.version`) dans `~/.gemini/config/plugins/gravity-metrics/` portent tous **`0.1.2`**.

## Périmètre
- **Inclus :** exécution de `python install.py`, suppression de `~/.gemini/gravity-metrics/dashboard.html`, vérifications obligatoires du dépôt et contrôle des versions déployées.
- **Exclu :** toute édition de fichier dans `../gravity-metrics`, tout commit, tag ou `git push` (le dépôt source est déjà propre en `v0.1.2`).

## Fichiers probables
- Aucun fichier modifié dans le dépôt Git `gravity-metrics` (`git status` reste propre).
- Côté déploiement local uniquement : `~/.gemini/config/plugins/gravity-metrics/*` (réinstallé) et `~/.gemini/gravity-metrics/dashboard.html` (supprimé).

## Invariants à respecter
- Ne modifier ni `gravity-metrics-plugin/plugin.json` (9 champs officiels stricts), ni `"python3"` dans `gravity-metrics-plugin/hooks.json` et `mcp_config.json` du dépôt source.
- Stockage **100 % centralisé** dans `~/.gemini/gravity-metrics/` ; zéro fichier `.html` statique généré sur disque ; zéro fichier créé dans le workspace.
- CLI strictement non-interactif (ne pas appeler `cli.py add` sans `<UUID>` ni `--latest`).

## Critères d'acceptation & Vérifications obligatoires
- [ ] `~/.gemini/config/plugins/gravity-metrics/plugin.json` indique `"version": "0.1.2"` (idem `SERVER_VERSION` et `appInfo.version`).
- [ ] `~/.gemini/gravity-metrics/dashboard.html` est absent ; `data/history.jsonl` et `METRICS.md` sont intacts.
- [ ] `git status --porcelain` dans `gravity-metrics` reste vide (`0` fichier modifié).
- [ ] Les 3 vérifications obligatoires passent avec 0 erreur :
  ```powershell
  python gravity-metrics-plugin/scripts/validate.py --strict
  agy plugin validate ./gravity-metrics-plugin
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour Gravity Architect
Fournir à l'utilisateur : confirmation de la version installée (`0.1.2`), confirmation de suppression de `dashboard.html`, et résultat des 3 vérifications obligatoires.
