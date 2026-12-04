# Task — `gravity-workflow` : Durcissement adversarial `P1` du `reviewer`

- **Task ID :** `TASK-UX-28`
- **Spec ID :** `SPEC-UX-10`
- **Spec source :** `specs/2026-12-02-gravity-field-reliability.md`
- **Acceptance Criteria Covered :** `AC-6`
- **Date / Statut :** `2026-12-02` — `done`
- **Vague :** `1`
- **Nom de vague :** `Socle Diaulos, Metrics, CLI & Reviewer`
- **Dépôt cible :** `gravity-workflow` (`../gravity-workflow`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `quick`

---

## Contexte & Objectif
Intégrer dans le prompt système du sous-agent `reviewer` les enseignements du bilan croisé Claude/Gemini : posture adversariale `P1` (*trouver ce qui casse sans présumer le raisonnement de l'auteur*) et détection explicite des tests *happy-path* injectant l'état final ainsi que des effets de bord exécutés avant validation.

## Décisions figées
- Conserver intacte la règle *Preuve ou Silence* et le verdict strict (`FAIL` sur `BLOCKER` ou `MAJOR` prouvé).
- Ajouter un contrôle explicite dans `## Protocole d'audit obligatoire` de `plugin/agents/reviewer.md` :
  1. Posture adversariale `P1` : chercher activement ce qui casse et ignorer l'intention supposée de l'auteur.
  2. Contrôle anti-*happy-path* : signaler en `MAJOR` tout nouveau test censé couvrir un flux de bout en bout qui injecte l'état final ou court-circuite la chaîne réelle.
  3. Contrôle d'ordre validation/effets de bord : signaler en `MAJOR` toute mutation/consommation effectuée avant la validation des préconditions.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/agents/reviewer.md` *(agent spec, 1 fichier)*
  - `tests/test_reviewer_adversarial.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/hooks/*`, `plugin/scripts/wave_runner.py`, `plugin/agents/{builder,planner}.md`.

## Ancres exactes
- `plugin/agents/reviewer.md::## Protocole d'audit obligatoire (~L23-L38)` & `## Règle de verdict (~L39-L42)` — *ajout posture `P1` adversariale, contrôle anti-happy-path et ordre validation avant effets de bord*
- `tests/test_reviewer_adversarial.py` — *vérification unitaire de la présence et cohérence des clauses dans `plugin/agents/reviewer.md`*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, UTF-8 sans BOM, LF, `"python3"`, frontmatter YAML de `reviewer.md` intact (`read-only` strict, `tools` inchangés).
- Ne pas exécuter `git commit`/`git push` depuis le worktree.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `plugin/agents/reviewer.md` contient la posture adversariale `P1`, le contrôle anti-happy-path et la vérification validation-avant-effets-de-bord, tout en gardant `Preuve ou Silence`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && python3 plugin/scripts/test_unit.py && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé du test ajouté/passé, résultat exact des validations et confirmation de l'entrée `CHANGELOG.md`.
