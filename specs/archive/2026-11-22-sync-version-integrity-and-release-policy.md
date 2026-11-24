# Intégrité des versions, audit d'installation & sync v4 sans perte

- **Date :** 2026-11-22
- **Statut :** `validated`
- **Projets impactés :** `gravity-architect`, `gravity`, `gravity-metrics`
- **Compatibilité Antigravity :** App `v2.34.0+` / CLI `agy v1.5+`
- **Handoffs :** [`2026-11-22-gravity-release-v0.1.3-and-main-sync.md`](../../handoffs/archive/2026-11-22-gravity-release-v0.1.3-and-main-sync.md) · [`2026-11-22-gravity-metrics-local-reinstall-sync.md`](../../handoffs/archive/2026-11-22-gravity-metrics-local-reinstall-sync.md)

---

## 1. Problème & Critères de succès
Un audit approfondi a mis en évidence **deux catégories de dérives** :
1. **Dérives réelles dans les dépôts et sur la machine locale :**
   - `gravity` : `main` bloqué en `v0.1.0` (`eb0e4eb`), tags `v0.1.1`/`v0.1.2` posés uniquement sur `dev`, `dev` à +2 commits `[Unreleased]` (`fb142ba`) avec manifeste toujours à `0.1.2`, copie installée alignée sur le code `dev` non tagué mais marquée `0.1.2 (aligné)` et désactivée (`"enabled": false`) dans `~/.gemini/config/config.json`.
   - `gravity-metrics` : dépôt propre en `v0.1.2` (`9d7c7ee` sur `dev` et `main`), mais copie locale installée restée sur une ancienne build `0.2.0` (`2026-11-21 22:23`, 4 fichiers divergents) avec reliquat `~/.gemini/gravity-metrics/dashboard.html`.
   - Local : `agy` `1.1.23` avec `.new` en attente et dossier orphelin `~/.gemini/config/plugins/<third-party-plugin>/` sans `plugin.json`.
2. **Six défauts dans `scripts/sync_tracking.py` v3 :**
   - Confusion release stable (`main`) vs `dev` / `HEAD` et absence d'alerte sur tags absents de `main`, commits post-tag ou divergence `manifest(main)`/`manifest(dev)`.
   - `extract_latest_changelog_section()` masquait la dernière release dès qu'une section `## [Unreleased]` existait.
   - `install_drift` ne comparait que le champ `"version"` de `plugin.json`, listait les dossiers sans manifeste comme `@?`, et ignorait `"enabled"` dans `config.json`.
   - Perte silencieuse de `EDITORIAL_UPDATE_REQUIRED` après écrasement immédiat d'`ecosystem_snapshot.json`.
   - Churn Git timestamp-only (`synced_at`) sur `summary.json`, `ecosystem_snapshot.*` et `delta.*`.
   - Lecture `plugin.json`/`git log` liée au checkout courant au lieu d'inspecter explicitement `main` et `dev`.

**Critères de succès :**
- Règle stricte actée : toute release `vX.Y.Z` fusionne `dev → main` et pose le tag annoté sur `main`.
- Tableau `ECOSYSTEM.md` à colonnes séparées (`Release (main)` | `Branche dev` | `Installé local`) sous budget Hot (`≤ 6 000 o`, fiches projet `≤ 3 500 o`).
- `sync_tracking.py` v4 (`schema_version: 4`) 100 % stdlib, zéro churn sans changement réel, état éditorial persistant (`editorial_state.json`) avec auto-acquittement sur édition de prose ou `--ack-editorial`.

## 2. Capacités natives Antigravity vérifiées
- `~/.gemini/config/config.json` expose déjà nativement l'état `plugins.<id>.enabled` et `installedFrom`.
- `plugin.json` reste la source de vérité des manifests installés, complété par `install.py` côté Windows pour adapter `"python3"` dans `hooks.json`, `mcp_config.json` et `sidecar.json` (fichiers exclus de la comparaison de hash binaire entre dépôt et copie installée).

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Durcissement complet v4 + release `v0.1.3` (`gravity`) + réinstall (`gravity-metrics`)** | Vérité stricte `main`/`dev`/installé, zéro perte éditoriale, zéro churn Git, résorbe toute dette sur `gravity` | Ajoute ~250 lignes stdlib dans `sync_tracking.py` et un fichier `editorial_state.json` | **Retenue** |
| B — Durcissement léger (sans hash contenu ni `editorial_state.json`) | Changement minimal du script | Laisse passer des dérives silencieuses à version égale et perd l'état éditorial après coupure | Rejetée |
| C — Autoriser des tags release sur `dev` sans fusion `main` | Moins de merges `main` | Ambiguïté permanente sur la notion de release stable | Rejetée |

## 4. Architecture retenue
1. **Politique de release ([`templates/repo-standard.md`](../../templates/repo-standard.md)) :** `dev` obligatoire, fusion `dev → main` et tag annoté `vX.Y.Z` obligatoirement sur `main` à chaque release.
2. **Collecte `sync_tracking.py` v4 (`projects.json` `schema_version: 4`) :**
   - **Git branch-aware :** `main_latest_tag`, `latest_tag_on_main`, `commits_since_latest_tag`, `main_plugin_version` / `dev_plugin_version` via `git show <ref>:<manifest_rel>`, `git log` sur `dev`.
   - **Parsing `CHANGELOG.md` :** extraction distincte de `[Unreleased]` (`has_unreleased`, `unreleased_has_content`) et de la dernière version releasée (`latest_released_changelog_version`, `latest_released_changelog_date`).
   - **Audit installation locale :** filtrage des dossiers sans `plugin.json` vers `orphan_plugin_dirs`, lecture de `enabled` dans `config.json`, et `compare_plugin_dirs()` comparant le contenu complet du plugin (hors `hooks.json`, `mcp_config.json`, `sidecar.json` et caches `__pycache__`/`.pyc`, fins de ligne LF normalisées).
   - **Persistance éditoriale & zéro churn :** `tracking/snapshots/editorial_state.json` mémorise la dernière baseline acquittée et `pending_editorial` (auto-acquitté dès que le SHA-256 de la prose hors `AUTO` change, ou via `--ack-editorial`). Si le snapshot normalisé hors `synced_at` est inchangé, `synced_at` est conservé et `_write_json_if_changed()` / `_write_md_if_changed()` s'abstiennent d'écrire.
3. **Tableau `ECOSYSTEM.md` & fiches projet :** séparation en 6 colonnes (`Projet | Release (main) | Branche dev | Installé local | WIP | Fiche`).

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`templates/repo-standard.md`](../../templates/repo-standard.md), [`tracking/projects/gravity.md`](../../tracking/projects/gravity.md) et [`tracking/projects/gravity-metrics.md`](../../tracking/projects/gravity-metrics.md).
- Lecture seule stricte sur `../gravity` et `../gravity-metrics` ; budgets Hot respectés (`ECOSYSTEM.md ≤ 6 000 o`, fiches `≤ 3 500 o`).

## 6. Découpage en handoffs & Checklist machine locale
1. [`2026-11-22-gravity-release-v0.1.3-and-main-sync.md`](../../handoffs/archive/2026-11-22-gravity-release-v0.1.3-and-main-sync.md) — *Clôturer `[Unreleased]` en `v0.1.3`, fusionner `dev → main`, taguer sur `main` et réinstaller localement.*
2. [`2026-11-22-gravity-metrics-local-reinstall-sync.md`](../../handoffs/archive/2026-11-22-gravity-metrics-local-reinstall-sync.md) — *Réinstaller `v0.1.2` (`install.py`), purger `dashboard.html` et valider les versions internes.*
3. **Actions manuelles machine locale (hors agents dépôts) :** finaliser la mise à jour d'`agy` (`1.1.23 → v1.5.12`), supprimer le dossier orphelin `~/.gemini/config/plugins/<third-party-plugin>/` s'il n'est plus utilisé, et réactiver `gravity` dans Antigravity si souhaité.
