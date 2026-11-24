# Couche froide & Archives historiques — Gravity Architect

Ce dossier conserve la couche **Cold** (spécifications fondatrices obsolètes et changelogs complets des dépôts suivis), isolée de la couche active (**Hot**) afin de maintenir le coût en tokens minimal.

## Modèle Hot / Cold
- **Couche Hot** *(lue à la demande)* : `AGENTS.md`, `ECOSYSTEM.md`, `tracking/projects/*.md` (état actuel + dernière release uniquement), `specs/*.md` actives, `handoffs/*.md` ouverts, `tracking/antigravity/IMPACT.md`.
- **Couche Cold** *(consultation historique uniquement)* :
  - `BLUEPRINT-v0.1.md` *(335 Ko)* — Spécification d'implémentation initiale ayant servi à démarrer **Gravity v0.1** et **Gravity Metrics v0.1** *(archive historique optionnelle non incluse par défaut lors de la migration initiale ; ne pas utiliser comme source de vérité actuelle)*.
  - [`changelogs/`](changelogs/) — Copies archivées complètes des `CHANGELOG.md` des 4 projets suivis (`gravity-workflow-CHANGELOG.md`, `gravity-metrics-CHANGELOG.md`, `gravity-architect-CHANGELOG.md`, `gravity-bridge-CHANGELOG.md`).
  - [`../audits/`](../audits/README.md) — Rapports d'audits E2E et matrice cumulée de suivi des tests.
  - [`../specs/archive/`](../specs/archive/) — Spécifications livrées et clôturées.
  - [`../handoffs/archive/`](../handoffs/archive/) — Briefs autonomes livrés et clôturés.
  - [`../tracking/antigravity/releases/`](../tracking/antigravity/releases/) — Extraits bruts des 5 dernières releases par surface Google Antigravity.
