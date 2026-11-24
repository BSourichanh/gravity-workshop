# Handoff — `gravity-bridge` : Finalisation `v0.1.0`, nettoyage spec racine et préparation release

- **Dépôt cible :** `gravity-bridge` (`../gravity-bridge`)
- **Branche attendue :** `dev` *(puis release `v0.1.0` sur `main` sur accord utilisateur)*
- **Spec source :** `specs/2026-11-22-ecosystem-hub-and-gravity-workflow-migration.md` & `specs/2026-11-22-gravity-bridge-sidecars-v0.1.0.md` *(Hub `BSourichanh/gravity`)*
- **Date / Statut :** `2026-11-22` — `done` *(Lot 2)*

---

## Contexte & Objectif
La spécification d'architecture `gravity-bridge` a été centralisée dans le hub public `../gravity/specs/2026-11-22-gravity-bridge-sidecars-v0.1.0.md`. Sur le dépôt produit `../gravity-bridge` (branche `dev`), le WIP Sidecars / `agentapi` (`core/sidecar_manager.py`, `scripts/sidecar_relay.py` et fichiers associés) doit être finalisé, validé et commité, puis `gravity-bridge-spec.md` doit être retiré de la racine du dépôt produit avant réinstallation locale et préparation de la release `v0.1.0` sur `main`.

## Décisions figées
- Conserver l'architecture Sidecars Antigravity App + `agentapi` (`new-conversation` / `send-message`) avec projets sidecar dédiés `<nom> (Bridge)` et zéro CLI `agy`.
- Supprimer `gravity-bridge-spec.md` de la racine de `gravity-bridge/` (la source officielle archivée vit désormais dans `../gravity/specs/2026-11-22-gravity-bridge-sidecars-v0.1.0.md`) et nettoyer toute référence cassée éventuelle.
- Maintenir le numéro SemVer `0.1.0` synchronisé entre `gravity-bridge-plugin/plugin.json` et `CHANGELOG.md`.
- Ne fusionner vers `main` et créer le tag annoté `v0.1.0` qu'après validation complète et accord explicite de l'utilisateur.

## Périmètre
- **Inclus :**
  - Audit, finalisation et commit sur `dev` du WIP autour de `gravity-bridge-plugin/core/sidecar_manager.py`, `gravity-bridge-plugin/scripts/sidecar_relay.py` et leurs tests.
  - Suppression de `gravity-bridge-spec.md` à la racine du dépôt et nettoyage de toute référence cassée dans `README.md`, `gravity-bridge-plugin/README.md`, `AGENTS.md`, `CHANGELOG.md` ou `tests/`.
  - Exécution de la suite de validation obligatoire, réinstallation locale via `python install.py --force`, et préparation du merge `dev` -> `main` + tag annoté `v0.1.0` (sur accord utilisateur).
- **Exclu :**
  - Panneau visuel MCP App (`v0.2.0`), hooks permanents, ou modification d'autres dépôts.

## Fichiers probables
- `gravity-bridge-spec.md` — *suppression du fichier racine désormais archivé dans `../gravity/specs/`*
- `gravity-bridge-plugin/core/sidecar_manager.py` — *finalisation WIP si nécessaire*
- `gravity-bridge-plugin/scripts/sidecar_relay.py` — *finalisation WIP si nécessaire*
- `tests/test_sidecar_manager.py`, `tests/test_sidecar_relay.py` — *couverture complète et isolée*
- `README.md`, `gravity-bridge-plugin/README.md`, `CHANGELOG.md` — *nettoyage de références éventuelles et synchronisation `0.1.0`*

## Invariants à respecter (`../gravity-bridge/AGENTS.md`)
- Tout développement a lieu sur `dev` ; jamais directement sur `main` (release `v0.1.0` + tag annoté uniquement sur accord utilisateur, *Conventional Commits*, SemVer synchronisé `gravity-bridge-plugin/plugin.json` / `CHANGELOG.md`).
- **100 % bibliothèque standard Python 3** (compatible Python 3.10+) dans `gravity-bridge-plugin/`, `install.py` et `tests/`.
- **Zéro hook permanent** (`hooks.json` interdit).
- **Zéro pollution des dépôts cibles :** tout stockage vit dans `$GRAVITY_BRIDGE_HOME` (`~/.gemini/gravity-bridge/`).
- **Portabilité Windows / POSIX :** conserver `"command": "python3"` dans `gravity-bridge-plugin/mcp_config.json` côté dépôt.
- **Isolation des tests :** `TemporaryDirectory` / `$GRAVITY_BRIDGE_HOME` temporaire sans toucher `~/.gemini/`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `gravity-bridge-spec.md` supprimé de la racine de `gravity-bridge` et aucune référence cassée restante.
- [ ] WIP finalisé et commité proprement sur `dev`.
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python gravity-bridge-plugin/scripts/validate.py --strict
  agy plugin validate ./gravity-bridge-plugin
  python -m unittest discover -s tests -p "test_*.py" -v
  ```
- [ ] Réinstallation locale validée :
  ```powershell
  python install.py --force
  ```
- [ ] Release `v0.1.0` sur `main` (merge + tag annoté `v0.1.0`) préparée et exécutée uniquement après accord utilisateur.

## Transmission & Retour attendu (`gravity` + `gravity-architect`)
- **Transmission possible via `/gravity-bridge` :** après feu vert humain unique avant tout `dispatch=true`.
- **Retour attendu pour le hub `gravity/` (`BSourichanh/gravity`) et `gravity-architect` :** fournir via `reply_thread` (ou à l'utilisateur) la liste des fichiers modifiés/supprimés, les hashes commits sur `dev` (et `main` / tag `v0.1.0` si validés), le résultat exact des vérifications obligatoires et de `install.py --force`, ainsi que la confirmation de propreté du dépôt.
