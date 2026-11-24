# Handoff — `gravity-metrics` : Alignement documentaire vers Gravity Workflow & Hub Gravity

- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-22-ecosystem-hub-and-gravity-workflow-migration.md` *(Hub `BSourichanh/gravity`)*
- **Dépendance :** exécuter **après** le Lot 3 (`2026-11-22-gravity-workflow-rename-v0.2.0.md`)
- **Date / Statut :** `2026-11-22` — `done` *(Lot 4b)*

---

## Contexte & Objectif
Suite à la séparation entre le hub écosystème **`BSourichanh/gravity`** et le harnais renommé **`BSourichanh/gravity-workflow`** (avec la commande `/gravity-workflow` remplaçant `/gravity`), la documentation et les invites de `gravity-metrics` qui mentionnent l'ancien `gravity` comme harnais doivent être alignées pour pointer vers **Gravity Workflow** (`https://github.com/BSourichanh/gravity-workflow`) et le hub **Gravity** (`https://github.com/BSourichanh/gravity`).

## Décisions figées
- Mettre à jour uniquement les références documentaires et prompts qui désignent le harnais d'agents/workflows afin de citer **Gravity Workflow** (`/gravity-workflow`, `https://github.com/BSourichanh/gravity-workflow`) et le hub **Gravity** (`https://github.com/BSourichanh/gravity`).
- Conserver strictement le périmètre actuel de collecte et d'affichage de `gravity-metrics` sans modifier le moteur de métriques ni les tarifs.
- **Note de vigilance runtime :** vérifier si la logique de fenêtre `--gravity-window` dans `gravity-metrics-plugin/metrics/` ou `hooks/` recherche littéralement `/gravity` dans les historiques de sessions : **ne pas casser** la compatibilité des captures existantes sans validation explicite ; limiter ce lot à l'alignement documentaire (`README.md`, `gravity-metrics-plugin/README.md`, `gravity-metrics-plugin/plugin.json` `suggestedPrompts` si pertinent, `CHANGELOG.md` `[Unreleased]`).

## Périmètre
- **Inclus :**
  - `README.md` : liens vers **Gravity Workflow** (`https://github.com/BSourichanh/gravity-workflow`) comme plugin compagnon harnais et le hub **Gravity** (`https://github.com/BSourichanh/gravity`), et mise à jour des exemples mentionnant `/gravity` comme harnais.
  - `gravity-metrics-plugin/README.md` : alignement équivalent (ex. référence `/gravity-workflow` / Gravity Workflow).
  - `gravity-metrics-plugin/plugin.json` : révision de `suggestedPrompts` si pertinent (sans modifier `name`, `displayName`, `homepage` ou `repository` de `gravity-metrics`).
  - `CHANGELOG.md` : ajout sous `[Unreleased]` en cohérence avec la doc modifiée.
- **Exclu :**
  - Tarifs **Gemini 4** (`pricing_catalog.json`).
  - Corrélation `.agents/gravity-workflow/profile.json` dans les métriques.
  - Refonte du code Python de collecte (`metrics/`, `hooks/`, `mcp/`).

## Fichiers probables
- `README.md` — *mise à jour des liens et mentions du harnais vers Gravity Workflow et du hub Gravity*
- `gravity-metrics-plugin/README.md` — *alignement des mentions Gravity -> Gravity Workflow*
- `gravity-metrics-plugin/plugin.json` — *ajustement optionnel de `suggestedPrompts` si pertinent*
- `CHANGELOG.md` — *entrée `[Unreleased]` synchronisée*

## Invariants à respecter (`../gravity-metrics/AGENTS.md`)
- Branche `dev` obligatoire pour tout développement (jamais de commit/push direct sur `main`) ; *Conventional Commits*, SemVer synchronisé `gravity-metrics-plugin/plugin.json` + `CHANGELOG.md`.
- **Documentation synchronisée :** mettre à jour `README.md`, `gravity-metrics-plugin/README.md` et `CHANGELOG.md` dans le même lot.
- **Stockage 100 % centralisé :** zéro fichier de métriques dans les workspaces cibles.
- **Périmètre strict Métriques :** aucun terme hors périmètre ni jargon interdit.
- **100 % bibliothèque standard Python 3** ; conserver `"python3"` dans `hooks.json` et `mcp_config.json`.
- **CLI strictement non-interactif :** ne jamais lancer `scripts/cli.py add` sans `<UUID>` ni `--latest`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] Toutes les mentions documentaires de l'ancien harnais `gravity` pointent vers **Gravity Workflow** (`https://github.com/BSourichanh/gravity-workflow`) et distinguent clairement le hub **Gravity** (`https://github.com/BSourichanh/gravity`).
- [ ] Aucun changement hors périmètre (pas de tarifs Gemini 4, pas de corrélation `profile.json`).
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python gravity-metrics-plugin/scripts/validate.py --strict
  agy plugin validate ./gravity-metrics-plugin
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Transmission & Retour attendu (`gravity` + `gravity-architect`)
- **Transmission possible via `/gravity-bridge` :** après feu vert humain unique avant tout `dispatch=true` (et après clôture du Lot 3).
- **Retour attendu pour le hub `gravity/` (`BSourichanh/gravity`) et `gravity-architect` :** fournir via `reply_thread` (ou à l'utilisateur) la liste des fichiers modifiés, le hash commit sur `dev`, le résultat des 3 vérifications obligatoires et l'entrée `CHANGELOG.md` proposée.
