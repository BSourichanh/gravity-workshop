# Task — `gravity` : Parseur unifié `transcript_reader.py` dans `gravity_shared`

- **Task ID :** `TASK-SHARED-02`
- **Spec ID :** `SPEC-SHARED-01`
- **Spec source :** `specs/2026-11-26-spec-shared-01-stdlib-primitives.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `ready`
- **Vague :** `2`
- **Nom de vague :** `M3 Socle Partagé — Transcript Reader`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w1-gravity-shared-primitives`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Unifier la lecture incrémentale de `transcript.jsonl`, l'extraction des codes retour shell non nuls et la normalisation des chemins worktrees (Linux, Windows, Snap `~/gravity-worktrees`) dans `gravity/shared/gravity_shared/transcript_reader.py` pour `gravity` (`live_provider`) et `gravity-metrics` (`collector` / `transcript_index`).

## Décisions figées
- Décision 1 : Source unique 100 % stdlib `< 450` L réutilisable par `gravity` et `gravity-metrics`.
- Décision 2 : Aucun cache ou logique spécifique `gravity-bridge` / `gravity-studio`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `shared/gravity_shared/transcript_reader.py` *(code, 1/5)*
  - `tests/test_shared_transcript_reader.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** modification des consommateurs `live_provider.py` (M4) et `collector.py` (M5).

## Ancres exactes
- `shared/gravity_shared/transcript_reader.py::read_jsonl_incremental (~L1-L320)` — *new file : lecture incrémentale `(mtime_ns, size)`, `extract_shell_nonzero_code`, `normalize_worktree_path` (réf. `[dev]` `live_provider.py::_read_jsonl_incremental ~L141-L183`, `live_tree.py::extract_shell_nonzero_code ~L54-L65`, `gravity-metrics` `workspace_resolver.py::normalize_worktree_path ~L151-L247`)*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `< 450` L, UTF-8 sans BOM, LF.

## Critères d'acceptation & Vérifications obligatoires
- [ ] Lecture incrémentale résiliente aux lignes JSONL partielles/corrompues et normalisation worktrees `.gemini/antigravity/worktrees/` et `~/gravity-worktrees/`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 -I -m unittest tests/test_shared_transcript_reader.py
  ```

## Retour attendu pour l'atelier
Fournir `transcript_reader.py`, couverture tests `test_shared_transcript_reader.py` et confirmation `CHANGELOG.md`.
