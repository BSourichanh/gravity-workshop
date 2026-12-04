# Extension HTTPS externe (lecture seule) et HTTPS local dans `gravity-ui`

- **Spec ID :** `SPEC-UI-02`
- **Date :** 2026-12-04
- **Statut :** `validated`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`, `AC-4`, `AC-5`
- **Projets impactés :** `gravity-ui` | `gravity-workshop`
- **Tasks :**
  - [`2026-12-04-w1-gravity-ui-external-https-policy-proxy.md`](../tasks/2026-12-04-w1-gravity-ui-external-https-policy-proxy.md) (`TASK-UI-07`, Vague 1)
  - [`2026-12-04-w2-gravity-ui-mcp-studio-cli-docs.md`](../tasks/2026-12-04-w2-gravity-ui-mcp-studio-cli-docs.md) (`TASK-UI-08`, Vague 2)

---

## 1. Problème & Critères de succès

`SPEC-UI-01` limitait strictement `gravity-ui` aux cibles `http://localhost:<port>` (`EC-UI-1`), empêchant l'inspection UI/UX (`[UX-PIN]`) de sites publics `https://...` et de serveurs locaux `https://localhost:<port>`. L'utilisateur souhaite ouvrir des domaines publics HTTPS en lecture seule (avec bandeau visuel « Externe ») ainsi que le serveur local en HTTP/HTTPS, tout en conservant le blocage strict du réseau privé/LAN et des métadonnées cloud.

### Critères d'acceptation mesurables
- **`AC-1` (Politique URL fail-closed `EC-UI-1` v2) :**
  - `validate_target_url()` autorise : (a) le loopback (`localhost`, `127.0.0.1`, `::1` et adresses `is_loopback`) en `http://` (port explicite `1..65535`) et `https://` (port explicite ou `443` par défaut), et (b) les domaines publics en `https://` (FQDN DNS non-IP littérale, port explicite ou `443` par défaut).
  - Rejet fail-closed maintenu pour : `http://` public en clair, toute IP privée/LAN (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `100.64.0.0/10`, `fc00::/7`), link-local / métadonnées cloud (`169.254.0.0/16`, `fe80::/10`), multicast/unspecified/reserved, IPv4-mapped IPv6 (`::ffff:...`), zones IPv6 (`%`), userinfo (`@`), suffixes internes (`.local`, `.internal`, `.localhost` non-loopback) et tout mix DNS rebinding.
  - `validate_loopback_url()` reste 100 % rétro-compatible pour les appelants existants.
- **`AC-2` (Relais TLS épinglé & lecture seule stricte sur externe) :**
  - Connexion HTTPS upstream via `_PinnedHTTPSConnection` (socket TCP ouverte vers `target.resolved_ips[0]` + `wrap_socket(..., server_hostname=target.host)` avec `ssl.create_default_context()` / `check_hostname=True` strict sur `scope="external"` ; tolérance certificat auto-signé local réservée exclusivement à `scope="loopback"`).
  - Sur `scope="external"` : méthodes `GET`/`HEAD` uniquement (`405 Method Not Allowed` HTML diagnostic pour `POST`/`PUT`/`PATCH`/`DELETE`/`OPTIONS`), zéro transfert `Cookie`/`Authorization`/`Proxy-Authorization`/`Origin`/`Referer` vers upstream externe, suppression de `Set-Cookie` et `Strict-Transport-Security` en réponse, décompression `gzip` + `deflate`, et retrait des directives CSP `upgrade-insecure-requests` & `block-all-mixed-content` (en plus de `frame-ancestors`).
- **`AC-3` (Redirections sûres & conservation du chemin initial) :**
  - Redirections `3xx` confinées par périmètre : `loopback -> loopback` uniquement (`403` si sortie vers externe/privé) ; `external -> external HTTPS` uniquement (`403` si downgrade HTTP ou rebond vers loopback/LAN/metadata).
  - Sur externe (`GET`/`HEAD`), suivi côté proxy borné (`MAX_EXTERNAL_REDIRECTS = 5`, revalidation anti-SSRF `validate_redirect_location` à chaque saut) en cas de changement d'hôte canonique (ex. `example.com` -> `www.example.com`), et réécriture `Location` relative si même `host:port`.
  - Conservation de `target.path_query` dans `proxy_url` et `open_url` (séparateur `?` ou `&` selon présence d'une query).
- **`AC-4` (Studio UI, MCP & CLI) :**
  - `UiSession.url_scope` (`"" | "loopback" | "external"`, rétro-compatible `from_dict`).
  - Badge visuel **`Externe · Lecture seule`** (style `--g-warn`) dans la barre source du Studio lorsque `source_type === "url"` et `url_scope === "external"`.
  - Placeholder sans URL externe littérale (`"http://localhost:5173 ou domaine HTTPS"`) afin de respecter `validate.py::EXT_URL_RE`.
  - `_meta.ui.csp.frameDomains` strictement inchangé sur `["http://127.0.0.1:<P>"]`.
  - `cli.py inspect-url --json` bascule sur `validate_target_url` et expose `scope`, `is_external` et `read_only`.
- **`AC-5` (Documentation, règles & validation fail-closed) :**
  - Mise à jour cohérente de `plugin/mcp/tools_schema.py`, `plugin/rules/AGENTS.md` (`<= 600 o`, 0 frontmatter), `plugin/skills/gravity-ui/SKILL.md` (description `<= 160` car.), `AGENTS.md` (`<= 2 500 o`, 3 `##`), `README.md`, `plugin/README.md` et `CHANGELOG.md` (`[Unreleased]`).
  - Tests unitaires 100 % hors ligne (`resolver` DNS mocké, contexte TLS local mocké), `validate.py --strict`, `agy plugin validate ./plugin --strict` et `audit_ecosystem.py --verify-parallel --strict --check-installed` (`5/5`).

---

## 2. Capacités existantes vérifiées

- **`plugin/core/url_policy.py` & `plugin/core/models.py` (`SPEC-UI-01`) :** fournissent déjà `LoopbackTarget`, la détection `ipaddress.is_loopback`, la validation des redirections/en-têtes `Host`/`Origin` et `UiSession`.
- **`plugin/proxy/loopback_proxy.py` & `plugin/proxy/html_injector.py` :** disposent déjà du reverse-proxy `http://127.0.0.1:<P>`, du stripping `X-Frame-Options` / `frame-ancestors`, de la décompression `gzip` et de l'injection `/__gravity_ui/overlay.js`.
- **`plugin/mcp/server.py`, `plugin/mcp/ui/studio_js.py`, `plugin/scripts/cli.py`, `plugin/scripts/validate.py` :** gèrent déjà les sessions eager, l'iframe proxifiée et l'interdiction stricte d'URLs externes littérales dans `plugin/mcp/ui/*.py` (`EXT_URL_RE`).
- **Manque justifiant `SPEC-UI-02` :** aucun support de `https://` (local ou public), aucun client TLS épinglé à l'IP validée, aucune politique lecture seule externe (`GET`/`HEAD`, sans cookies), ni indicateur visuel « Externe · Lecture seule » dans le Studio.

---

## 3. Options & Arbitrage

| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Loopback `http`/`https` + HTTPS public en lecture seule (`GET`/`HEAD`, sans cookies) + bandeau « Externe · Lecture seule »** | Répond au besoin d'inspection UI/UX sur sites publics HTTPS et `https://localhost`, neutralise le SSRF LAN/metadata et la fuite de session/cookies, zéro allowlist à maintenir | Sites nécessitant une authentification interactive ou `POST` orientés vers `/browser` | **Retenue** |
| **B — Relais complet `POST` + transfert de cookies sur domaines externes** | Permet la navigation authentifiée sur un staging externe | Expose à l'exfiltration/replay de cookies et à des mutations non souhaitées via proxy local | Rejetée |
| **C — Allowlist manuelle obligatoire de domaines externes** | Contrôle explicite par domaine | Friction UX inutile pour une inspection visuelle strictement en lecture seule | Rejetée |

---

## 4. Architecture retenue

Évolution incrémentale conforme à l'architecture hexagonale de `gravity-ui` (100 % stdlib Python 3.10+, `< 800 L`/fichier `.py`) :
- **Domaine pur (`plugin/core/url_policy.py`, `models.py`, `__init__.py`) :**
  - `LoopbackTarget` enrichi de `scope: str = "loopback"` et `is_external` (alias `ProxyTarget`, `UrlPolicyError`).
  - `validate_target_url()` gère `loopback` (`http`/`https`) et `external` (`https` public FQDN, `is_global` strict sur toutes les IPs résolues), tout en gardant `validate_loopback_url()` intact.
  - `validate_redirect_location()` confine les redirections par périmètre (`loopback -> loopback`, `external -> external HTTPS`).
  - `UiSession.url_scope` (`"" | "loopback" | "external"`) persisté avec rétro-compatibilité totale.
- **Proxy TLS & sanitisation (`plugin/proxy/loopback_proxy.py`, `html_injector.py`) :**
  - `_PinnedHTTPSConnection` résout la socket sur l'IP pré-validée + TLS SNI/certificat strict sur externe (auto-signé local toléré uniquement sur `loopback`).
  - Sur `external` : blocage `405` hors `GET`/`HEAD`, filtrage des en-têtes sensibles entrants/sortants (`Cookie`, `Set-Cookie`, `Authorization`, `Origin`, `Referer`, `Strict-Transport-Security`), support `deflate` en plus de `gzip`, retrait CSP `upgrade-insecure-requests` / `block-all-mixed-content`, et suivi borné (`<= 5`) des redirections externes cross-origin `3xx`.
- **Adapteurs (`plugin/mcp/{tools_schema,server}.py`, `plugin/mcp/ui/{studio_js,styles}.py`, `plugin/scripts/cli.py`) :**
  - `server.py` consomme `validate_target_url` (avec `url_resolver` injectable via `ctx` pour tests offline), conserve `target.path_query` dans `proxy_url`/`open_url`, garde `frameDomains` sur `127.0.0.1:<P>`, et alimente `url_scope`.
  - `studio_js.py` & `styles.py` affichent le badge `Externe · Lecture seule` sans jamais écrire d'URL externe littérale (`EXT_URL_RE`).
  - `cli.py inspect-url --json` expose `scope`, `is_external`, `read_only`.
- **Plan de tests :** tests unitaires 100 % hors ligne (`resolver` et `ssl_context` injectés, serveur HTTPS loopback local de test), `validate.py --strict`, `agy plugin validate ./plugin --strict`.

---

## 5. Impacts & Invariants vérifiés

- **Contrôle ROI & Existant :** réutilise le reverse-proxy et le protocole `gravity-ui:v1` sans nouveau module ni dépendance externe ; 0 modification de `gravity` Core.
- **Compatibilité Antigravity ([`IMPACT.md`](../tracking/antigravity/IMPACT.md)) :** `_meta.ui.csp.frameDomains` et `connectDomains` restent strictement `http://127.0.0.1:<P>` (l'iframe Studio ne charge jamais directement l'origine externe).
- **Fiche projet ([`tracking/projects/gravity-ui.md`](../tracking/projects/gravity-ui.md)) & [`repo-standard.md`](../templates/repo-standard.md) :** 100 % stdlib Python 3.10+, `< 800 L`/`.py`, `plugin/rules/AGENTS.md <= 600 o`, `AGENTS.md <= 2 500 o` (3 `##`), `SKILL.md` description `<= 160` car., 0 URL externe dans `plugin/mcp/ui/*.py`, UTF-8 sans BOM, LF.
- **Synchro atelier préalable :** `sync_tracking.py --workspace . --offline --print-delta` exécuté (`NO_EDITORIAL_CHANGES`).

---

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-UI-07` | `1` | `gravity-ui` | [`2026-12-04-w1-gravity-ui-external-https-policy-proxy.md`](../tasks/2026-12-04-w1-gravity-ui-external-https-policy-proxy.md) | Noyau politique URL (`validate_target_url`, `UiSession.url_scope`) & proxy TLS lecture seule (`_PinnedHTTPSConnection`, CSP/deflate/cookies, redirections bornées) |
| `TASK-UI-08` | `2` | `gravity-ui` | [`2026-12-04-w2-gravity-ui-mcp-studio-cli-docs.md`](../tasks/2026-12-04-w2-gravity-ui-mcp-studio-cli-docs.md) | Intégration MCP (`server.py`, `tools_schema.py`), badge Studio `Externe · Lecture seule`, CLI `inspect-url`, règles/docs & tests offline |
