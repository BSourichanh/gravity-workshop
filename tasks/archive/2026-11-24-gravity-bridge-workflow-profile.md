# Handoff — `gravity-bridge` : Profil `/gravity-workflow` natif & rappel `file_refs`

- **Dépôt cible :** `gravity-bridge` (`../gravity-bridge`)
- **Branche attendue :** `dev` *(sur `v0.3.1` `bdcd9f7` ; zéro `commit`, `push`, `merge` ni `tag` par l'agent cible)*
- **Spec source :** `specs/2026-11-24-gravity-bridge-workflow-profile.md` *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-24` — `ready`

---

## Contexte & Objectif
Sur les `29` délégations Bridge de l'Audit `#03`, les hooks passifs `gravity-workflow` (`PreToolUse`, `SessionStart` Caveman) ont fonctionné, mais le skill `/gravity-workflow` (`review_pipeline.py` `Planner → Builder → Reviewer`) n'a jamais été déclenché (`0/29`) faute de directive explicite dans le prompt généré par `sidecar_relay.py:build_prompt()`. De plus, `4/29` réponses Bridge ont omis `file_refs` et `1` a dépassé le plafond de `20` entrées (`ACT-03-04` / `AUD-03-06`).

L'objectif est d'ajouter un paramètre optionnel `workflow` (`none` | `quick` | `standard` | `deep` | `evo`) sur `send_message` et `dispatch_thread` (défaut **`"standard"`** sur `msg_type="handoff"`, **`"none"`** sur `question`/`info`), d'injecter la consigne `/gravity-workflow <profil>` dans `build_prompt()` avec repli gracieux, et d'ajouter le rappel `file_refs` (`1..20`) dans le contrat de retour obligatoire.

## Décisions figées
1. **Validation & défauts (`plugin/core/security.py`, `plugin/core/__init__.py`) :**
   - Définir `ALLOWED_WORKFLOW_PROFILES = ("none", "quick", "standard", "deep", "evo")` et exporter avec `validate_workflow_profile` dans `plugin/core/__init__.py`.
   - `validate_workflow_profile(workflow: Optional[str], *, msg_type: str) -> str` :
     - Si `workflow` est `None` ou chaîne vide après `.strip()` : retourne `"standard"` si `msg_type == "handoff"`, sinon `"none"`.
     - Sinon normalise en minuscules et lève `ValidationError` si hors `ALLOWED_WORKFLOW_PROFILES`.
     - **Fail-closed :** si `msg_type in ("question", "info")` et que le profil normalisé vaut autre chose que `"none"`, lever `ValidationError`.
2. **Stockage SQLite & migration (`plugin/core/store.py`, modification chirurgicale ~25–35 L nettes) :**
   - Ajouter la colonne `workflow_profile TEXT NOT NULL DEFAULT 'none' CHECK (workflow_profile IN ('none', 'quick', 'standard', 'deep', 'evo'))` dans `SCHEMA_SQL` (`threads`) et dans `_migrate_schema()` via `ALTER TABLE threads ADD COLUMN ...` (les fils existants pré-migration conservent `'none'`).
   - Mettre à jour `create_thread(..., workflow: Optional[str] = None)` pour valider (`validate_workflow_profile(..., msg_type=valid_type)`), stocker `workflow_profile` et l'inclure dans le dict retourné (`"workflow_profile": valid_workflow`), ainsi que dans `read_thread()` (`"workflow_profile": thread_row["workflow_profile"]`).
   - Dans `create_job(..., workflow: Optional[str] = None)` (lors de l'appel par `_handle_dispatch_thread`) : si `workflow` est fourni (`is not None`), le valider contre `t_row["msg_type"]` et mettre à jour `threads.workflow_profile` dans la même transaction `BEGIN IMMEDIATE` ; si omis (`None`), préserver la valeur déjà stockée sur le fil.
3. **Outils MCP (`plugin/mcp/server.py`) :**
   - Ajouter la propriété optionnelle `workflow` (`type: "string"`, `enum: ["none", "quick", "standard", "deep", "evo"]`) à `inputSchema` de `send_message` et `dispatch_thread` avec description claire (`défaut "standard" sur handoff, "none" sur question/info`).
   - Transmettre `_optional_str(args, "workflow")` dans `_handle_send_message` et `_handle_dispatch_thread` (et inclure `"workflow_profile"` dans le retour de `_handle_dispatch_thread`).
4. **Prompt dispatch & contrat `file_refs` (`plugin/scripts/sidecar_relay.py`) :**
   - `build_prompt(thread, message, *, is_followup=False)` conserve impérativement `[GRAVITY-BRIDGE | thread=...]` en **ligne 1** (compatibilité `gravity-metrics`).
   - Lorsque `thread.get("msg_type") == "handoff"` et `workflow_profile` (`str(thread.get("workflow_profile") or "none").strip().lower()`) est dans `("quick", "standard", "deep", "evo")` :
     - Si `not is_followup` : insérer juste après `posture` (`Consigne d'exécution...`) une directive explicite :
       `Action requise dès le début du tour : activer le skill /gravity-workflow avec le profil "<workflow_profile>" (profile_engine.py, sans git commit/push/merge/tag réservés au chef d'orchestre). Si gravity-workflow n'est pas installé dans cet environnement, poursuivre sous AGENTS.md local et le signaler dans le retour.`
     - Si `is_followup` : insérer un rappel concis de poursuivre sous le profil `/gravity-workflow` `"<workflow_profile>"` actif.
   - Ne rien injecter pour `workflow_profile == "none"`, pour `question`/`info`, ni dans `build_callback_prompt()`.
   - Dans le bloc `Contrat de retour obligatoire`, ajouter :
     `- file_refs = ["chemin/relatif", ...] (1 à 20 fichiers modifiés/pertinents max, jamais > 20)`.
5. **Documentation & budget dur `SKILL.md` (`<= 3 500 o`) :**
   - `plugin/skills/gravity-bridge/SKILL.md` pèse ~`3 441 o` : ajouter la mention concise du paramètre `workflow` (`standard` défaut sur `handoff`) et de `file_refs` (`1..20`) tout en **compactant légèrement une formule redondante si nécessaire pour rester strictement `<= 3 500 o`** (contrôlé par `validate.py --strict`), et détailler un exemple JSON `workflow` dans `plugin/skills/gravity-bridge/references/examples.md`.
   - Mettre à jour `README.md`, `plugin/README.md` et `CHANGELOG.md` (`## [Unreleased]`).
6. **Tests unitaires (`tests/`, 100 % `TemporaryDirectory`, zéro touche `~/.gemini/`) :**
   - `tests/test_security.py` : validation enum, défauts (`handoff -> standard`, `question/info -> none`), normalisation casse, fail-closed `question/info` + profil actif.
   - `tests/test_store.py` : migration idempotente depuis ancien schéma sans `workflow_profile` (`'none'`), persistance/lecture `create_thread` & `read_thread`, préservation vs surcharge via `create_job` (`dispatch_thread`).
   - `tests/test_sidecar_relay.py` : `build_prompt` vérifiant ligne 1 `[GRAVITY-BRIDGE |`, injection directive pour `quick`/`standard`/`deep`/`evo`, absence pour `none` et `question`/`info`, message court sur `is_followup=True`, présence du rappel `file_refs` (`1..20`), intégrité inchangée de `build_callback_prompt`.
   - `tests/test_mcp_server.py` : schéma `send_message`/`dispatch_thread` exposant `workflow`, appel E2E `send_message` (`handoff` défaut `standard`, surcharge `quick`, `none`, rejet `question` + `standard`) et `dispatch_thread` avec/sans surcharge `workflow`.

## Périmètre
- **Inclus :** `plugin/core/security.py`, `plugin/core/__init__.py`, `plugin/core/store.py`, `plugin/mcp/server.py`, `plugin/scripts/sidecar_relay.py`, `plugin/skills/gravity-bridge/SKILL.md`, `plugin/skills/gravity-bridge/references/examples.md`, `README.md`, `plugin/README.md`, `CHANGELOG.md`, `tests/{test_security,test_store,test_sidecar_relay,test_mcp_server}.py`.
- **Exclu :** bump de version `plugin/plugin.json`, création de `hooks.json` (interdit), refactorisation SRP de `store.py` (lot dédié ultérieur), couplage Python vers `gravity-workflow`.

## Fichiers probables
- `plugin/core/security.py` & `plugin/core/__init__.py` — *`ALLOWED_WORKFLOW_PROFILES` & `validate_workflow_profile`*
- `plugin/core/store.py` — *colonne `threads.workflow_profile` (~25–35 L nettes)*
- `plugin/mcp/server.py` — *paramètre `workflow` sur `send_message` & `dispatch_thread`*
- `plugin/scripts/sidecar_relay.py` — *directive `/gravity-workflow <profil>` & rappel `file_refs <= 20` dans `build_prompt()`*
- `plugin/skills/gravity-bridge/{SKILL.md,references/examples.md}`, `README.md`, `plugin/README.md`, `CHANGELOG.md`
- `tests/{test_security,test_store,test_sidecar_relay,test_mcp_server}.py`

## Invariants à respecter
- Branche **`dev`** uniquement ; zéro `git commit`, `git push`, `merge` ni `tag` par l'agent Bridge.
- **100 % stdlib Python 3.10+**, UTF-8 sans BOM, LF, tests isolés (`TemporaryDirectory`), zéro `hooks.json`, `"python3"` conservé dans `plugin/mcp_config.json`.
- Budgets D4 : `plugin/skills/gravity-bridge/SKILL.md <= 3 500 o`, `plugin/rules/AGENTS.md <= 420 o`, `AGENTS.md <= 2 500 o`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `send_message(..., msg_type="handoff")` stocke `workflow_profile="standard"` par défaut et injecte `/gravity-workflow` sans altérer la ligne 1 `[GRAVITY-BRIDGE | ...]`.
- [ ] `question` / `info` avec `workflow != "none"` échoue en `ValidationError` (fail-closed) ; `build_prompt()` inclut le rappel `file_refs` (`1..20`).
- [ ] `plugin/skills/gravity-bridge/SKILL.md <= 3 500 o` et `git status` sans fichier non attendu hors périmètre.
- [ ] Commandes passées avec 0 erreur ni avertissement :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Transmission & Retour attendu (`gravity` + `gravity-architect`)
- **Transmission possible via `/gravity-bridge` :** après **feu vert humain unique** avant tout `dispatch=true`. Lors du dispatch de ce lot sur `gravity-bridge` (`v0.3.1`), demander explicitement l'activation de `/gravity-workflow standard` dans le message envoyé afin d'exercer `gravity-workflow v0.4.0` en conditions réelles (`ACT-03-05`).
- **Retour via `reply_thread(..., close=True, dispatch=False)` (`depth=1`, zéro sous-dispatch) avec `file_refs` (`1..20` entrées) :** liste des fichiers modifiés, état Git sur `dev`, résultats exacts des 3 vérifications obligatoires, taille en octets de `SKILL.md` et entrée `CHANGELOG.md` proposée.
