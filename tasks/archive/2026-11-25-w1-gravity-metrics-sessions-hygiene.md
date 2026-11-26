# Task — `gravity-metrics` : Hygiène captures auto, anti-bruit & purge `session_meta.json`

- **Vague :** `1`
- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-25-metrics-sessions-hygiene.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Éviter que de simples questions libres `/gravity-architect <question>` et d'anciens worktrees subagents ne créent de fausses sessions en attente (`À enregistrer`) ou ne polluent `session_meta.json` :
1. Marquer les captures auto-démarrées par `/gravity-architect` avec `source="architect_auto"` (défaut `"manual"` dans `start_active_capture`).
2. Exclure les questions purement consultatives de `_ARCHITECT_RUN_RE` tout en préservant les commandes d'action (`handoff`, `spec`, `task`, instructions de travail).
3. Appliquer le filtre anti-bruit de `list_pending_sessions()` aux captures `source == "architect_auto"` sans activité de travail, tout en gardant intactes les captures explicites (`/gravity-metrics start`).
4. Purger rétroactivement les entrées worktrees de `session_meta.json` à la lecture et à l'écriture.

## Décisions figées
- `start_active_capture(..., source: str = "manual")` enregistre `"source": str(source or "manual").strip() or "manual"`.
- **Contrainte tests critique :** `tests/test_closure_and_pending_hygiene.py::test_pending_anti_noise_filter_and_cli_all_flag` teste une capture manuelle (`start_active_capture(cid, start_step=0, label="cap-live")`, `tool_calls=[]`) qui **doit** rester dans `list_pending_sessions()`. Donc seul `source == "architect_auto"` est soumis au filtre anti-bruit (avec `cap_entry is None`).
- **Contrainte tests critique :** `tests/test_hook.py::test_architect_auto_capture_idempotence_and_exclusions` et `test_architect_auto_start_r1_and_slash_record_update_wording` testent `/gravity-architect handoff ...` et `/gravity-architect spec ...` qui **doivent** continuer d'auto-démarrer une capture (avec `init|add|sync|status|archive|audit` exclus).
- Le filtre consultatif dans `pre_invocation_metrics.py` exclut uniquement les questions consultatives explicites (débutant par mot interrogatif/lecture comme `pourquoi`, `comment`, `combien`, `explique`, `explique-moi`, `qu'est-ce`, `est-ce que`, `quel(le)(s)`, `liste(r)`, `montre`, `affiche`, `résume`, `what`, `why`, `how`, `explain`) lorsqu'elles ne portent pas `spec|task|handoff` ni verbe d'action d'édition/implémentation.
- Les motifs worktrees purgés dans `lifecycle.py` sont : `/.gemini/antigravity/worktrees/`, `/gravity-worktrees/`, `/.worktrees/`, `/worktrees/`, `\worktrees\`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/metrics/lifecycle.py` *(code)*
  - `plugin/hooks/pre_invocation_metrics.py` *(code)*
  - `plugin/metrics/collector.py` *(code)*
  - `tests/test_hook.py` *(test, non-code)*
  - `tests/test_closure_and_pending_hygiene.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code — 0 édition directe en Phase 4)*
- **Exclu :** fichiers de `../gravity`, scripts CLI non concernés, `plugin/rules/AGENTS.md`.

## Ancres exactes
- `plugin/metrics/lifecycle.py::load_session_meta (~L96-L107)` — *filtrer toute entrée dont `cwd` correspond à un worktree (`_is_worktree_path`).*
- `plugin/metrics/lifecycle.py::record_session_meta (~L110-L148)` — *ignorer l'enregistrement si `cwd` est un worktree et purger les worktrees existants de `sessions` avant écriture atomique.*
- `plugin/metrics/lifecycle.py::start_active_capture (~L237-L267)` — *ajouter paramètre optionnel `source: str = "manual"` et le persister dans l'entrée.*
- `plugin/hooks/pre_invocation_metrics.py::_ARCHITECT_RUN_RE (~L37-L40)` & `_maybe_auto_start_architect_capture (~L449-L490)` — *ajouter garde consultative (ne pas auto-capturer une simple question libre) et passer `source="architect_auto"` à `start_active_capture`.*
- `plugin/metrics/collector.py::list_pending_sessions (~L3511-L3518)` — *traiter `(cap_entry is None or cap_entry.get("source") == "architect_auto")` dans le filtre anti-bruit afin qu'une auto-capture sans activité de travail ne pollue pas `pending`.*
- `tests/test_hook.py` — *vérifier que `/gravity-architect pourquoi ...` n'auto-démarre pas de capture, que `/gravity-architect handoff ...` / `spec ...` posent `source="architect_auto"`, et que les tests existants passent.*
- `tests/test_closure_and_pending_hygiene.py` — *vérifier purge rétroactive des worktrees dans `load_session_meta`/`record_session_meta`, exclusion `architect_auto` sans travail dans `list_pending_sessions`, et conservation des captures manuelles.*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree.*

## Invariants à respecter
- Branche `dev` ; 100 % stdlib Python 3 ; UTF-8 sans BOM, LF strict.
- Zéro dépendance codée en dur vers les autres plugins ; `python3` POSIX.
- Validations et suite complète 100 % vertes avant restitution.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `load_session_meta` et `record_session_meta` filtrent/purgent les entrées worktrees historiques.
- [ ] Les questions consultatives `/gravity-architect pourquoi ...` ne créent plus de capture active ; les auto-captures existantes sans travail (`source="architect_auto"`) sont filtrées de `list_pending_sessions()` (hors `--all` / `include_noise=True`).
- [ ] Les captures explicites (`/gravity-metrics start`, `source="manual"` ou absent) restent préservées dans `list_pending_sessions()`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin && python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
