# Observabilité Diaulos (agent-bridge) dans Gravity Metrics & Dashboard

- **Spec ID :** `SPEC-DIA-01`
- **Date :** 2026-12-02
- **Statut :** `done`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`, `AC-4`
- **Projets impactés :** `gravity` | `gravity-metrics`
- **Tasks :** [`TASK-DIA-01`](../tasks/2026-12-02-w1-gravity-diaulos-shared-reader.md) · [`TASK-DIA-02`](../tasks/2026-12-02-w3-metrics-diaulos-peer-metrics.md) · [`TASK-DIA-03`](../tasks/2026-12-02-w4-gravity-ui-diaulos-observability.md)

---

## 1. Problème & Critères de succès

Lors de sessions de co-développement multi-agents via **Diaulos** (`~/.agent-bridge/bridge.py`, ex. session [70d058e2-517a-4026-b117-b53fc6dca44e](conversation://70d058e2-517a-4026-b117-b53fc6dca44e) entre Antigravity/Gemini et `remote:collegue-pc/claude:MoonScape_Claude`) :

1. **Comptage des tours humains biaisé :** `57` des `91` entrées `USER_INPUT` (`63 %`) étaient des messages `<bridge-message from="...">` injectés par Diaulos. `gravity-metrics` les agrège aujourd'hui comme des interventions humaines.
2. **Zéro visibilité sur les échanges pairs :** `41` commandes `bridge.py send` et `22` interruptions `[plan review due]` liées aux messages entrants restent invisibles dans le Dashboard Live, l'Historique et les rapports Markdown.
3. **Risque d'oubli de réponse au pair (`L2014`) :** sans suivi du dernier sens d'échange (`in` vs `out`), l'utilisateur a dû rappeler manuellement à l'agent de répondre au pair distant.

### Critères d'acceptation mesurables
- **`AC-1` (Lecteur RO optionnel Diaulos dans `gravity_shared` — `gravity`) :**
  - Ajout de `../gravity/shared/gravity_shared/diaulos_reader.py`, projeté via `sync_shared.py` (`SPI-4`) vers `*/plugin/_shared/`.
  - Détecte `$AGENT_BRIDGE_HOME` (défaut `~/.agent-bridge`) en lecture seule stricte (`0` écriture, `0` subprocess). Si absent ou illisible, retourne `{"available": False, "peers": [], "inbox_pending": {}}` sans erreur ni surcoût.
  - Lit `peers/*.json` et `inbox/<adresse>/*.json` (borné en nombre de fichiers et taille) pour exposer uniquement des métadonnées structurelles (`address`, `kind`, `workspace`, `live`, `pending_count`) — **jamais** le contenu textuel des messages ni de secrets.
- **`AC-2` (Séparation `user_turns` vs `peer_turns` & corrélation hybride — `gravity-metrics`) :**
  - Extension de `../gravity-metrics/plugin/metrics/{transcript_index,collector,store,markdown_report}.py` :
    - Distinguer `USER_INPUT` contenant `<bridge-message ... from="...">` (`peer_turns_in`) des vrais tours humains (`user_turns`).
    - Corréler les appels sortants `run_command` contenant `bridge.py send <dest>` (`peer_turns_out`).
    - Produire un bloc optionnel `diaulos` par session : `user_turns`, `peer_turns_in`, `peer_turns_out`, `bridge_interruptions` (nb de `[plan review due]` suivant immédiatement un `<bridge-message>`), `pending_reply` (`bool`), `pending_peers` (liste d'adresses ayant un dernier message entrant plus récent que le dernier sortant), et `peers` (agrégat par adresse : `address`, `kind` parmi `claude|agy|vibe|remote|ext`, `in_count`, `out_count`, `last_in_ts`, `last_out_ts`).
  - Rétrocompatibilité stricte avec `history.jsonl` existant (les sessions antérieures sans champ `diaulos` restent valides avec valeurs par défaut).
  - Invariant confidentialité : aucun corps de message Diaulos n'est stocké dans `history.jsonl` ou `reports/*.md`.
- **`AC-3` (Dashboard `Session` Live & `Historique` — `gravity`, `gravity-metrics`) :**
  - `../gravity/plugin/dashboard/providers/live_provider.py` et `../gravity/plugin/mcp/ui/live_views_js.py` fusionnent les compteurs transcript en direct avec l'état optionnel de `diaulos_reader` (`peers/`, `inbox/`).
  - Un encart compact **« Pairs Diaulos »** s'affiche **uniquement** lorsque `diaulos.available || peer_turns_total > 0` (`0` bruit visuel quand Diaulos n'est pas utilisé) : pairs actifs/distants, compteurs `in`/`out`, et badge d'alerte **`Réponse attendue`** quand `pending_reply` est vrai.
  - `../gravity-metrics/plugin/scripts/dashboard_provider.py` et `../gravity/plugin/mcp/ui/metrics_views_js.py` affichent distinctement `Tours humain` vs `Échanges pairs` dans l'Historique et les détails session, dans le respect du budget HTML `<= 145 ko` et du plafond trajectoire `<= 1 MiB`.
- **`AC-4` (Isolation, hygiène & non-régression) :**
  - `0` dépendance dure vers `~/.agent-bridge`, `0` écriture hors `$GRAVITY_HOME/metrics/`, `100 %` stdlib Python 3.10+.
  - Couverture `unittest` : `~/.agent-bridge` absent, transcript mixte humain + `<bridge-message>` + `bridge.py send`, transitions `pending_reply` vrai/faux, rétrocompatibilité `history.jsonl`, et `sync_shared.py --check` + `audit_ecosystem.py --verify-parallel --strict`.

---

## 2. Capacités existantes vérifiées

- `~/.agent-bridge/bridge.py` maintient une boîte aux lettres fichier locale (`peers/<addr>.json`, `inbox/<addr>/*.json`, `archive/<addr>/`, `log.jsonl`) exploitable sans lancer de processus ni modifier l'outil.
- `../gravity-metrics/plugin/metrics/transcript_index.py` et `collector.py` parcourent déjà `transcript.jsonl` en passe unique et séparent les messages système (`USER_INPUT` vs `SYSTEM_MESSAGE`).
- `../gravity/shared/gravity_shared/` (`SPI-4`) est déjà le point unique de projection vers les 4 plugins via `sync_shared.py`.

---

## 3. Options & Arbitrage

| Sujet | Option A (retenue) | Option B (rejetée) | Verdict |
|---|---|---|---|
| **Architecture** | Intégration optionnelle transversale via `gravity_shared/diaulos_reader.py` (RO) + `gravity-metrics` + `gravity` UI (invisible si absent) | 5e plugin dédié `gravity-bridge` ou couche prompt seule | **Option A retenue** |
| **Source de données** | Hybride RO : parsing `<bridge-message>` + `bridge.py send` dans `transcript.jsonl` (historique universel) + enrichissement live `~/.agent-bridge` (`peers/`, `inbox/`) | Transcript seul ou `~/.agent-bridge` seul | **Option A retenue** |
| **Périmètre initial (YAGNI)** | Observabilité Metrics & Dashboard (`user_turns` vs `peer_turns`, statut pairs, réponse attendue) | Modifier dès maintenant `projects.json`/`waves.py` et `gravity-workflow` pour co-dev pair | **Option A retenue** *(extensible ultérieurement)* |

---

## 4. Architecture retenue

```text
transcript.jsonl ──► metrics/transcript_index.py (classif USER_INPUT vs <bridge-message> + bridge.py send)
                           │
                           ▼
~/.agent-bridge/ ──► _shared/diaulos_reader.py (RO optionnel: peers/*.json, inbox/)
(si présent)               │
                           ▼
                     live_provider.py + metrics/collector.py
                           │ (métadonnées uniquement, 0 corps de message)
                           ▼
                     Dashboard UI (Session Live + Historique, conditionnel si Diaulos actif/observé)
```

- **Identification des adresses :** extraction normalisée du préfixe (`claude`, `agy`, `vibe`, `ext`, `remote:<machine>/<kind>:<id>`) depuis l'attribut `from="..."` de `<bridge-message ...>` et les arguments shell de `bridge.py send <to>`.
- **Calcul `pending_reply` :** un pair est marqué en attente de réponse si son horodatage `last_in_ts` est strictement postérieur à `last_out_ts` (ou si un message non archivé correspondant existe dans `inbox/` local pour la session courante).
- **Garde-fou performance :** lecture de `~/.agent-bridge` bornée (max `200` fichiers `peers/` / `inbox/`, timeout/try-except IO silencieux) et mise en cache avec le mécanisme existant de `live_provider.py`.

---

## 5. Impacts & Invariants vérifiés

- Contrôle effectué contre [`gravity.md`](../tracking/projects/gravity.md) et [`gravity-metrics.md`](../tracking/projects/gravity-metrics.md) :
  - **SSOT `SPI-4` :** `diaulos_reader.py` vit dans `../gravity/shared/gravity_shared/` et doit être synchronisé via `sync_shared.py` (SHA-256 vérifié dans `plugin/.shared_manifest.json`).
  - **100 % stdlib Python 3.10+**, `0` appel réseau, `0` secret ou contenu de message exposé, `0` `innerHTML` dans `live_views_js.py` / `metrics_views_js.py`, HTML `<= 145 ko`.

---

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-DIA-01` | `1` | `gravity` | [`2026-12-02-w1-gravity-diaulos-shared-reader.md`](../tasks/2026-12-02-w1-gravity-diaulos-shared-reader.md) | `shared/gravity_shared/diaulos_reader.py` (RO optionnel, borné, 0 body) + tests unitaires + `sync_shared` |
| `TASK-DIA-02` | `3` | `gravity-metrics` | [`2026-12-02-w3-metrics-diaulos-peer-metrics.md`](../tasks/2026-12-02-w3-metrics-diaulos-peer-metrics.md) | Séparation `user_turns` / `peer_turns`, `pending_reply`, `bridge_interruptions`, compatibilité `history.jsonl` & rapports |
| `TASK-DIA-03` | `4` | `gravity` | [`2026-12-02-w4-gravity-ui-diaulos-observability.md`](../tasks/2026-12-02-w4-gravity-ui-diaulos-observability.md) | Encart conditionnel **Pairs Diaulos** (`Session` Live) + compteurs humain vs pairs (`Historique`) |
