# Task — `gravity-workshop` : Alignement documentaire Hot/Warm, bascule `dev` et parité gabarits

- **Task ID :** `TASK-DOC-02a`
- **Spec ID :** `SPEC-DOC-02`
- **Spec source :** `specs/2026-11-27-docs-consistency-and-dev-alignment.md`
- **Acceptance Criteria Covered :** `AC-1`
- **Date / Statut :** `2026-11-27` — done *(appliqué sur `gravity-workshop`)*
- **Vague :** `4`
- **Nom de vague :** `Alignement documentaire & bascule dev`
- **Dépôt cible :** `gravity-workshop` (.)
- **Branche attendue :** `main`
- **Dépendances :** `2026-11-27-w3-gravity-live-provider-spi-decoupling`
- **Profil workflow :** `quick`

---

## Contexte & Objectif
Résorber les incohérences documentaires détectées dans l'atelier `gravity-workshop` (`CODE-02-5` à `CODE-02-8`), basculer les références actives post-M6 de `refonte/socle` vers `dev`, aligner les fiches Warm sur l'état réel post-`SPEC-ARCH-02`, et préserver la parité byte-à-byte stricte des gabarits avec `TASK-DOC-02c` (`gravity-architect`).

## Décisions figées
- Décision 1 (Parité byte-à-byte avec `TASK-DOC-02c`) :
  - Dans `specs/_TEMPLATE.md` (`L28`), remplacer la ligne existante exactement par :
    `- Contrôle effectué contre les fiches projet dans [\`tracking/projects/\`](../tracking/projects/_TEMPLATE.md) et la documentation d'architecture de l'atelier.`
  - Dans `tasks/_TEMPLATE.md`, remplacer `L11` par `- **Branche attendue :** \`dev\``, `L12` par `- **Dépendances :** \`aucune\` *(stems exacts de tasks actives dans \`tasks/\`, ex. \`YYYY-MM-DD-w1-<repo>-<slug>\`)*`, et `L37` par `- *(Reprendre les invariants exacts du dépôt cible : branche \`dev\`, conventions Git, 100 % stdlib Python 3.10+, UTF-8/LF, tests et validations obligatoires.)*`.
- Décision 2 : Retirer la mention erronée d'un repli RO `history.jsonl` dans `metrics_signals.py` (`docs/contracts/storage-and-signals.md` et `docs/architecture/known-tech-debt.md`), et refléter `--view health` / `--view live-meta` (`SPI-1`).
- Décision 3 : Mettre à jour `projects.json` (`"refonte_branch": "dev"`, ou `refonte_branch` -> `dev`, et ajouter `python3 ../gravity/scripts/sync_shared.py --check --repos gravity-workflow` et `--repos gravity-metrics` dans `verify_commands`), ainsi que `tracking/projects/*.md` (`### Pistes actives` sur `dev` avec hashes réels courants post-W3).
- Décision 4 : Passer `templates/repo-standard.md` au modèle 3 couches (Hot/Warm/Cold), `Python 3.10+` (`scripts/` inclus) et retirer `sidecar.json` ; ajouter `anti-drift-gates` dans le graphe Mermaid de `docs/INDEX.md` ; respecter strictement tous les budgets UTF-8 (`AGENTS.md <= 2 500` o, `ECOSYSTEM.md <= 6 000` o, `tracking/projects/*.md <= 3 500` o, Warm `docs/**/*.md <= 4 000` o).

## Périmètre (`<= 5` fichiers code/JSON hors tests/docs)
- **Inclus :**
  - `projects.json` *(JSON config, 1/1)*
  - `AGENTS.md`, `templates/repo-standard.md`, `specs/_TEMPLATE.md`, `tasks/_TEMPLATE.md` *(docs/gabarits atelier, non-code)*
  - `docs/contracts/storage-and-signals.md`, `docs/contracts/wave-execution-contract.md`, `docs/workflows/lifecycle-4-phases.md` *(Warm, non-code)*
  - `docs/architecture/known-tech-debt.md`, `docs/architecture/module-registry-and-ui.md`, `docs/reference/symbol-map.md`, `docs/INDEX.md` *(Warm, non-code)*
  - `tracking/projects/gravity.md`, `tracking/projects/gravity-architect.md`, `tracking/projects/gravity-workflow.md`, `tracking/projects/gravity-metrics.md` *(Hot, non-code)*
- **Exclu :** `ROADMAP.md` et `docs/conception/` *(archives historiques M1–M6 figées)*, tout fichier `.py` de l'écosystème.

## Ancres exactes
- `projects.json (~L6, ~L74-L147)` — *basculer les références actives sur `dev` et ajouter `sync_shared.py --check` aux `verify_commands` de `gravity-workflow` et `gravity-metrics`*
- `AGENTS.md (~L6)` — *remplacer `refonte/socle` par `dev` (`<= 2 500` o)*
- `docs/contracts/storage-and-signals.md (~L37-L42)` — *retirer le faux repli RO `history.jsonl` sur `SPI-3` et refléter les vues `SPI-1` `health` / `live-meta` (`<= 4 000` o)*
- `docs/architecture/known-tech-debt.md (~L24-L27, ~L44-L46)` — *retirer le faux repli RO `history.jsonl` et noter le découplage `SPI-1` `health`/`live-meta` (`<= 4 000` o)*
- `docs/reference/symbol-map.md (~L36-L43)` — *corriger `plugin/mcp/widget_html.py`, ajouter `ui/styles.py`, `discovery.py`, `pre_invocation_architect.py`, `validate.py` (`<= 4 000` o)*
- `docs/architecture/module-registry-and-ui.md (~L45-L48)` — *aligner `gravity_metrics_action` sur `SPI-1` (`15s`) et documenter les vues `health`/`live-meta` (`<= 4 000` o)*
- `docs/INDEX.md (~L47-L60)` — *ajouter `anti-drift-gates` dans le graphe Mermaid (`<= 4 000` o)*
- `docs/workflows/lifecycle-4-phases.md (~L27, ~L37)` — *basculer la branche cible active vers `dev` (`<= 4 000` o)*
- `docs/contracts/wave-execution-contract.md (~L19-L29, ~L46)` — *basculer la branche cible active vers `dev` (`<= 4 000` o)*
- `templates/repo-standard.md (~L26-L27, ~L47-L58)` — *passer au modèle 3 couches Hot/Warm/Cold, `Python 3.10+` (`scripts/` inclus) et retirer `sidecar.json`*
- `specs/_TEMPLATE.md (~L28)` — *découpler `00-INDEX.md` en parité exacte avec `TASK-DOC-02c`*
- `tasks/_TEMPLATE.md (~L11-L12, ~L37)` — *basculer sur `dev` et exemple générique en parité exacte avec `TASK-DOC-02c`*
- `tracking/projects/gravity.md (~L38-L39)` — *aligner `### Pistes actives` sur `dev` et commit courant (`<= 3 500` o)*
- `tracking/projects/gravity-architect.md (~L38-L39)` — *aligner `### Pistes actives` sur `dev` et commit courant (`<= 3 500` o)*
- `tracking/projects/gravity-workflow.md (~L38-L39)` — *aligner `### Pistes actives` sur `dev` et commit courant (`<= 3 500` o)*
- `tracking/projects/gravity-metrics.md (~L37-L38)` — *aligner `### Pistes actives` sur `dev` et commit courant (`<= 3 500` o)*

## Invariants à respecter
- Zéro édition directe dans `../gravity*`, 100 % chemins relatifs (`../<projet>`), UTF-8 sans BOM, LF, tous budgets Hot/Warm respectés.
- Parité byte-à-byte des gabarits (`specs/_TEMPLATE.md`, `tasks/_TEMPLATE.md`) avec `../gravity-architect/plugin/templates/{spec,task}-template.md`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] Tous les budgets UTF-8 (`AGENTS.md <= 2 500` o, Warm `docs/**/*.md <= 4 000` o, `tracking/projects/*.md <= 3 500` o) sont respectés.
- [ ] Parité byte-à-byte vérifiée avec `gravity-architect/plugin/templates/{spec,task}-template.md` et `sync_tracking.py --offline --check` vert.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 ../gravity-architect/plugin/scripts/sync_tracking.py --workspace . --offline --check && python3 ../gravity-architect/plugin/scripts/atelier_status.py --workspace .
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, tailles UTF-8 des fiches Warm/Hot et résultat de `sync_tracking.py --check`.
