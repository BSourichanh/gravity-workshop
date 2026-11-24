# Handoff — `gravity-architect` : Mode public opt-in, actualisation écosystème et nettoyage `gravity_projects/`

- **Dépôt cible :** `gravity-architect` (`../gravity-architect`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-22-ecosystem-hub-and-gravity-workflow-migration.md` *(Hub `BSourichanh/gravity`)*
- **Date / Statut :** `2026-11-22` — `done` *(Lot 4a)*

---

## Contexte & Objectif
Le hub public `BSourichanh/gravity` (`../gravity`) remplace l'ancien atelier local non suivi `gravity-architect/gravity_projects/` et devient un dépôt public versionné sur GitHub. Aujourd'hui, `sync_tracking.py` expose dans `ECOSYSTEM.md` (bloc `ecosystem-meta`) et dans les alertes hygiène (`ecosystem-hygiene`) tous les plugins installés sur le poste de l'utilisateur ainsi que d'éventuels dossiers orphelins locaux hors écosystème suivi, et peut consigner des chemins locaux sensibles dans les snapshots. Il faut doter `gravity-architect` d'un **mode public / confidentialité opt-in** propre, actualiser les références documentaires à l'écosystème (`gravity-workflow`, `gravity-metrics`, `gravity-bridge`, hub `gravity`), et nettoyer localement (hors Git) l'ancien dossier `gravity_projects/` désormais migré.

## Décisions figées
- **Configuration opt-in dans `projects.json` :** ajouter un réglage explicite de confidentialité / mode public (ex. bloc `"privacy"` ou `"public_mode": true` dans `projects.json` et schéma/template associé, désactivé par défaut pour préserver la rétrocompatibilité des ateliers privés).
- **Effets du mode public dans `scripts/sync_tracking.py` :**
  1. **Filtrage de `ECOSYSTEM.md` (`ecosystem-meta`) :** n'afficher dans la liste des plugins installés que les plugins correspondant aux projets suivis dans `projects.json` (masquer tout plugin tiers personnel ou hors périmètre suivi).
  2. **Suppression des alertes sur plugins locaux non suivis (`ecosystem-hygiene`) :** ne plus émettre d'alerte `orphan_plugin_dirs` pour des dossiers locaux tiers hors périmètre suivi lorsque le mode public est actif.
  3. **Masquage des chemins absolus machine :** s'assurer qu'aucun chemin absolu machine (`home`, `agy_path`, `plugins_dir`, `install_path`, chemins absolus de dépôts) n'est injecté dans les rendus Markdown générés (`ECOSYSTEM.md`, `tracking/projects/*.md`, et `ecosystem_snapshot.md` / `delta.md` en mode public).
- **Actualisation des références écosystème :** mettre à jour les mentions de `gravity` vers **Gravity Workflow** (`gravity-workflow`) et le hub **Gravity** (`BSourichanh/gravity`), ainsi que la référence aux compagnons **Gravity Metrics** et **Gravity Bridge** dans `README.md`, `gravity-architect-plugin/README.md` et `CHANGELOG.md`.
- **Nettoyage local hors Git :** une fois la migration vers `../gravity/` confirmée, supprimer localement l'ancien répertoire non suivi `gravity-architect/gravity_projects/` (aucun fichier suivi par Git ne doit être touché par ce nettoyage).

## Périmètre
- **Inclus :**
  - Évolution `projects.json` (opt-in) + `gravity-architect-plugin/scripts/sync_tracking.py` (+ `templates/projects.json` si pertinent en gardant la rétrocompatibilité).
  - Tests unitaires dédiés dans `tests/` (couvrant mode public activé vs désactivé : filtrage plugins suivis, suppression alertes dossiers tiers orphelins, masquage des chemins absolus machine).
  - Mise à jour synchronisée de `README.md`, `gravity-architect-plugin/README.md` et `CHANGELOG.md`.
  - Suppression locale hors Git de `gravity_projects/`.
- **Exclu :**
  - Modification des dépôts suivis (`gravity-workflow`, `gravity-metrics`, `gravity-bridge`, `gravity`).
  - Ajout de dépendances externes (100 % Python 3 stdlib obligatoire).

## Fichiers probables
- `gravity-architect-plugin/scripts/sync_tracking.py` — *lecture option `public_mode` / `privacy`, filtrage `installed_plugins` et `orphan_plugin_dirs`, rédaction/masquage des chemins absolus*
- `gravity-architect-plugin/templates/projects.json` — *documentation/exemple optionnel rétrocompatible*
- `tests/test_sync_tracking.py` *(ou suite de tests existante dans `tests/`)* — *tests mode public / confidentialité*
- `README.md`, `gravity-architect-plugin/README.md`, `CHANGELOG.md` — *doc mode public + références `gravity-workflow` / `gravity-bridge` / hub `gravity`*
- `gravity_projects/` *(local non suivi)* — *suppression locale après vérification de la migration*

## Invariants à respecter (`../gravity-architect/AGENTS.md`)
- Branche `dev` obligatoire pour tout développement (jamais de commit/push direct sur `main`) ; *Conventional Commits*, SemVer synchronisé dans `gravity-architect-plugin/plugin.json` + `CHANGELOG.md`.
- **Séparation plugin / données :** aucun atelier privé ni fichier utilisateur suivi par Git dans ce dépôt.
- **Documentation synchronisée :** mettre à jour `README.md`, `gravity-architect-plugin/README.md` et `CHANGELOG.md` dans le même lot.
- **100 % bibliothèque standard Python 3** dans `gravity-architect-plugin/`, `install.py` et `tests/` (UTF-8, zéro `shell=True`).
- **Générique & sans fuite :** zéro chemin personnel ni plugin tiers codé en dur dans `gravity-architect-plugin/` (`plugin.json` limité aux champs officiels).

## Critères d'acceptation & Vérifications obligatoires
- [ ] Mode public opt-in opérationnel, rétrocompatible quand absent/désactivé, et couvert par des tests `unittest`.
- [ ] Aucune mention de plugin tiers personnel ni chemin absolu machine dans le code, les tests ou la doc.
- [ ] Documentation synchronisée (`README.md`, `gravity-architect-plugin/README.md`, `CHANGELOG.md`).
- [ ] Ancien dossier local `gravity_projects/` supprimé proprement hors Git.
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python gravity-architect-plugin/scripts/validate.py --strict
  agy plugin validate ./gravity-architect-plugin
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Transmission & Retour attendu (`gravity` + `gravity-architect`)
- **Transmission possible via `/gravity-bridge` :** après feu vert humain unique avant tout `dispatch=true`.
- **Retour attendu pour le hub `gravity/` (`BSourichanh/gravity`) et `gravity-architect` :** fournir via `reply_thread` (ou à l'utilisateur) les clés de configuration exactes retenues pour `projects.json` (afin de les activer dans `../gravity/projects.json`), la liste des fichiers modifiés, le hash commit sur `dev`, le résultat des 3 vérifications obligatoires et l'entrée `CHANGELOG.md` proposée.
