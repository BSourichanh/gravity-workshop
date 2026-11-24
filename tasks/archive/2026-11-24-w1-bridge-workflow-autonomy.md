# Task — `gravity-bridge` : Profil `/gravity-workflow` natif, consigne autonome & règles dispatch

- **Vague :** `1`
- **Dépôt cible :** `gravity-bridge` (`../gravity-bridge`)
- **Branche attendue :** `dev`
- **Dépendances :** `[]`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-24-gravity-userflow-v1.md`
- **Date / Statut :** `2026-11-24` — `done`

---

## Objectif (Caveman dense)
1. Ajouter paramètre `workflow` (`none|quick|standard|deep|evo`, défaut `standard` sur `handoff`, fail-closed `none` sur `question|info`) dans `send_message` et `dispatch_thread`.
2. Injecter directive `/gravity-workflow <profil>` + consigne autonome (`caveman ultra`, mini-suivi 1 ligne/jalon, lecture directe fichier `task` sans re-résumé, 0 `ask_question`, appliquer `last_verified.patch` sur `dev` + re-vérifier avant `reply_thread(..., close=True)`) + rappel `file_refs` (`1..20`) dans `build_prompt()`.
3. Mettre à jour `plugin/rules/AGENTS.md` pour autoriser dispatch autonome par `/gravity-architect` après confirmation Planification (garder `depth >= 1` verrouillé `0` sous-dispatch) + aligner docs `DOC-07` (`v0.3.1`, `--no-fix-python`, `TPL-10`).

## Ancres exactes (`<= 4` fichiers code principaux + export `__init__.py`)
1. `plugin/core/security.py :: validate_msg_type (~L353-362)` (+ export `plugin/core/__init__.py`) :
   - Définir `ALLOWED_WORKFLOW_PROFILES = ("none", "quick", "standard", "deep", "evo")` et `validate_workflow_profile(workflow: Optional[str], *, msg_type: str) -> str` (`None`/vide -> `"standard"` si `handoff`, sinon `"none"` ; normalise lower ; `ValidationError` si hors liste ou si `msg_type in ("question", "info")` et profil `!= "none"`).
2. `plugin/core/store.py` (~30 L nettes chirurgicales max) :
   - `_migrate_schema (~L400-499)` & `SCHEMA_SQL` — colonne additive `threads.workflow_profile TEXT NOT NULL DEFAULT 'none' CHECK (workflow_profile IN ('none', 'quick', 'standard', 'deep', 'evo'))`.
   - `create_thread (~L892-990)` — valider via `validate_workflow_profile`, insérer/retourner `"workflow_profile"`. (`read_thread()` lit déjà `t.*`).
   - `create_job (~L1450-1602)` — accepter `workflow: Optional[str] = None` (si fourni, valider contre `t_row["msg_type"]` et mettre à jour `threads.workflow_profile` dans `BEGIN IMMEDIATE` ; si `None`, préserver existant).
3. `plugin/mcp/server.py` :
   - `_tool_definitions (~L91-448)` — ajouter propriété optionnelle `workflow` (`enum`) sur `send_message` et `dispatch_thread`.
   - `_handle_send_message (~L489-540)` & `_handle_dispatch_thread (~L673-733)` — passer `_optional_str(args, "workflow")` à `BridgeStore` et retourner `"workflow_profile"`.
4. `plugin/scripts/sidecar_relay.py :: build_prompt (~L147-204)` :
   - Conserver impérativement `[GRAVITY-BRIDGE | thread=...]` en **ligne 1** (compatibilité `gravity-metrics`).
   - Si `msg_type == "handoff"` et `workflow_profile` actif (`quick|standard|deep|evo`) :
     - Si `not is_followup` : injecter directive `/gravity-workflow <workflow_profile>` (repli gracieux `AGENTS.md` local si absent), lecture directe du fichier task référencé (0 téléphonerie), mode autonome (`caveman ultra`, mini-suivi 1 ligne/jalon `[START]/[PLAN]/[BUILD]/[REVIEW]/[APPLY_DEV]/[DONE|BLOCKED]`, 0 `ask_question` -> `reply_thread(..., close=False, dispatch=False)` si bloqué, appliquer `last_verified.patch` sur `dev` + re-vérifier `dev` avant `reply_thread(..., close=True)`, 0 `commit`/`push`/`tag`).
     - Si `is_followup` : rappel court poursuivre sous `/gravity-workflow <workflow_profile>`.
   - Ne rien injecter pour `workflow_profile == "none"`, `question`/`info`, ni `build_callback_prompt()`.
   - Bloc retour obligatoire : ajouter `- file_refs = ["chemin/relatif", ...] (1 à 20 max, jamais > 20)`.

## Décisions & Invariants (intacts)
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`, 0 `git worktree prune` (signaler seulement worktrees dans retour).
- **100 % stdlib Python 3.10+**, UTF-8 sans BOM, LF, **0 `hooks.json`**, **0 écriture workspace** hors `$GRAVITY_BRIDGE_HOME`, `"python3"` dans `mcp_config.json`, tests isolés `TemporaryDirectory`.
- Budgets durs : `plugin/rules/AGENTS.md <= 420 o` (autoriser dispatch `/gravity-architect` post-approbation Planification ; garder `depth >= 1` strict 0 sous-dispatch), `plugin/skills/gravity-bridge/SKILL.md <= 3 500 o`, `AGENTS.md <= 2 500 o`.
- Docs (`DOC-07`, `TPL-10`) : `README.md` (`v0.3.1`, `--no-fix-python`), `plugin/README.md` (`--no-fix-python`), `AGENTS.md` (0 `powershell`), `plugin/skills/gravity-bridge/references/examples.md`, `CHANGELOG.md` (`[Unreleased]`).
- Tests isolés `tests/{test_security,test_store,test_sidecar_relay,test_mcp_server}.py`.

## Critères d'acceptation & Vérifications (intacts)
- [ ] `send_message(..., msg_type="handoff")` stocke `workflow_profile="standard"` par défaut ; `question`/`info` + profil actif -> `ValidationError`
- [ ] `build_prompt()` garde ligne 1 `[GRAVITY-BRIDGE |`, injecte directive autonome `/gravity-workflow` + `last_verified.patch` + `caveman ultra` + `file_refs <= 20`
- [ ] `plugin/rules/AGENTS.md <= 420 o`, `SKILL.md <= 3 500 o`, `DOC-07` (`--no-fix-python`) synchronisés
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Contrat retour autonome (`caveman ultra` + mini-suivi)
- Exécuter sous `/gravity-workflow standard` en `caveman ultra` (0 `ask_question` ; si bloqué : `reply_thread(..., close=False, dispatch=False)` + motif).
- Mini-suivi 1 ligne/jalon : `[START]`, `[PLAN]`, `[BUILD]`, `[REVIEW]`, `[APPLY_DEV]`, `[DONE]` ou `[BLOCKED] <cause>`.
- Si `review_pipeline.py` (`workspace="branch"`) `PASS` : appliquer `last_verified.patch` sur `dev`, re-vérifier `dev` et nettoyer worktree (best-effort) avant `reply_thread(..., close=True, dispatch=False)`.
- Retour structuré : `status`, `files`, état `git branch -a`/`git worktree list`, résultats exacts 3 commandes, taille octets `SKILL.md` + `rules/AGENTS.md`, entrée `CHANGELOG.md`, `file_refs` relatifs (`1..20`, 0 sous-dispatch `depth >= 1`).
