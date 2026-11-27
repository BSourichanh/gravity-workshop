# Task — `gravity-workshop` : Documentation Warm & gabarits Hexagonal / DDD

- **Task ID :** `TASK-DOC-01a`
- **Spec ID :** `SPEC-DOC-01`
- **Spec source :** `specs/2026-11-27-hexagonal-ddd-documentation.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-5`
- **Date / Statut :** `2026-11-27` — done *(appliqué sur `gravity-workshop`)*
- **Vague :** `3`
- **Nom de vague :** `Documentation Hexagonal & DDD`
- **Dépôt cible :** `gravity-workshop` (.)
- **Branche attendue :** `main`
- **Dépendances :** `aucune`
- **Profil workflow :** `quick`

---

## Contexte & Objectif
Dotation de l'atelier `gravity-workshop` d'une fiche Warm de référence cartographiant l'écosystème Gravity selon le Domain-Driven Design (DDD) et l'Architecture Hexagonale de façon pragmatique (KISS/YAGNI), avec mise à jour des pointeurs (`docs/INDEX.md`, `docs/architecture/ecosystem-topology.md`), de `templates/repo-standard.md` et des gabarits (`specs/_TEMPLATE.md`, `audits/code/_TEMPLATE.md`) en parité exacte avec `gravity-architect`.

## Décisions figées
- **Budget strict Warm (`<= 4 000` octets) :** `docs/architecture/hexagonal-and-ddd.md`, `docs/INDEX.md` et `docs/architecture/ecosystem-topology.md` doivent chacun rester strictement `<= 4 000` octets UTF-8. Compacter 1 ou 2 libellés dans `docs/INDEX.md` (actuellement `3 786` o) pour absorber la nouvelle ligne de table et l'arête Mermaid.
- **Frontmatter YAML obligatoire (`hexagonal-and-ddd.md`) :** `id: hexagonal-and-ddd`, `layer: warm`, `domain: architecture`, `scope: [gravity-workshop, gravity, gravity-architect, gravity-workflow, gravity-metrics]`, `ssot: true`, `depends_on: [ecosystem-topology]`, `files:` en chemins relatifs `../<repo>/...`.
- **Parité exacte gabarits avec `TASK-DOC-01c` :**
  - Dans `specs/_TEMPLATE.md` sous `## 4. Architecture retenue` (~L24-L26) :
    `*Flux, contrats de données, cas limites, comportement fail-closed et plan de tests. Si le domaine métier est riche ou multi-adapteurs, expliciter les frontières (domaine / ports / adapteurs) sans sur-ingénierie (KISS/YAGNI).*`
  - Dans `audits/code/_TEMPLATE.md` sous `## 2. Qualité d'ingénierie (KISS / YAGNI / DRY / SOLID / CUPID)` (~L16-L19), ajouter comme 3e puce :
    `- **Frontières domaine & découplage (Hexagonal / DDD pragmatique) :** *Si le domaine est complexe ou multi-adapteurs, séparation domaine / ports / adapteurs vérifiée sans sur-ingénierie sur les scripts simples.*`

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `docs/architecture/hexagonal-and-ddd.md` *(doc Warm, 0 code)*
  - `docs/INDEX.md` *(doc Warm, 0 code)*
  - `docs/architecture/ecosystem-topology.md` *(doc Warm, 0 code)*
  - `templates/repo-standard.md` *(doc template, 0 code)*
  - `specs/_TEMPLATE.md` *(template atelier, 0 code)*
  - `audits/code/_TEMPLATE.md` *(template atelier, 0 code)*
- **Exclu :** `AGENTS.md`, `ECOSYSTEM.md`, `specs/2026-11-27-dashboard-delete-missing-metrics.md`, tout dépôt plugin externe.

## Ancres exactes
- `docs/architecture/hexagonal-and-ddd.md (~L1-L65)` — *créer la fiche Warm DDD & Architecture Hexagonale pragmatique*
- `docs/INDEX.md (~L29-L58)` — *ajouter `hexagonal-and-ddd` dans la table de routage et le graphe Mermaid (`<= 4 000` o)*
- `docs/architecture/ecosystem-topology.md (~L21-L55)` — *ajouter pointeur vers `hexagonal-and-ddd.md` et résumé Bounded Contexts / Ports (`<= 4 000` o)*
- `templates/repo-standard.md (~L7-L31)` — *ajouter mention pragmatique Hexagonal/DDD proportionnée dans les règles structurelles/ingénierie*
- `specs/_TEMPLATE.md (~L24-L26)` — *aligner `## 4. Architecture retenue` avec `gravity-architect/plugin/templates/spec-template.md`*
- `audits/code/_TEMPLATE.md (~L16-L19)` — *aligner `## 2. Qualité d'ingénierie` avec `gravity-architect/plugin/templates/audit-code-template.md`*

## Invariants à respecter
- Zéro édition directe dans `../gravity*` depuis l'atelier.
- UTF-8 sans BOM, fins de ligne LF (`\n`), zéro chemin absolu machine.
- Respect strict des budgets `<= 4 000` octets par fiche Warm (`docs/INDEX.md`, `docs/architecture/*.md`).

## Critères d'acceptation & Vérifications obligatoires
- [ ] `docs/architecture/hexagonal-and-ddd.md`, `docs/INDEX.md` et `docs/architecture/ecosystem-topology.md` pèsent chacun `<= 4 000` octets UTF-8 sans BOM en LF.
- [ ] `specs/_TEMPLATE.md` et `audits/code/_TEMPLATE.md` sont strictement identiques byte-à-byte aux gabarits livrés dans `TASK-DOC-01c`.
- [ ] Vérification passée avec 0 erreur :
  ```bash
  python3 -c 'from pathlib import Path; [print(p, len(Path(p).read_bytes())) or (_ for _ in ()).throw(SystemExit(1)) if len(Path(p).read_bytes()) > 4000 else None for p in ["docs/INDEX.md","docs/architecture/ecosystem-topology.md","docs/architecture/hexagonal-and-ddd.md"]]' && python3 ~/.gemini/config/plugins/gravity-architect/scripts/sync_tracking.py --workspace . --check
  ```

## Retour attendu pour l'atelier
Fournir la liste des fichiers créés/modifiés, la taille exacte en octets de chaque fiche Warm et le résultat de `sync_tracking.py --check`.
