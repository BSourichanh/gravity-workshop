# Standard des dépôts Gravity & Modèle 3 Couches (Hot / Warm / Cold)

Ce document définit le standard structurel uniforme applicable aux 4 plugins de l'écosystème Gravity (`gravity`, `gravity-architect`, `gravity-workflow`, `gravity-metrics`) pilotés depuis l'atelier **`BSourichanh/gravity-workshop`** (`gravity-workshop`), ainsi que les budgets de taille du modèle **Hot / Warm / Cold**.

---

## 1. Socle obligatoire universel d'un dépôt plugin Gravity

Tout dépôt produit suivi doit respecter ces invariants structurels et de format :

1. **Manifeste `plugin/plugin.json` (9 champs officiels Antigravity) :**
   - Champs requis : `name`, `displayName`, `version`, `description` (`<= 160` caractères), `logo` (SVG carré `1:1`), `suggestedPrompts` (exactement `3` chaînes non vides), `author`, `homepage`, `repository` *(champ `disabled` optionnel)*.
   - *Note compatibilité :* ne pas exiger de clés hors liste officielle (`$schema`, `license`, `keywords`) dans les validateurs stricts des plugins compagnons.
2. **`AGENTS.md` canonique (`<= 2 500` octets, 3 sections) :**
   - `## Périmètre & Architecture` — rôle du plugin, composants clés et frontières strictes (zéro duplication d'un autre dépôt).
   - `## Invariants` — branche `dev`, Git & versioning réservés au chef d'orchestre uniquement (jamais aux sous-agents/`swarm`), 100 % Python 3 stdlib, portabilité `"python3"`, règles de stockage/sécurité propres au plugin.
   - `## Vérifications obligatoires` — commandes exactes (`validate.py --strict`, `agy plugin validate`, `unittest`).
3. **Séparation atelier / dépôts produits & hygiène publique :**
   - Aucun document de pilotage multi-projets, aucune feuille de route écosystème ni spécification interne ne doit résider dans un dépôt produit ; toute conception transversale vit dans **`BSourichanh/gravity-workshop`** (`specs/`, `tasks/`).
   - Dans l'atelier `gravity-workshop/`, les chemins inter-projets sont **100 % relatifs** (`../<projet>`) et `tracking/snapshots/` reste strictement gitignoré (aucun chemin absolu machine, aucun plugin tiers personnel ni secret versionné).
4. **Cycle Git, versions & documentation :**
   - Branche de développement **`dev`** obligatoire ; lors de chaque release, **`dev` est fusionnée vers `main` et tout tag annoté `vX.Y.Z` doit être posé sur `main`** (aucun tag release orphelin sur `dev`).
   - `CHANGELOG.md` au format *Keep a Changelog* (`## [X.Y.Z] - YYYY-MM-DD`).
   - `README.md` racine à jour et aligné avec `plugin/README.md`.
5. **Outillage & portabilité :**
   - **100 % bibliothèque standard Python 3.10+** dans `plugin/`, `scripts/`, `install.py` et `tests/`.
   - `"python3"` conservé dans les manifests source (`hooks.json`, `mcp_config.json`) ; adaptation Windows uniquement sur copie installée via `install.py`.
   - `install.py` cross-platform (avec `--uninstall` intégré ou `uninstall.py`).
   - `plugin/scripts/validate.py` supportant `--strict`, plus suite `tests/` (`unittest`).
   - `.gitattributes` (fins de ligne `eol=lf`) et `.gitignore`.
6. **Architecture pragmatique (Hexagonal / DDD proportionné) :**
   - Isoler explicitement domaine, ports (`SPI`, contrats JSON) et adapteurs (`CLI`, `MCP`, hooks, stockage `$GRAVITY_HOME`) lorsque la richesse métier ou plusieurs adapteurs I/O le justifient.
   - **S'abstenir sur les scripts simples (KISS/YAGNI) :** aucune abstraction ni hiérarchie d'interfaces spéculative sur les utilitaires linéaires ou wrappers minces.

---

## 2. Modules optionnels (selon taille et rôle du plugin)

| Module | Quand l'activer | Exemple |
|---|---|---|
| `docs/` | Projet > 15 fichiers source ou 3+ sous-systèmes | `gravity-workflow` (fiches modulaires) |
| `uninstall.py` | Nettoyage d'artefacts hors dossier plugin (registres, workspaces) | `gravity-workflow` |
| `workspace-template/` | Plugin déployant un socle dans les projets cibles | `gravity-workflow` |

---

## 3. Architecture 3 Couches (Hot / Warm / Cold) & Budgets tokens

Pour limiter le coût en tokens à chaque session, les fichiers de l'atelier **`gravity-workshop`** sont strictement partitionnés :

| Couche | Fichiers | Budget maximal | Rôle |
|---|---|---|---|
| **Hot** | `AGENTS.md` | **≤ 2 500 octets** | Charte et règles de conception (sans dupliquer les invariants par projet) |
| **Hot** | `ECOSYSTEM.md` | **≤ 6 000 octets** | Tableau de bord synthétique + alertes + pistes actives |
| **Hot** | `tracking/projects/<id>.md` | **≤ 3 500 octets** | État actuel + dernière release uniquement + invariants source unique |
| **Hot** | `tracking/antigravity/IMPACT.md` | **≤ 6 000 octets** | Synthèse des nouveautés Antigravity impactant Gravity |
| **Hot** | `specs/*.md`, `tasks/*.md` | Concis | Sujets et briefs en cours |
| **Warm** | `docs/**/*.md` *(hors `docs/conception/`)* | **≤ 4 000 octets** / fiche | Index, architecture, contrats `SPI`, workflows et symboles (à la demande) |
| **Cold** | `audits/`, `archives/`, `specs/archive/`, `tasks/archive/`, `tracking/antigravity/releases/` | Non borné | Historique complet, audits et archives brutes (jamais chargés sans besoin explicite) |
