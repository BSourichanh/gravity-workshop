# Task — `gravity-metrics` : Retrait du module dupliqué `plugin/hooks/hook_runtime.py`

- **Task ID :** `TASK-MET-03d`
- **Spec ID :** `SPEC-MET-01`
- **Spec source :** `specs/2026-11-26-spec-met-01-metrics-collector-locks-and-spi.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `done` *(commits `refonte/socle` : `f86a890`, `ab17e65`)*
- **Vague :** `12`
- **Nom de vague :** `M5 Metrics — Retire Hook Runtime`
- **Dépôt cible :** `gravity-metrics` (../gravity-metrics)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w11-metrics-retire-legacy-ui-and-bridge`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Supprimer définitivement le module utilitaire dupliqué `plugin/hooks/hook_runtime.py` (`147` L sur `main`), devenu orphelin après la migration des hooks sur `plugin/_shared/hook_runtime.py` (`TASK-MET-02`) et le retrait de `"hook_runtime"` de `ALLOWED_LOCAL_MODULES` dans `plugin/scripts/validate.py` (`TASK-MET-03a`), puis valider `validate.py --strict` et l'ensemble des tests unitaires `gravity-metrics`.

## Décisions figées
- Décision 1 : Aucun hook ni test ne doit plus importer `hooks.hook_runtime` ; seul `_shared.hook_runtime` fait foi (`DEC-ARCH-01`).
- Décision 2 : Conserver un lot dédié (`1/5` fichier code) afin de respecter `<= 5` fichiers code par tâche (`Porte 2`).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/hooks/hook_runtime.py` *(code supprimé, 1/5)*
  - `tests/test_hook.py` *(vérification non-régression, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** fichiers de `gravity`, `gravity-workflow`, `gravity-architect`, `gravity-workshop`.

## Ancres exactes
- `plugin/hooks/hook_runtime.py::read_stdin_text (~L1-L147)` — *suppression complète du module dupliqué hérité de `main` (`configure_utf8_stdio`, `read_stdin_text`, `emit_json`, `emit_passthrough`, `emit_user_markdown`, `emit_handoff_markdown`, `first_not_none`, `resolve_workspace_root`, `resolve_brain_dir`, `resolve_conversation_id`), remplacé par `_shared.hook_runtime`*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `0` import de `hooks.hook_runtime`, `validate.py --strict` vert.

## Critères d'acceptation & Vérifications obligatoires
- [x] `plugin/hooks/hook_runtime.py` supprimé ; `0` occurrence d'import `hook_runtime` hors `_shared.hook_runtime`.
- [x] `validate.py --strict` et `100 %` de la suite unitaire `gravity-metrics` verts.
- [x] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [x] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest discover -s tests -p "test_*.py"
  python3 plugin/scripts/validate.py --strict
  ```

## Retour attendu pour l'atelier
Fournir confirmation de suppression de `plugin/hooks/hook_runtime.py`, résultats `unittest` + `validate --strict` et confirmation `CHANGELOG.md`.
