# Socle partagé `gravity_shared` — Primitives stdlib & parseur unifié de transcripts

- **Spec ID :** `SPEC-SHARED-01`
- **Date :** 2026-11-26
- **Statut :** `validated`
- **Critères d'acceptation :** `AC-4`, `AC-5`
- **Projets impactés :** `gravity` | `gravity-architect` | `gravity-workflow` | `gravity-metrics`
- **Tasks :** [`2026-11-26-w1-gravity-shared-primitives.md`](../tasks/archive/2026-11-26-w1-gravity-shared-primitives.md), [`2026-11-26-w2-gravity-shared-transcript-reader.md`](../tasks/archive/2026-11-26-w2-gravity-shared-transcript-reader.md)

---

## 1. Problème & Critères de succès
- **Problème (`R4`, `DEC-ARCH-01`, `SPI-4`):** Le code baseline duplique `hook_runtime` sur `4` dépôts (`~550` LOC), `exclusive_file_lock` sur `3` dépôts (avec bug silencieux sans verrou sous Windows dans `gravity-metrics/plugin/metrics/{history,lifecycle}.py`), l'écriture atomique `fsync` + `os.replace`, la détection symlinks/jonctions NTFS (`gravity-metrics` et `gravity-architect` n'ont pas `_is_symlink_or_junction` ni retry `WinError 5/32/33`), et la lecture incrémentale des transcripts `transcript.jsonl` (`live_provider.py`, `collector.py`, `workspace_resolver.py`).
- **Exigences & contrats couverts :** `R4`, `AC-4`, `AC-5`, `#5`, `#26`, `#30`, `EC-2`, `EC-4`, `C1`, `C12`, `SPI-4`, `DEC-ARCH-01`.
- **Résultat mesurable :**
  1. `gravity/shared/gravity_shared/` expose `atomic_io.py`, `file_lock.py`, `path_safety.py`, `hook_runtime.py` (`TASK-SHARED-01`) et `transcript_reader.py` (`TASK-SHARED-02`), chacun `< 450` L et 100 % stdlib Python 3.10+.
  2. `file_lock.exclusive_file_lock` est strictement fail-closed (`TimeoutError` sous Linux `fcntl` et Windows `msvcrt` si verrou non acquis).
  3. `path_safety.is_symlink_or_junction` fonctionne dès Python 3.10 sous Windows (fallback `os.readlink` / attributs reparse NTFS si `os.path.isjunction` absent) et Linux.
  4. `tests/test_shared_{atomic_io,locks,path_safety,hook_runtime,transcript_reader}.py` passent à 100 % en Python 3.10+ nu.

## 2. Capacités existantes vérifiées
- Sources de référence vérifiées :
  - `gravity/install.py` (`_is_symlink_or_junction`, `_is_lock_oserror`), `gravity-workflow/install.py` (`_atomic_write_json ~L915`, `_is_symlink_or_junction ~L324`, `_is_lock_oserror ~L345`), `gravity-architect/plugin/core/io_utils.py::write_utf8 (~L81-L105)`.
  - `gravity-workflow/plugin/observability/state_writer.py::exclusive_file_lock (~L66-L101)` vs `gravity-metrics/plugin/metrics/history.py::history_lock (~L17-L58)` et `lifecycle.py::state_file_lock (~L24-L65)`.
  - `gravity-workflow/plugin/hooks/hook_runtime.py (~L13-L143)`, `gravity-metrics/plugin/hooks/hook_runtime.py (~L1-L147)`, `pre_invocation_{gravity,architect}.py` (`[dev]`).
  - `gravity/plugin/dashboard/providers/live_provider.py::_read_jsonl_incremental (~L141-L183 [dev])`, `live_tree.py::extract_shell_nonzero_code ([dev])`, `gravity-metrics/plugin/metrics/{collector,workspace_resolver}.py` (`[dev]`).
- Conception M1 : [`01-cahier-des-charges.md`](../docs/conception/01-cahier-des-charges.md) (`#30`, `SPI-4`, § 5.2, § 6.1) et [`04-arbitrage-architecture-depots.md`](../docs/conception/04-arbitrage-architecture-depots.md).

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Extraction SSOT dans `gravity/shared/gravity_shared/` (`DEC-ARCH-01` C2)** | Zéro duplication, autonomie totale de chaque `plugin/` après sync SHA-256, 100 % stdlib 3.10+ | Requiert projection déterministe via `sync_shared.py` (`SPEC-SHARED-02`) | **Retenue** |
| B — Paquet Python tiers installé par `pip` | Import direct | Viole `R4` (zéro dépendance externe) et l'autonomie des plugins `agy plugin validate` | Rejetée |

## 4. Architecture retenue
- **`atomic_io.py` :** `write_text_atomic`, `write_bytes_atomic`, `write_json_atomic`, `append_jsonl_atomic` avec UTF-8 sans BOM, `newline="\n"`, `flush` + `os.fsync`, `os.replace` et backoff sur `WinError 5/32/33` (`is_lock_oserror`).
- **`file_lock.py` :** `exclusive_file_lock(path, timeout_s=5.0)` unifié (`fcntl.flock` sous POSIX, `msvcrt.locking` sous Windows) levant explicitement `TimeoutError` sur échec (plus aucun passage silencieux sans verrou).
- **`path_safety.py` :** `is_symlink_or_junction`, `ensure_safe_dir`, `is_within_root`, `validate_rel_member_path` (rejette `..`, chemins absolus, lettres de lecteur Windows, `NUL`, symlinks/jonctions).
- **`hook_runtime.py` :** `configure_utf8_stdio`, `read_stdin_text` (avec timeout), `read_stdin_json`, `emit_json`, `emit_passthrough`, `emit_user_markdown`, `emit_handoff_markdown`, `resolve_workspace_root`, `resolve_brain_dir`, `resolve_conversation_id`.
- **`transcript_reader.py` :** `read_jsonl_incremental`, `extract_shell_nonzero_code`, `normalize_worktree_path`, `parse_transcript_steps`.

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/gravity.md`](../tracking/projects/gravity.md) et [`docs/conception/00-INDEX.md`](../docs/conception/00-INDEX.md).
- Aucun import hors stdlib Python 3.10+ ; respect strict du quota `<= 5` fichiers code pour `TASK-SHARED-01` (`5/5`) et `TASK-SHARED-02` (`1/5`).

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-SHARED-01` | `1` *(done)* | `gravity` | [`2026-11-26-w1-gravity-shared-primitives.md`](../tasks/archive/2026-11-26-w1-gravity-shared-primitives.md) | Créer `__init__.py`, `atomic_io.py`, `file_lock.py`, `path_safety.py`, `hook_runtime.py` + tests unitaires |
| `TASK-SHARED-02` | `2` *(done)* | `gravity` | [`2026-11-26-w2-gravity-shared-transcript-reader.md`](../tasks/archive/2026-11-26-w2-gravity-shared-transcript-reader.md) | Créer `transcript_reader.py` (parseur incrémental unifié + worktrees + codes shell) + tests unitaires |
