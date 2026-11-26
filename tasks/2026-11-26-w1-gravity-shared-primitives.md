# Task — `gravity` : Primitives partagées stdlib `gravity_shared` (`atomic_io`, `file_lock`, `path_safety`, `hook_runtime`)

- **Task ID :** `TASK-SHARED-01`
- **Spec ID :** `SPEC-SHARED-01`
- **Spec source :** `specs/2026-11-26-spec-shared-01-stdlib-primitives.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `ready`
- **Vague :** `1`
- **Nom de vague :** `M3 Socle Partagé — Primitives`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `aucune` *(M2 `TASK-WS-02` done)*
- **Profil workflow :** `deep`

---

## Contexte & Objectif
Créer le cœur des primitives partagées 100 % stdlib Python 3.10+ dans `gravity/shared/gravity_shared/` (`__init__.py`, `atomic_io.py`, `file_lock.py`, `path_safety.py`, `hook_runtime.py`) afin d'éliminer les duplications multi-dépôts et de corriger le bug critique des verrous silencieux sous Windows (`history_lock`/`state_file_lock`) ainsi que l'asymétrie `is_junction` / `WinError 5/32/33`.

## Décisions figées
- Décision 1 : Aucune dépendance tierce ; compatibilité stricte Python 3.10+ sous Linux (y compris Snap) et Windows (`cp1252`, `msvcrt.locking`, jonctions NTFS).
- Décision 2 : `exclusive_file_lock` est strictement fail-closed (`TimeoutError` sur échec d'acquisition).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `shared/gravity_shared/__init__.py` *(code, 1/5)*
  - `shared/gravity_shared/atomic_io.py` *(code, 2/5)*
  - `shared/gravity_shared/file_lock.py` *(code, 3/5)*
  - `shared/gravity_shared/path_safety.py` *(code, 4/5)*
  - `shared/gravity_shared/hook_runtime.py` *(code, 5/5)*
  - `tests/test_shared_atomic_io.py`, `tests/test_shared_locks.py`, `tests/test_shared_path_safety.py`, `tests/test_shared_hook_runtime.py` *(tests, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** `transcript_reader.py` (`TASK-SHARED-02`), `installer_core.py` (`TASK-SHARED-03`), `validator_core.py` (`TASK-SHARED-04`), `signal_bus.py` (`TASK-SHARED-05`).

## Ancres exactes
- `shared/gravity_shared/__init__.py::__all__ (~L1-L35)` — *new file : exports publics des primitives `gravity_shared`*
- `shared/gravity_shared/atomic_io.py::write_text_atomic (~L1-L160)` — *new file : temp + `fsync` + `os.replace`, `newline="\n"`, retry `WinError 5/32/33` (réf. `gravity-workflow/install.py::_atomic_write_json ~L915-L945` & `gravity-architect/plugin/core/io_utils.py::write_utf8 ~L81-L105`)*
- `shared/gravity_shared/file_lock.py::exclusive_file_lock (~L1-L140)` — *new file : `fcntl`/`msvcrt` fail-closed `TimeoutError` (réf. `gravity-workflow/plugin/observability/state_writer.py::exclusive_file_lock ~L66-L101`)*
- `shared/gravity_shared/path_safety.py::is_symlink_or_junction (~L1-L160)` — *new file : détection symlink/jonction NTFS Python 3.10+, `ensure_safe_dir`, `is_within_root`, `validate_rel_member_path` (réf. `gravity-workflow/install.py::_is_symlink_or_junction ~L324-L341`)*
- `shared/gravity_shared/hook_runtime.py::read_stdin_json (~L1-L160)` — *new file : `configure_utf8_stdio`, `read_stdin_text`, `emit_json`, `emit_passthrough`, `emit_user_markdown`, `emit_handoff_markdown` (réf. `gravity-workflow/plugin/hooks/hook_runtime.py ~L13-L143` & `gravity-metrics/plugin/hooks/hook_runtime.py ~L1-L147`)*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, `< 350` L par module, zéro chemin absolu machine.

## Critères d'acceptation & Vérifications obligatoires
- [ ] Les 5 modules créés `< 350` L chacun, sans aucune dépendance externe.
- [ ] `exclusive_file_lock` lève `TimeoutError` si le verrou est déjà détenu après expiration du timeout.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 -I -m unittest discover -s tests -p "test_shared_*.py"
  python3 plugin/scripts/validate.py --strict
  ```

## Retour attendu pour l'atelier
Fournir fichiers créés, résumé des tests unitaires passés (Linux + simulation `msvcrt`/jonctions), résultat `python3 -I` et confirmation de l'entrée `CHANGELOG.md`.
