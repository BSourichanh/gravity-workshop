# Task — `gravity-architect` : `PreInvocation` `continuous`, Nudge `/compact` & `SKILL.md`

- **Task ID :** `TASK-UX-11-W2D`
- **Spec ID :** `SPEC-UX-11`
- **Spec source :** `specs/2026-12-03-token-efficiency-autocompact-and-dashboard-fixes.md`
- **Acceptance Criteria Covered :** `AC-6`
- **Date / Statut :** `2026-12-03` — `done`
- **Vague :** `2`
- **Nom de vague :** `Intégration Backend & Correctifs P0`
- **Dépôt cible :** `gravity-architect` (../gravity-architect)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-03-w1-gravity-token-efficiency-ssot`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Adapter `hooks/pre_invocation_architect.py` pour qu'il détecte le mode `continuous` (via `$GRAVITY_HOME/metrics/active_captures.json`) et la pression de contexte haute (`>= 250k` tokens ou `>= 1` autocompact, lecture RO bornée), synchroniser `_shared/token_efficiency.py`, et ajouter les règles concises d'hygiène contexte dans `SKILL.md` sous le plafond strict `<= 6 000 B`.

## Décisions figées
- Décision 1 : Lecture RO sûre (sans symlink, timeout court) de `$GRAVITY_HOME/metrics/active_captures.json` pour `conversationId`/`sessionId` du payload : si `session_mode == "continuous"`, remplacer `[Gravity Architect - Cycle Atelier]` par `[Gravity Architect - Mode Continu]` (rappel RO worktrees + validation humaine (prod & release), sans imposer le cycle séquentiel 4 phases).
- Décision 2 : Vérifier en RO la fin du transcript courant (derniers `64 Ko` max + comptage léger de `CHECKPOINT` ou métadonnées) : si dernier contexte `>= 250_000` ou `auto_compact_count >= 1`, ajouter une mention courte invitant l'agent à suggérer `/compact` à l'utilisateur entre deux jalons (l'utilisateur déclenchant `/compact` dans Antigravity App).
- Décision 3 : Maintenir `plugin/skills/gravity-architect/SKILL.md <= 6 000 B` (testé dans `tests/test_init_and_install.py`) tout en documentant la délégation code/tests/images `.png` vers `/swarm`/sous-agents, le batching Diaulos par jalon (hors blocages/questions urgentes) et l'évitement des `schedule` `240–300 s` ; remplacer les 3 mentions `Porte 6` dans `SKILL.md` par `human approval` (et mettre à jour l'assertion `tests/test_cli_and_hooks.py:272`).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/_shared/token_efficiency.py` *(code, projeté depuis `gravity`)*
  - `plugin/hooks/pre_invocation_architect.py` *(code)*
  - `plugin/.shared_manifest.json` *(métadonnée SHA-256 non-code)*
  - `plugin/skills/gravity-architect/SKILL.md` *(skill doc, non-code, `<= 6 000 B`)*
  - `tests/test_pre_invocation_architect.py` *(test, nouveau ou existant, non-code)*
  - `tests/test_cli_and_hooks.py` *(test existant, mise à jour assertion `Porte 6` -> `human approval`, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/core/*`, `plugin/scripts/sync_tracking.py`, `plugin/scripts/init_workspace.py`.

## Ancres exactes
- `plugin/_shared/token_efficiency.py::new_efficiency_acc (~L1-L260)` — *synchronisé depuis `gravity/shared/gravity_shared/token_efficiency.py`*
- `plugin/hooks/pre_invocation_architect.py::_collect_instruction_state (~L22-L81)` — *ajouter helper RO borné lisant `session_mode` dans `active_captures.json` + dernier contexte / `CHECKPOINT` sur le transcript de la session (fail-safe silencieux si absent)*
- `plugin/hooks/pre_invocation_architect.py::_build_instruction_reminder (~L83-L96)` — *émettre `[Gravity Architect - Mode Continu]` si `continuous` et ajouter rappel discret `/compact` si `>= 250k` ou `>= 1` autocompact*
- `plugin/hooks/pre_invocation_architect.py::main (~L98-L153)` — *transmettre `conversationId`/`sessionId` au collecteur*
- `plugin/skills/gravity-architect/SKILL.md (~L8-L25)` — *ajouter règles concises délégation images/code vers `/swarm`/sous-agents, batching Diaulos par jalon, évitement `schedule` 240–300 s et `Porte 6` -> `human approval` en restant `<= 6 000 B`*
- `tests/test_pre_invocation_architect.py` — *tester modes `cycle` vs `continuous`, injection nudge `/compact >= 250k` et `auto_compact >= 1`, tolérance fichiers absents/symlinks*
- `tests/test_cli_and_hooks.py::TestCliAndHooks::test_pre_invocation_architect_hook_and_skill (~L270-L275)` — *remplacer `"Porte 6"` par `"human approval"`*
- `CHANGELOG.md (~L1-L40)` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev` (`../gravity-architect`), 100 % stdlib Python 3.10+, lecture seule stricte (`0` écriture dans `PreInvocation`), `SKILL.md <= 6 000 B`, UTF-8 sans BOM, LF.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `pre_invocation_architect.py` bascule sur `[Gravity Architect - Mode Continu]` pour une capture `continuous` et signale `/compact` si `>= 250k` ou `>= 1` autocompact (`AC-6`).
- [ ] `SKILL.md <= 6 000 B` avec règles d'hygiène token intégrées (`AC-6`).
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, taille exacte en octets de `SKILL.md`, résumé des tests ajoutés/passés et résultat exact des vérifications.
