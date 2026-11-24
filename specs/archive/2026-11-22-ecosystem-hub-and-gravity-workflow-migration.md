# Hub public `BSourichanh/gravity` & Migration `gravity` -> `gravity-workflow` (`v0.2.0`)

- **Date :** 2026-11-22
- **Statut :** `validated`
- **Projets impactés :** `gravity-workflow` | `gravity-metrics` | `gravity-architect` | `gravity-bridge`
- **Compatibilité Antigravity :** App `v2.34.0+` / CLI `agy v1.5+`
- **Handoffs :**
  - [`2026-11-22-gravity-bridge-finalize-v0.1.0-and-spec-cleanup.md`](../handoffs/2026-11-22-gravity-bridge-finalize-v0.1.0-and-spec-cleanup.md) *(Lot 2)*
  - [`2026-11-22-gravity-workflow-rename-v0.2.0.md`](../handoffs/2026-11-22-gravity-workflow-rename-v0.2.0.md) *(Lot 3)*
  - [`2026-11-22-gravity-architect-public-mode-and-cleanup.md`](../handoffs/2026-11-22-gravity-architect-public-mode-and-cleanup.md) *(Lot 4a)*
  - [`2026-11-22-gravity-metrics-ecosystem-alignment.md`](../handoffs/2026-11-22-gravity-metrics-ecosystem-alignment.md) *(Lot 4b)*

---

## 1. Problème & Critères de succès

Jusqu'ici, le nom et le dépôt **`BSourichanh/gravity`** portaient exclusivement le harnais multi-agents/workflows/garde-fous (`/gravity`, `/caveman`), tandis que l'atelier de conception multi-projets (`gravity_projects/`) vivait de manière non suivie dans `gravity-architect/` et que la spécification de `gravity-bridge` résidait à la racine du dépôt produit (`gravity-bridge-spec.md`). Cette organisation créait trois frictions :

1. **Ambiguïté de marque :** `gravity` désignait à la fois l'écosystème global (4 plugins compagnons) et le plugin de workflow/harnais.
2. **Absence de vitrine & roadmap publiques unifiées :** aucun dépôt hub ne centralisait la vue d'ensemble, la roadmap, les specs et les handoffs hors des 4 dépôts produits.
3. **Risque d'exposition de données locales :** l'atelier généré par `gravity-architect` incluait par défaut dans `ECOSYSTEM.md` et `tracking/snapshots/` l'inventaire complet des plugins locaux installés sur le poste (y compris des plugins tiers personnels non suivis).

### Critères de succès mesurables
- Le nouveau dépôt Git public **`BSourichanh/gravity`** (`../gravity`) centralise vitrine, roadmap, `specs/`, `handoffs/` et suivi multi-projets Hot/Cold hors des 4 dépôts produits, avec `tracking/snapshots/` gitignoré dès l'initialisation.
- La posture **Chef de Projet** du hub est strictement **lecture seule par défaut** sur les 4 dépôts produits, avec délégation via `/gravity-bridge` (après feu vert humain unique avant tout `dispatch=true`) et collecte/archivage/veilles 100 % délégués à `gravity-architect`.
- Le harnais est renommé proprement en **`gravity-workflow` (`v0.2.0`)** sur le remote `https://github.com/BSourichanh/gravity-workflow.git` en conservant l'historique Git complet et les tags `v0.1.0..v0.1.3` (plus le WIP `0.1.4` déjà sur `dev`), sans shim legacy runtime mais avec détection/nettoyage propre de l'ancien plugin installé dans `install.py`/`uninstall.py`.
- `gravity-architect` dispose d'un mode public / confidentialité opt-in empêchant toute fuite de plugins tiers locaux ou de chemins machine dans `ECOSYSTEM.md` et les fiches suivies.
- `gravity-bridge` finalise sa `v0.1.0` et retire `gravity-bridge-spec.md` de sa racine au profit de la copie archivée dans `../gravity/specs/`.
- `gravity-metrics` aligne sa documentation et ses invites vers **Gravity Workflow** et le hub **Gravity**.

---

## 2. Capacités natives Antigravity vérifiées

- **Manifestes & CLI (`plugin.json`, `agy plugin validate`) :** Antigravity identifie chaque plugin par son `name` dans `plugin.json` et son répertoire sous `~/.gemini/config/plugins/<name>/` (ou `.agents/plugins/<name>/`). Le renommage `gravity` -> `gravity-workflow` crée donc un nouvel identifiant de plugin natif (`/gravity-workflow`, plus le skill compagnon `/caveman`), nécessitant un nettoyage explicite de l'ancien répertoire `~/.gemini/config/plugins/gravity` lors de l'installation/désinstallation.
- **Sidecars & `agentapi` (`Antigravity App`) :** la délégation inter-workspaces depuis le hub s'appuie sur le plugin compagnon `gravity-bridge` (micro-sidecars dédiés + `agentapi new-conversation` / `send-message`) avec validation humaine unique avant tout `dispatch=true`.
- **Atelier Hot/Cold (`gravity-architect`) :** `sync_tracking.py` assure déjà la collecte lecture seule Git/manifestes/CHANGELOG/veilles et la mise à jour à 0 token des blocs `<!-- AUTO:START/END -->`. Il suffit d'y ajouter un contrôle opt-in de confidentialité/mode public plutôt que de réécrire un moteur de suivi dans `gravity/`.
- **Méta-installeur multi-plugins :** volontairement **différé au backlog** ; les installeurs autonomes (`install.py` / `agy plugin install`) de chaque dépôt produit couvrent déjà le besoin immédiat sans couplage prématuré.

---

## 3. Options & Arbitrage

| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Nouveau dépôt hub `BSourichanh/gravity` + migration `gravity` -> `gravity-workflow` (`v0.2.0`)** | Clarifie le nommage produit (`gravity` = écosystème, `gravity-workflow` = harnais) ; sépare hub public et dépôts produits ; préserve l'historique Git et tags `v0.1.0..v0.1.3` sur `gravity-workflow`. | Nécessite migration des chemins runtime (`.agents/gravity-workflow/`), nettoyage de l'ancien plugin installé et mise à jour des références croisées dans `gravity-architect`, `gravity-metrics` et `projects.json`. | **Retenue** |
| **B — Garder `gravity` pour le harnais et créer un dépôt `gravity-ecosystem`** | Aucun renommage du harnais existant. | Maintient la confusion entre le nom global de la suite et un seul de ses 4 plugins ; dégrade la lisibilité publique de la vitrine `BSourichanh/gravity`. | Rejetée |
| **C — Conserver des shims de compatibilité `.agents/gravity/` et `/gravity` en runtime dans `gravity-workflow`** | Transition passive sans erreur immédiate sur anciens workspaces. | Double la surface de maintenance, complexifie `safety_policy.py` et `validate.py`, et perpétue la dette technique. | Rejetée *(remplacée par nettoyage dans `install.py`/`uninstall.py` + guide de migration)* |

---

## 4. Architecture retenue

### 4.1 Rôle et hygiène du hub public `BSourichanh/gravity` (`../gravity`)
- **Contenu centralisé :** vitrine de l'écosystème, roadmap, `specs/`, `handoffs/`, `ECOSYSTEM.md`, `projects.json`, `tracking/projects/*.md`, `tracking/antigravity/`, `archives/`.
- **Posture Chef de Projet :** lecture seule par défaut sur les 4 dépôts produits (`../gravity-workflow`, `../gravity-metrics`, `../gravity-architect`, `../gravity-bridge`). Toute exécution distante passe par `/gravity-bridge` avec **feu vert humain unique** avant tout `dispatch=true` (édition directe uniquement sur demande explicite de l'utilisateur).
- **Délégation atelier :** collecte, archivage, snapshots Hot/Cold et veille technologique sont 100 % délégués au moteur `gravity-architect` (`sync_tracking.py` / `/gravity-architect`).
- **Backlog :** le méta-installeur unifié des 4 plugins est différé au backlog.
- **Hygiène dépôt public (fail-closed) :**
  - `tracking/snapshots/` est **gitignoré dès maintenant** dans `.gitignore` du hub.
  - Zéro chemin absolu machine, zéro secret, zéro mention de plugins tiers personnels locaux dans les fichiers suivis par Git.
  - Évolution dédiée sur `gravity-architect` (Lot 4a) pour supporter un mode public / filtrage opt-in dans `projects.json` et `sync_tracking.py`.

### 4.2 Migration intégrale `gravity` -> `gravity-workflow` (`v0.2.0`)
- **Dépôt Git & historique :** bascule du remote `origin` vers `https://github.com/BSourichanh/gravity-workflow.git` en conservant intégralement l'historique Git et les tags `v0.1.0..v0.1.3`. La release `v0.2.0` inclut le WIP `0.1.4` déjà présent sur `dev`.
- **Structure & manifeste :**
  - `gravity-plugin/` -> `gravity-workflow-plugin/`
  - `plugin.json` : `name: "gravity-workflow"`, `displayName: "Gravity Workflow"`, `version: "0.2.0"`, URLs `https://github.com/BSourichanh/gravity-workflow`, `suggestedPrompts` mis à jour sur `/gravity-workflow` et `/caveman`.
  - `skills/gravity/` -> `skills/gravity-workflow/` (commande `/gravity-workflow` ; skill compagnon `/caveman` conservé tel quel dans `gravity-workflow`).
- **Chemins runtime & registre :**
  - `.agents/gravity/` -> `.agents/gravity-workflow/` (dans `workspace-template/`, `init_workspace.py`, `hooks/`, `observability/`, `evals/`, `validators/`, `docs/`, `AGENTS.md`).
  - `.agents/` ajouté au `.gitignore` du dépôt.
  - Registre Live Widget : `~/.gravity/live_workspaces.json` -> `~/.gemini/gravity-workflow/live_workspaces.json` (et adaptation cohérente des variables d'environnement / clés sidecar).
- **Politique de migration sans shim runtime :**
  - **Zéro shim legacy** dans les hooks, `profile_engine.py`, `state_writer.py`, `sidecars/` ou `validators/`.
  - Détection et nettoyage propre de l'ancien plugin installé `~/.gemini/config/plugins/gravity` (et `.agents/plugins/gravity`) dans `install.py` et `uninstall.py`, accompagnés d'un guide de migration clair dans `README.md` et `CHANGELOG.md`.
- **Bouclage hub :** une fois le Lot 3 réalisé, mettre à jour `../gravity/projects.json` (`plugin_manifest: "gravity-workflow-plugin/plugin.json"`, `validator_script: "gravity-workflow-plugin/scripts/validate.py"`, chemin `../../gravity-workflow`).

### 4.3 Mode public `gravity-architect` & Alignement `gravity-metrics` / `gravity-bridge`
- **`gravity-bridge` (Lot 2) :** finaliser `core/sidecar_manager.py` et `scripts/sidecar_relay.py` sur `dev`, supprimer `gravity-bridge-spec.md` de la racine (archivée ici dans `specs/2026-11-22-gravity-bridge-sidecars-v0.1.0.md`), valider et préparer la release `v0.1.0`.
- **`gravity-architect` (Lot 4a) :** ajouter un mode public / confidentialité opt-in dans `projects.json` + `sync_tracking.py` (filtrage de `ECOSYSTEM.md` aux seuls plugins suivis, masquage des chemins machine, suppression des alertes sur plugins tiers locaux non suivis), actualiser la doc et les tests `unittest`, puis supprimer localement (hors Git) l'ancien dossier `gravity_projects/` migré dans `../gravity/`.
- **`gravity-metrics` (Lot 4b, dépendant du Lot 3) :** mettre à jour les références documentaires (`README.md`, `gravity-metrics-plugin/README.md`, `plugin.json` si pertinent) pointant vers l'ancien `gravity` comme harnais afin qu'elles ciblent **Gravity Workflow** (`https://github.com/BSourichanh/gravity-workflow`) et le hub **Gravity** (`https://github.com/BSourichanh/gravity`).

---

## 5. Impacts & Invariants vérifiés

- **Contrôles natifs & standard (`templates/repo-standard.md` & `tracking/projects/*.md`) :**
  - Tous les manifestes `plugin.json` restent strictement conformes aux champs officiels Antigravity et passent `agy plugin validate` + `validate.py --strict`.
  - Chaque dépôt produit conserve l'invariant **100 % bibliothèque standard Python 3**, branche `dev` obligatoire, `"python3"` portable côté dépôt dans `hooks.json` / `mcp_config.json` / `sidecar.json`, et zéro écriture de fichiers runtime non demandés dans les dépôts tiers.
  - Les `AGENTS.md` des 4 dépôts restent alignés sur leurs périmètres respectifs.
- **Risques identifiés & mitigations :**
  - *Rupture de liens ou de `projects.json` pendant le renommage :* ordonnancer le Lot 3 avant le Lot 4b et mettre à jour `../gravity/projects.json` dès la clôture du Lot 3.
  - *Fuite de contexte local sur le dépôt public `gravity` :* `.gitignore` de `tracking/snapshots/` en place avant tout push + mode public opt-in dans `gravity-architect`.

---

## 6. Découpage en handoffs

1. [`2026-11-22-gravity-bridge-finalize-v0.1.0-and-spec-cleanup.md`](../handoffs/2026-11-22-gravity-bridge-finalize-v0.1.0-and-spec-cleanup.md) *(Lot 2)* — Finaliser et valider le WIP `sidecar_manager.py` / `sidecar_relay.py` sur `dev`, supprimer `gravity-bridge-spec.md` du dépôt produit, réinstaller localement et préparer la release `v0.1.0` sur `main`.
2. [`2026-11-22-gravity-workflow-rename-v0.2.0.md`](../handoffs/2026-11-22-gravity-workflow-rename-v0.2.0.md) *(Lot 3)* — Basculer le remote vers `BSourichanh/gravity-workflow`, migrer intégralement vers `gravity-workflow-plugin/`, `/gravity-workflow`, `.agents/gravity-workflow/` et `~/.gemini/gravity-workflow/live_workspaces.json` en `v0.2.0` (incluant `0.1.4`), nettoyer l'ancien plugin dans `install.py`/`uninstall.py`, puis préparer la release `v0.2.0` et la MAJ de `../gravity/projects.json`.
3. [`2026-11-22-gravity-architect-public-mode-and-cleanup.md`](../handoffs/2026-11-22-gravity-architect-public-mode-and-cleanup.md) *(Lot 4a)* — Implémenter le mode public / filtrage de confidentialité opt-in dans `projects.json` et `sync_tracking.py`, mettre à jour tests et docs, actualiser les références écosystème et supprimer localement l'ancien `gravity_projects/`.
4. [`2026-11-22-gravity-metrics-ecosystem-alignment.md`](../handoffs/2026-11-22-gravity-metrics-ecosystem-alignment.md) *(Lot 4b, après Lot 3)* — Aligner les références documentaires et prompts de `gravity-metrics` vers **Gravity Workflow** (`BSourichanh/gravity-workflow`) et le hub **Gravity** (`BSourichanh/gravity`).
