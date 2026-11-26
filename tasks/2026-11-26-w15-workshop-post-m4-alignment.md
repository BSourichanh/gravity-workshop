# Task — `gravity-workshop` : Alignement documentaire, `projects.json` & fiches Warm post-M4

- **Task ID :** `TASK-WS-03`
- **Spec ID :** `SPEC-WS-01`
- **Spec source :** `specs/2026-11-26-spec-ws-01-workshop-post-m4-alignment.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`
- **Date / Statut :** `2026-11-26` — `ready`
- **Vague :** `15`
- **Nom de vague :** `M4 Workshop — Post-M4 Alignment`
- **Dépôt cible :** `gravity-workshop` (../gravity-workshop)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w14-gravity-audit-ecosystem-and-install, 2026-11-26-w9-architect-spi-dashboard-and-module`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Aligner `projects.json` (v6), `ECOSYSTEM.md`, `ROADMAP.md`, `tracking/projects/*.md`, `tracking/TRACEABILITY.md` et les fiches Warm `docs/**/*.md` sur l'état réel post-M4 (`gravity` + `gravity-architect` refondus sur `refonte/socle`, `SPI-1..4` actifs, `_shared` synchronisé), via `sync_tracking.py --offline`, tout en maintenant 100 % des budgets UTF-8 Hot/Warm, zéro lien mort et zéro référence active `gravity-studio`/`gravity-bridge` hors Cold.

## Décisions figées
- Décision 1 : Conserver `AGENTS.md <= 2 500` B, `ECOSYSTEM.md <= 6 000` B, `tracking/projects/*.md <= 3 500` B, `IMPACT.md <= 6 000` B, `docs/**/*.md <= 4 000` B (hors `conception/`).
- Décision 2 : Ne jamais modifier `tracking/snapshots/` manuellement (généré par `sync_tracking.py`) ni les archives Cold (`specs/archive/`, `tasks/archive/`, `audits/`).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `projects.json` *(code/config JSON, 1/5)*
  - `ECOSYSTEM.md`, `ROADMAP.md`, `tracking/projects/*.md`, `tracking/TRACEABILITY.md`, `docs/**/*.md` *(docs non-code)*
- **Exclu :** les 4 dépôts de code, `archives/`, `archive/pre-refonte-*`.

## Ancres exactes
- `projects.json::projects (~L63-L147)` — *vérifier/aligner `atelier_id`, `verify_commands`, `shared_ssot`, `refonte_branch` et `schema_version: 6` post-M4*

## Invariants à respecter
- Branche `refonte/socle`, UTF-8 sans BOM, LF, zéro chemin absolu machine, 100 % liens relatifs valides.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `sync_tracking.py --workspace . --offline --ack-editorial` et `atelier_status.py --workspace . --json` verts (`0` alerte budget / template).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 ../gravity-architect/plugin/scripts/sync_tracking.py --workspace . --offline --check
  python3 ../gravity-architect/plugin/scripts/atelier_status.py --workspace . --json
  ```

## Retour attendu pour l'atelier
Fournir tailles UTF-8 exactes de tous les fichiers Hot/Warm, sortie `atelier_status.py` et confirmation 0 lien mort.
