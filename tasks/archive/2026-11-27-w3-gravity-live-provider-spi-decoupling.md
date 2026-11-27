# Task — `gravity` : Découplage `live_provider` via `SPI-1` (`live-meta`) et nettoyage code mort

- **Task ID :** `TASK-ARCH-02e`
- **Spec ID :** `SPEC-ARCH-02`
- **Spec source :** `specs/2026-11-27-ddd-boundaries-and-p1-hardening.md`
- **Acceptance Criteria Covered :** `AC-2`
- **Date / Statut :** `2026-11-27` — done *(commit `dev` : `879ba26`)*
- **Vague :** `3`
- **Nom de vague :** `Découplage Core live_provider & nettoyage`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-27-w2-gravity-doctor-spi-decoupling`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Achever le découplage des *Bounded Contexts* côté `gravity/plugin/dashboard/providers/` : remplacer la lecture directe de `metrics/{active_captures,session_meta}.json` dans `live_provider.py` par un appel `SPI-1` (`metrics` `--view live-meta`), supprimer le repli direct `read_workflow_live_c8_ro` (dans `live_provider.py` et `live_progress.py`) au profit d'un état neutre `"0/0"`, et retirer le code mort Markdown post-SPI-1 de `providers/__init__.py`.

## Décisions figées
- Décision 1 : Dans `live_provider.py::get_live_session_state`, invoquer `invoke_dashboard_provider("metrics", view="live-meta", ctx={"metrics_home": metrics_home} if metrics_home is not None else None, gravity_home=gravity_home, plugin_roots=plugin_roots, home_dir=home_dir)` et extraire `active_captures`, `session_meta` et `signature` (`live_meta_sig`). Sur `spi_fallback` ou erreur, utiliser `({}, {}, "")` sans jamais lire `$GRAVITY_HOME/metrics/*.json` directement ; remplacer `stat_token(cap_path), stat_token(meta_path)` dans `sig_parts` (`~L534`) par `live_meta_sig`, et retirer l'import `resolve_module_home` s'il n'est plus utilisé.
- Décision 2 : Dans `live_provider.py`, retirer l'import et le repli `read_workflow_live_c8_ro` ; lorsque `workflow` `SPI-1` n'est pas résolu ou retourne `spi_fallback`, fournir un état neutre sûr (`{"available": False, "stage": "idle", "progress": "0/0", "wave_name": "", "tasks": [], "events": [], "signature": ""}`).
- Décision 3 : Dans `live_progress.py`, supprimer `read_workflow_live_c8_ro` (`~L475-L535`) ainsi que ses constantes/helpers/imports devenus morts (`MAX_WORKFLOW_EVENTS`, `_SLUG_RE`, `_workspace_slug_hash`, `_norm_ws_key`, `_select_c8_workspace`, `hashlib`, `os`, `resolve_module_home`, `read_json_ro`, `short_digest`, `stat_token`) et son export `__all__`.
- Décision 4 : Dans `providers/__init__.py`, supprimer les regex et fonctions Markdown mortes post-SPI-1 (`_TITLE_RE`, `_VERDICT_LINE_RE`, `_VERDICT_HEADING_RE`, `_CANONICAL_VERDICT_RE`, `clean_md_inline`, `classify_verdict_tone`, `extract_md_verdict`, `extract_md_title`, `extract_md_excerpt`) et leurs exports `__all__`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/dashboard/providers/live_provider.py` *(code, 1/3)*
  - `plugin/dashboard/providers/live_progress.py` *(code, 2/3)*
  - `plugin/dashboard/providers/__init__.py` *(code, 3/3)*
  - `tests/test_live_and_metrics_actions.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** `plugin/core/`, `docs/*.md` (traités en Vague 4 par `TASK-DOC-02b`).

## Ancres exactes
- `plugin/dashboard/providers/live_provider.py::get_live_session_state (~L19-L26, ~L506-L536)` — *consommer SPI-1 `metrics` `--view live-meta` (avec `live_meta_sig`) et remplacer `read_workflow_live_c8_ro` par un repli neutre `"0/0"`*
- `plugin/dashboard/providers/live_progress.py::read_workflow_live_c8_ro (~L7-L33, ~L435-L535, ~L589)` — *supprimer `read_workflow_live_c8_ro`, ses helpers C8 morts et imports inutilisés*
- `plugin/dashboard/providers/__init__.py::classify_verdict_tone (~L22-L34, ~L245-L313, ~L341-L346)` — *supprimer le code mort Markdown post-SPI-1 et ses exports `__all__`*
- `tests/test_live_and_metrics_actions.py (~L168-L290, ~L368-L431, ~L667-L722)` — *migrer les tests vers stubs SPI-1 `metrics` (`--view live-meta`) et `workflow` (`--view workflow`) + tester repli neutre `"0/0"` sans lecture disque directe*
- `CHANGELOG.md (~L6-L25)` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, `"0/0"` hors vague active (`EC-4`), zéro lecture directe `$GRAVITY_HOME/metrics/` ou `$GRAVITY_HOME/workflow/` dans `live_provider.py`/`live_progress.py`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `live_provider.py` ne lit plus `active_captures.json`, `session_meta.json`, `live_workspaces.json` ni `live_state.json` et délègue à `SPI-1` (`live-meta` / `workflow`).
- [ ] `read_workflow_live_c8_ro` et ses helpers/imports morts sont supprimés de `live_progress.py`.
- [ ] Les helpers Markdown morts (`classify_verdict_tone`, `extract_md_*`, `clean_md_inline`) sont supprimés de `providers/__init__.py`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check --repos gravity && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
