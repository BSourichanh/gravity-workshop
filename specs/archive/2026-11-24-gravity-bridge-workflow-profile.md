# Gravity Bridge — Support natif du profil /gravity-workflow & rappel file_refs

- **Date :** 2026-11-24
- **Statut :** `superseded` *(remplacée par [`2026-11-24-gravity-userflow-v1.md`](../2026-11-24-gravity-userflow-v1.md))*
- **Projets impactés :** `gravity-bridge` *(impact lecture vérifié nul sur `gravity-metrics` et `gravity-workflow`)*
- **Compatibilité Antigravity :** App `v2.34.0+` / CLI `agy v1.5.12+` (`1.5.14` local)
- **Handoffs :** [`2026-11-24-gravity-bridge-workflow-profile.md`](../handoffs/2026-11-24-gravity-bridge-workflow-profile.md)

---

## 1. Problème & Critères de succès
Lors du cycle E2E de l'Audit `#03` (`9bb1b323`, `29` délégations `/gravity-bridge`), les hooks passifs de `gravity-workflow` (`PreToolUse`, `SessionStart` Caveman, `Stop`) se sont bien activés, mais le skill actif `/gravity-workflow` (`review_pipeline.py` `Planner → Builder → Reviewer`) n'a jamais été exécuté (`0/29`, `AUD-03-07`) : `sidecar_relay.py:build_prompt()` n'injecte aucune directive d'orchestration dans les handoffs dispatchés. En parallèle, `build_prompt()` ne mentionne pas `file_refs` dans son contrat de retour (`4/29` réponses Bridge sans `file_refs`, `1` dépassement du plafond `> 20` sur `ce0ea2c1:154`, `AUD-03-06`).

**Critères de succès :**
1. Tout `send_message(..., msg_type="handoff")` active par défaut `workflow="standard"` (opt-out explicite `"none"`, surcharges `"quick"`, `"deep"`, `"evo"`).
2. Tout fil `question` ou `info` reste strictement en lecture seule (`workflow="none"`, rejet fail-closed si un profil actif est passé).
3. Repli gracieux si `gravity-workflow` n'est pas installé dans l'environnement cible (zéro import Python ni dépendance inter-plugins).
4. La ligne 1 du prompt dispatché reste strictement `[GRAVITY-BRIDGE | ...]` afin de préserver la détection dans `gravity-metrics/plugin/metrics/collector.py:1047`.
5. Le contrat de retour de `build_prompt()` rappelle explicitement `file_refs` (`1..20` fichiers relatifs).

---

## 2. Capacités natives Antigravity vérifiées
Le binaire `agentapi new-conversation -- <prompt>` (et son wrapper `.cmd` sous Windows, qui replie les sauts de ligne en `" | "` via `sidecar_relay.py:263-267`) transmet un prompt texte brut sans expansion UI de slash-command. L'Audit `#02` (`4/4` Bridges : `b678ec3f`, `4bee343b`, `2ee677f2`, `7751ab0c`) a démontré qu'une consigne explicite dès le début du prompt suffit à déclencher la lecture de `gravity-workflow/SKILL.md` et l'orchestration complète par `run_workflow`.

---

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Contractuel seul** (`handoffs/_TEMPLATE.md`) | Zéro code dans `gravity-bridge` | Oublié dès qu'un orchestrateur rédige un handoff libre (`0/29` en `#03`) | Rejetée |
| **B — Paramètre natif `workflow` (`standard` par défaut sur `handoff`) + rappel `file_refs`** | Activation systématique, surchargeable/opt-out par appel, compatible `collector.py`, zéro couplage | Migration additive 1 colonne SQLite `threads.workflow_profile` + ~30 L dans `store.py` | **Retenue** |
| **C — Préfixer `/gravity-workflow` en ligne 1** | Syntaxe slash brute | Casse `cleaned.startswith("[GRAVITY-BRIDGE |")` dans `gravity-metrics` | Rejetée |

---

## 4. Architecture retenue
1. **Validation & sécurité (`plugin/core/security.py`, `plugin/core/__init__.py`) :**
   - Ajouter `ALLOWED_WORKFLOW_PROFILES = ("none", "quick", "standard", "deep", "evo")`.
   - Ajouter `validate_workflow_profile(workflow: Optional[str], *, msg_type: str) -> str` :
     - Normalise (`strip().lower()`) ; si `None` ou vide → `"standard"` lorsque `msg_type == "handoff"`, sinon `"none"`.
     - Rejette (`ValidationError`) toute valeur hors `ALLOWED_WORKFLOW_PROFILES`.
     - **Fail-closed :** rejette (`ValidationError`) si `msg_type in ("question", "info")` et le profil normalisé est différent de `"none"`.
2. **Stockage SQLite & migration (`plugin/core/store.py`, modification chirurgicale ~25–35 L nettes) :**
   - Ajouter `workflow_profile TEXT NOT NULL DEFAULT 'none' CHECK (workflow_profile IN ('none', 'quick', 'standard', 'deep', 'evo'))` dans `SCHEMA_SQL` (`threads`) et dans `_migrate_schema()` via `ALTER TABLE threads ADD COLUMN ...` (les fils préexistants restent à `'none'`).
   - `BridgeStore.create_thread(..., workflow: Optional[str] = None)` valide via `validate_workflow_profile(..., msg_type=valid_type)`, insère `workflow_profile` et retourne `"workflow_profile": valid_workflow` dans le résultat ainsi que dans `read_thread()` (`t.*` déjà sélectionné).
   - `BridgeStore.create_job(...)` (lorsque appelé depuis `dispatch_thread` avec un `workflow` explicite optionnel) valide `workflow` contre `t_row["msg_type"]` et met à jour `threads.workflow_profile` dans la même transaction `BEGIN IMMEDIATE` ; si `workflow is None`, la valeur enregistrée sur le fil est préservée.
3. **Schéma & handlers MCP (`plugin/mcp/server.py`) :**
   - Ajouter la propriété optionnelle `workflow` (`type: "string"`, `enum: ["none", "quick", "standard", "deep", "evo"]`) aux schémas `inputSchema` de `send_message` et `dispatch_thread`.
   - `_handle_send_message` et `_handle_dispatch_thread` lisent `_optional_str(args, "workflow")` et le transmettent à `BridgeStore`.
4. **Construction du prompt (`plugin/scripts/sidecar_relay.py`) :**
   - `build_prompt(thread, message, *, is_followup=False)` conserve `[GRAVITY-BRIDGE | thread=...]` strictement en **ligne 1**.
   - Si `thread.get("msg_type") == "handoff"` et `workflow_profile` dans `("quick", "standard", "deep", "evo")` :
     - Si `not is_followup` : insérer juste après `Consigne d'exécution` une directive explicite demandant d'activer dès le début du tour le skill `/gravity-workflow` avec le profil `<workflow_profile>` (`profile_engine.py`, orchestrer selon `<workflow_profile>` sans `git commit`/`push`/`merge`/`tag` réservés au chef d'orchestre ; repli gracieux sous `AGENTS.md` local avec mention dans le retour si `gravity-workflow` n'est pas installé).
     - Si `is_followup` : insérer un rappel court de poursuivre sous le profil `/gravity-workflow` `<workflow_profile>` actif.
   - Ne rien injecter lorsque `workflow_profile == "none"`, sur `question`/`info`, ni dans `build_callback_prompt()`.
   - Dans `Contrat de retour obligatoire`, ajouter `- file_refs = ["chemin/relatif", ...] (1 à 20 chemins modifiés max, jamais > 20)`.
5. **Documentation & tests :**
   - Mettre à jour `plugin/skills/gravity-bridge/SKILL.md` (contrainte dure **`<= 3 500` octets**, compacter si nécessaire pour maintenir le budget) et `plugin/skills/gravity-bridge/references/examples.md`, ainsi que `README.md`, `plugin/README.md` et `CHANGELOG.md` (`## [Unreleased]`).
   - Tests unitaires isolés (`TemporaryDirectory`) dans `tests/test_security.py`, `tests/test_store.py`, `tests/test_sidecar_relay.py`, `tests/test_mcp_server.py`.

---

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`templates/repo-standard.md`](../templates/repo-standard.md), [`tracking/antigravity/IMPACT.md`](../tracking/antigravity/IMPACT.md) et [`tracking/projects/gravity-bridge.md`](../tracking/projects/gravity-bridge.md).
- Invariants respectés : `100 %` stdlib Python 3.10+, zéro hook dans `gravity-bridge`, zéro écriture workspace hors `$GRAVITY_BRIDGE_HOME`, `"python3"` dans `mcp_config.json`, budgets `SKILL.md <= 3 500 o`, `rules/AGENTS.md <= 420 o`, `AGENTS.md <= 2 500 o`.
- Attention dette monolithique (`audit_ecosystem.py`) : `store.py` mesure déjà `2 032 L` — la modification y est bornée au strict minimum (~25–35 L nettes) en attendant le lot SRP dédié.

---

## 6. Découpage en handoffs
1. [`2026-11-24-gravity-bridge-workflow-profile.md`](../handoffs/2026-11-24-gravity-bridge-workflow-profile.md) — *Ajout paramètre `workflow` (`standard` par défaut sur `handoff`), migration SQLite, directive `build_prompt()` + rappel `file_refs <= 20`, docs & tests.*
