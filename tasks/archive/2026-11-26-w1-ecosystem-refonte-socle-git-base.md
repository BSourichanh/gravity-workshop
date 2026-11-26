# Task — `5 dépôts` : Ouverture de base propre `refonte/socle` & `.gitattributes` LF

- **Task ID :** `TASK-WS-02`
- **Spec ID :** `SPEC-GOV-01`
- **Spec source :** `specs/2026-11-26-spec-gov-01-pm-governance-and-git-base.md`
- **Acceptance Criteria Covered :** `AC-3`, `AC-4`
- **Date / Statut :** `2026-11-26` — `done`
- **Vague :** `1`
- **Nom de vague :** `M2 Gouvernance PM & Base Git`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Ouvrir la branche propre `refonte/socle` depuis `main` sur les 4 dépôts de code (`gravity`, `gravity-workflow`, `gravity-metrics`, `gravity-architect`) et depuis `refonte/conception` (`e36789a`) sur `gravity-workshop`, avec `.gitattributes` (`* text=auto eol=lf`), sans altérer `main` ni les branches immuables `archive/pre-refonte-*`.

## Décisions figées
- Décision 1 : Commit `4d5a18b` (`[TASK-WS-02] Initialize refonte/socle and .gitattributes`) sur `gravity-workshop` et commits d'ouverture `refonte/socle` sur les 4 dépôts de code (Worker 1).
- Décision 2 : `archive/pre-refonte-dev`, `archive/pre-refonte-wip`, `archive/pre-refonte-main` et `main` restent strictement figés à leurs SHAs M1.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `.gitattributes` *(1/5 par dépôt)*
- **Exclu :** toute modification de code Python ou réécriture d'historique `archive/pre-refonte-*`.

## Ancres exactes
- `.gitattributes::eol_lf (~L1-L5)` — *normalisation `* text=auto eol=lf` sur les 5 dépôts*

## Critères d'acceptation & Vérifications obligatoires
- [x] Branche `refonte/socle` active et propre sur les 5 dépôts (`git fsck --no-dangling` exit `0`).
- [x] `archive/pre-refonte-*` intouchées (`b7995a4`, `658d8b9`, `773f4c6`, `d1dc3c9`, `c8ece1b` / `854114e`, `cab1056`, `94bf14c`, `673a582`, `ed9e78e`, `83a8a7e`).
