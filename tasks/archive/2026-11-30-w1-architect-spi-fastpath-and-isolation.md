# Task — `gravity-architect` : Fast-path `since_signature` stat-only, isolation `sync_tracking` & `clean_md_field`

- **Task ID :** `TASK-AUD-03`
- **Spec ID :** `SPEC-AUD-01`
- **Spec source :** `specs/2026-11-30-ecosystem-audit-hardening-and-perf.md`
- **Acceptance Criteria Covered :** `AC-5`
- **Date / Statut :** `2026-11-30` — `done`
- **Vague :** `1`
- **Nom de vague :** `Durcissement P0 Backend, SPI & Compagnons`
- **Dépôt cible :** `gravity-architect` (`../gravity-architect`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Le provider SPI-1 `gravity-architect` lit et parse tous les fichiers `audits/code/**/*.md` avant de contrôler `since_signature`, annulant le fast-path `unchanged`. Par ailleurs, `sync_tracking.py` fuit `GRAVITY_METRICS_HOME` quand `gemini_home` est passé explicitement et accepte `ANTIGRAVITY_CONVERSATION_ID` sans vérifier l'appartenance à `active_captures.json`, `sys.stdin.read()` dans `dashboard_provider.py` bloque si le pipe reste ouvert, et `clean_md_field` produit des backticks déséquilibrés dans `tracking/projects/*.md`.

## Décisions figées
- Décision 1 : Scinder le scan `audits/code/` en calcul stat-only pour la signature (`since_signature`), puis parsing Markdown uniquement en cas de miss.
- Décision 2 : Réutiliser `_shared.hook_runtime.read_stdin_text(timeout_s=0.5)` dans `dashboard_provider.py` et garder l'isolation `GRAVITY_METRICS_HOME` stricte quand `gemini_home` est fourni.
- Décision 3 : Maintenir la parité `clean_md_field` avec les lignes `AUTO:START:project-tasks`.

## Périmètre (`3` fichiers code `<= 5` hors tests/docs)
- **Inclus :**
  - `plugin/scripts/dashboard_provider.py` *(code)*
  - `plugin/scripts/sync_tracking.py` *(code)*
  - `plugin/core/io_utils.py` *(code)*
  - `tests/test_dashboard_provider.py` *(test, non-code)*
  - `tests/test_sync_tracking.py` *(test, non-code)*
  - `tests/test_architect_auto_close_and_phases.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/core/waves.py`, `plugin/_shared/*`.

## Ancres exactes
- `plugin/scripts/dashboard_provider.py::get_architect_view (~L510-L555)` & `main (~L585-L617)` — calculer la signature `audits/code/` par `stat()` uniquement avant le check `since_signature == sig` (parsing Markdown uniquement après miss), et remplacer `sys.stdin.read()` par `read_stdin_text(timeout_s=0.5)`.
- `plugin/scripts/sync_tracking.py::_resolve_metrics_cid (~L167-L188)` & `_resolve_metrics_homes (~L190-L209)` — appliquer le garde `if gemini_home is None else ""` à `env_mh` (`GRAVITY_METRICS_HOME`) comme à `env_gh`, et vérifier que `ANTIGRAVITY_CONVERSATION_ID` appartient à `active_captures` (ou correspond au projet courant) avant auto-clôture.
- `plugin/core/io_utils.py::clean_md_field (~L413-L421)` — gérer les champs partiellement entourés de backticks (`\`2026-11-27\` — done`) sans laisser de backtick orphelin.
- `tests/test_dashboard_provider.py` — tests du fast-path `since_signature` sans lecture contenu.
- `tests/test_sync_tracking.py` — tests isolation `GRAVITY_METRICS_HOME` et filtrage CID.
- `tests/test_architect_auto_close_and_phases.py` — test `clean_md_field` backticks équilibrés.
- `CHANGELOG.md` — entrée `[Unreleased]` en worktree.

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, `"python3"` conservé.
- Tous les fichiers `plugin/**/*.py < 800 L`.
- Git & versioning réservés au chef d'orchestre uniquement.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `AC-5` (`gravity-architect`) : `since_signature` court-circuite la lecture `audits/code/**/*.md`, `GRAVITY_METRICS_HOME` isolé, CID vérifié contre `active_captures`, `clean_md_field` équilibré.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
