# Handoff — `gravity-bridge` : Cure SKILL/rules, D4 & callback open

- **Dépôt cible :** `gravity-bridge` (`../gravity-bridge`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-23-optimisation-tokens-metrics-workflow.md` *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-23` — `done`

---

## Contexte & Objectif
[`plugin/skills/gravity-bridge/SKILL.md`](plugin/skills/gravity-bridge/SKILL.md) pèse `6 892 o` (payloads détaillés inline), [`plugin/rules/AGENTS.md`](plugin/rules/AGENTS.md) pèse `649 o` (`> 600 o`), [`AGENTS.md`](AGENTS.md) racine pèse `2 221 o`, et [`plugin/scripts/validate.py`](plugin/scripts/validate.py) borne encore `rules/AGENTS.md` à `2 048 o`. De plus, lorsqu'un workspace cible répond `reply_thread(..., close=False, dispatch=False)` (ex. question ou blocage), [`plugin/core/store.py`](plugin/core/store.py) n'envoie aucun callback à l'appelant, provoquant une attente silencieuse.

L'objectif est de compacter `SKILL.md` (`<= 3 500 o`), `plugin/rules/AGENTS.md` (`<= 420 o`) et `AGENTS.md` racine (`<= 1 650 o`), d'appliquer les contrôles D4 dans `validate.py`, et d'ajouter la notification callback appelant sur réponse `close=false` liée à un job outbound actif tout en préservant le verrouillage anti-boucle.

## Décisions figées
1. **Cure `plugin/skills/gravity-bridge/SKILL.md` (`6 892 o` → `<= 3 500 o`) :**
   - Conserver l'ensemble des règles de sécurité (invocation explicite uniquement, validation humaine avant `dispatch=true` / `dispatch_thread`, interdiction sous-dispatch `depth >= 1`, `notify_caller` auto-si-prêt y compris réponse intermédiaire sur `close=false`) et la table compacte des 9 outils MCP.
   - Créer `plugin/skills/gravity-bridge/references/examples.md` pour accueillir les exemples JSON et scénarios détaillés `send/take/reply`.
2. **Compaction `plugin/rules/AGENTS.md` (`<= 420 o`) & `AGENTS.md` racine (`<= 1 650 o`) :**
   - Compacter `plugin/rules/AGENTS.md` sous `<= 420 o` (prose française claire, `<= 5` lignes non vides, zéro frontmatter YAML, UTF-8 sans BOM, LF) en préservant les 3 invariants : activation stricte `/gravity-bridge [...]` (0 appel MCP proactif), feu vert humain avant `dispatch=true` / `dispatch_thread`, zéro sous-dispatch `depth >= 1` (`dispatch=false`).
   - Compacter `AGENTS.md` racine sous `<= 1 650 o` (3 sections canoniques conservées, fusion doublons Git, zéro perte d'invariant, UTF-8 sans BOM, LF).
3. **Validateur D4 (`plugin/scripts/validate.py`) :**
   - `rules/AGENTS.md` : `report.error` si `> 1 000 o`, BOM, CRLF, frontmatter YAML ou `> 5` lignes non vides ; `report.warn` si `600 < len <= 1 000` (échoue en `--strict`).
   - `skills/gravity-bridge/SKILL.md` : contrôler `<= 3 500 o`, no-BOM, LF, et présence de `skills/gravity-bridge/references/examples.md`.
   - `AGENTS.md` racine (`root.name == "plugin"` et `(root.parent / "AGENTS.md").is_file()`) : contrôler `<= 2 500 o`, no-BOM, LF.
4. **Correctif UX — Callback appelant sur réponse cible `close=false` (blocage/question) :**
   - **Dans `plugin/core/store.py` (`add_reply`, L1370–1435) :**
     - Conserver le comportement final à la clôture (`close=True` pose `callback_dispatched_at = now_iso`, one-shot final `status=done`).
     - Lorsqu'un reply cible a `close=False`, enfiler aussi un job callback (`direction='callback'`, `status='open'`) **sans poser `callback_dispatched_at`** (afin de préserver le callback final lorsque `close=True` arrivera plus tard) **UNIQUEMENT SI :** `is_target_reply`, `bool(row["notify_caller"])`, `bool(row["approved"])`, `bool(caller_conv)`, `not same_conv`, `row["callback_dispatched_at"] is None`, **`bool(completed_job_ids)`** (la cible vient de répondre à un job outbound `dispatched` actif — garantit 1 callback max par dispatch outbound, zéro boucle ni spam sur réponses sans job actif), `pending_row is None` et `caller_sidecar_status == "online"`.
   - **Dans `plugin/scripts/sidecar_relay.py` (formatage callback L212+) :** conserver `[GRAVITY-BRIDGE | CALLBACK | thread=... | from=... | status={open|done} | depth=1]` et adapter le message de pied lorsque `thread_status == "open"` (préciser qu'il s'agit d'une réponse intermédiaire / question sur un fil toujours ouvert, et qu'une relance passe par `reply_thread(..., dispatch=true)` après arbitrage).
   - **Dans `plugin/mcp/server.py` (L319) :** ajuster la description de `reply_thread` si nécessaire pour refléter le callback possible sur réponse intermédiaire après job actif.
5. **Tests & documentation :**
   - Mettre à jour/étendre `tests/test_store.py` (vérifier que `close=False` SANS job outbound `dispatched` actif ne déclenche toujours aucun callback, et ajouter un test multi-tours complet : outbound `dispatched` → `add_reply(..., close=False)` déclenche callback `status=open` avec `callback_dispatched_at is None` → 2e `add_reply(..., close=False)` sans nouveau dispatch NE déclenche PAS de callback → nouveau dispatch outbound → `add_reply(..., close=True)` déclenche callback `status=done` + pose `callback_dispatched_at`).
   - Mettre à jour `tests/test_sidecar_relay.py`, `tests/test_validate.py` (`rules` `600`/`1000`, `SKILL.md <= 3 500 o`, `AGENTS.md <= 2 500 o`, BOM/LF), `README.md`, `plugin/README.md` et `CHANGELOG.md` (`## [Unreleased]`).

## Périmètre
- **Inclus :** `plugin/skills/gravity-bridge/{SKILL.md,references/examples.md}`, `plugin/rules/AGENTS.md`, `AGENTS.md`, `plugin/scripts/validate.py`, `plugin/core/store.py`, `plugin/scripts/sidecar_relay.py`, `plugin/mcp/server.py`, `tests/{test_store,test_sidecar_relay,test_validate}.py`, `README.md`, `plugin/README.md`, `CHANGELOG.md`.
- **Exclu :** montée de version `plugin/plugin.json`, création de `hooks.json` (strictement interdit), `install.py`.

## Fichiers probables
- `plugin/skills/gravity-bridge/SKILL.md` & `references/examples.md` — *cure `<= 3 500 o`*
- `plugin/rules/AGENTS.md` (`<= 420 o`) & `AGENTS.md` (`<= 1 650 o`)
- `plugin/scripts/validate.py` — *contrôles D4, `SKILL.md <= 3 500 o`, `AGENTS.md <= 2 500 o`*
- `plugin/core/store.py`, `plugin/scripts/sidecar_relay.py`, `plugin/mcp/server.py` — *callback `close=false` sur `completed_job_ids`*
- `tests/*`, `README.md`, `plugin/README.md`, `CHANGELOG.md`

## Invariants à respecter
- Branche `dev` obligatoire ; releases/tags réservés au chef d'orchestre sur `main`.
- 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, tests 100 % isolés (`TemporaryDirectory`, zéro touche `~/.gemini/`).
- Zéro `hooks.json`, zéro pollution des dépôts cibles (`$GRAVITY_BRIDGE_HOME`), conserver `"python3"` dans `plugin/mcp_config.json`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `plugin/rules/AGENTS.md <= 420 o`, `SKILL.md <= 3 500 o`, `AGENTS.md <= 1 650 o` en UTF-8 sans BOM + LF.
- [ ] `add_reply(..., close=False)` enfile un callback `status=open` uniquement si `completed_job_ids` est non vide (sans brûler le callback final `close=True`).
- [ ] Commandes passées avec 0 erreur ni avertissement :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Transmission & Retour attendu (`gravity` + `gravity-architect`)
- **Branche `dev` uniquement :** ne pas committer/pousser/taguer, ne pas toucher à `main`.
- **Retour via `reply_thread(..., close=True, dispatch=False)` (`depth=1`, zéro sous-dispatch) :** fichiers créés/modifiés, état Git sur `dev`, résultats exacts des 3 vérifications obligatoires et entrée `CHANGELOG.md` proposée.
