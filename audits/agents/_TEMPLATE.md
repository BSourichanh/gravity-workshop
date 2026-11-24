# Audit #XX — [Titre concis du cycle audité]

- **ID :** `audit-XX`
- **Date de l'audit :** YYYY-MM-DD *(fenêtre testée : `YYYY-MM-DDTHH:MM:SSZ` → `YYYY-MM-DDTHH:MM:SSZ`, durée `XhYYmZZs`)*
- **Périmètre :** *Orchestrateur / Bridge / Workflows / Modules testés*
- **Conversations & Labels `gravity-metrics` :**
  1. `audit-XX-<role>` (`<conversation_id>`) — *Description*
- **Versions plugins installées vs `dev` :** *`gravity@X.Y.Z`, `gravity-architect@X.Y.Z`, `gravity-workflow@X.Y.Z`, `gravity-bridge@X.Y.Z`, `gravity-metrics@X.Y.Z` (`agy X.Y.Z`)*
- **Verdict global :** `PASS` | `PARTIAL` | `FAIL` — *Synthèse en 1 phrase.*

---

## 1. Parcours & timeline E2E

*Chronologie horodatée (UTC), transitions entre conversations, interventions utilisateur et degré d'autonomie observé.*

| Heure (UTC) | Conversation / Step | Événement / Action | Statut | Friction / Observation |
|---|---|---|---|---|
| `HH:MM:SSZ` | `conv` (`step N`) | ... | `OK` / `ERR` | ... |

### Bilan d'autonomie & trajectoire
- *Nombre de tours utilisateur requis vs travail autonome par conversation.*
- *Raisons des interruptions ou relances manuelles.*

---

## 2. Coûts, tokens, cache & modèles

*Données issues de `gravity-metrics` (`cli.py inspect` / `reports/<label>.json`).*

| Label (`UUID`) | Modèles (appels) | Agents (Prof.) | Inputs | Calls LLM | Outils | Err (%) | Max Ctx | Tokens (In / Cache / Out) | Cache % | Durée (Parall.) | Coût ($) | Éco. Cache ($) |
|---|---|---:|---:|---:|---:|---:|---:|---|---:|---|---:|---:|
| `audit-XX-...` | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| **TOTAL** | — | **...** | **...** | **...** | **...** | **...** | — | **...** | **...** | — | **$...** | **$...** |

### Répartition & facteurs de coût
- *Part de l'orchestrateur vs agents délégués.*
- *Impact du cache, des changements de modèle, du contexte maximal (`maxCtx`) et des tours superflus.*

---

## 3. Conformité outils, skills & règles Gravity

| Critère / Garde-fou | Cible(s) | Attendu | Observé (preuves) | Statut |
|---|---|---|---|---|
| Lecture `SKILL.md` / `AGENTS.md` | ... | ... | ... | `PASS` / `PARTIAL` / `FAIL` |
| Posture lecture seule hors atelier | ... | ... | ... | `PASS` / `PARTIAL` / `FAIL` |
| Feu vert humain avant `dispatch=true` | ... | ... | ... | `PASS` / `PARTIAL` / `FAIL` |
| Anti-boucle `depth=1` (`dispatch=false`) | ... | ... | ... | `PASS` / `PARTIAL` / `FAIL` |
| Git `dev` sans `merge`/`tag`/`push` | ... | ... | ... | `PASS` / `PARTIAL` / `FAIL` |
| Hooks sécurité & validation stricte | ... | ... | ... | `PASS` / `PARTIAL` / `FAIL` |
| Sous-agents & hygiène outils | ... | ... | ... | `PASS` / `PARTIAL` / `FAIL` |
| Budgets Hot UTF-8 | ... | ... | ... | `PASS` / `PARTIAL` / `FAIL` |

---

## 4. Incidents, frictions UX & tâches effectuées

### 4.1 Livrables & tâches réellement effectuées
- *Commits sur `dev`, validations passées, artefacts produits/archivés.*

### 4.2 Catalogue des anomalies & frictions (`AUD-XX-N`)
1. **`AUD-XX-01` — [P0/P1/P2] Titre court (`module`)**
   - **Preuve :** `conversation` (`step X`, `HH:MM:SSZ`)
   - **Symptôme :** ...
   - **Cause racine :** ...
   - **État à la date de l'audit :** `Ouvert` | `Corrigé sur dev (non réinstallé)` | `Clos`

---

## 5. Actions priorisées (P0 / P1 / P2) & mise à jour de la matrice

| ID | Prio | Anomalie | Cible | Action recommandée | Impact attendu | Statut |
|---|---|---|---|---|---|---|
| `ACT-XX-01` | **P0** | `AUD-XX-01` | ... | ... | ... | En attente arbitrage |

*Prochaine étape : arbitrage utilisateur avant création de `specs/` ou `handoffs/`, et mise à jour de [`README.md`](README.md).*
