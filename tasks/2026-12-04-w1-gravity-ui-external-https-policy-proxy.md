# Task — `gravity-ui` : Noyau politique URL & proxy TLS lecture seule

- **Task ID :** `TASK-UI-07`
- **Spec ID :** `SPEC-UI-02`
- **Spec source :** `specs/2026-12-04-gravity-ui-external-https.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`, `AC-3`
- **Date / Statut :** `2026-12-04` — `ready`
- **Vague :** `1` *(Noyau politique URL & proxy TLS lecture seule)*
- **Nom de vague :** `Noyau politique URL & proxy TLS lecture seule`
- **Dépôt cible :** `gravity-ui` (../gravity-ui)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Étendre le noyau de politique d'URL (`plugin/core/`) et le reverse-proxy (`plugin/proxy/`) de `gravity-ui` afin de prendre en charge :
1. Les URLs locales `https://localhost:<port>` (en plus de `http://localhost:<port>`) ;
2. Les sites publics `https://...` en **lecture seule stricte** (`GET`/`HEAD` uniquement, zéro transfert/persistance de cookies), tout en maintenant un blocage fail-closed contre le SSRF vers les IPs privées/LAN, les métadonnées cloud (`169.254/16`, `fe80::/10`), les schémas `http://` publics en clair et le DNS rebinding.

## Décisions figées
- `validate_loopback_url()` reste strictement rétro-compatible (`http` loopback uniquement avec port explicite) ; le nouvel enpoint d'entrée est `validate_target_url()`.
- `LoopbackTarget` reçoit `scope: str = "loopback"` et la propriété `is_external` (`self.scope == "external"`), avec alias `ProxyTarget = LoopbackTarget` et `UrlPolicyError = LoopbackPolicyError`.
- `_PinnedHTTPSConnection` ouvre la socket TCP vers l'IP pré-validée (`resolved_ips[0]`) puis applique `ssl_context.wrap_socket(..., server_hostname=target.host)`. Sur `scope == "external"`, vérification TLS stricte (`ssl.create_default_context()`, `check_hostname=True`) ; sur `scope == "loopback"`, certificat auto-signé toléré localement.
- Sur `scope == "external"` : méthodes hors `GET`/`HEAD` rejetées en `405 Method Not Allowed`, en-têtes `Cookie`/`Authorization`/`Proxy-Authorization`/`Origin`/`Referer` supprimés en sortie, `Set-Cookie` et `Strict-Transport-Security` supprimés en réponse, redirections `3xx` revalidées et suivies côté serveur sur `GET`/`HEAD` (`MAX_EXTERNAL_REDIRECTS = 5`, confinement strict `external -> external HTTPS`, jamais vers `http://` ou loopback/LAN).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/core/url_policy.py` *(code)*
  - `plugin/core/models.py` *(code)*
  - `plugin/core/__init__.py` *(code)*
  - `plugin/proxy/html_injector.py` *(code)*
  - `plugin/proxy/loopback_proxy.py` *(code)*
  - `tests/test_url_policy.py` *(test, non-code)*
  - `tests/test_url_policy_and_proxy.py` *(test, non-code)*
  - `tests/test_models_and_ux_pin.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5`)*
- **Exclu :** `plugin/mcp/*`, `plugin/scripts/*`, `plugin/rules/*`, `plugin/skills/*`, `README.md`, `AGENTS.md` *(traités en Vague 2 `TASK-UI-08`)*.

## Ancres exactes
- `plugin/core/url_policy.py::LoopbackTarget (~L17-L28)` — ajouter `scope: str = "loopback"`, propriété `is_external`, alias `ProxyTarget` et `UrlPolicyError`.
- `plugin/core/url_policy.py::validate_target_url` — valider loopback `http`/`https` (port explicite en `http`, port explicite ou `443` en `https`) et domaines publics `https` (FQDN DNS non-IP littérale, port explicite ou `443`, toutes IPs résolues `is_global` strict, rejet `.local`/`.internal`/`.localhost` non-loopback, IPv4-mapped `::ffff:`, zones `%`, userinfo `@` et DNS rebinding mixte). Conserver `validate_loopback_url (~L93-L138)` inchangé en comportement.
- `plugin/core/url_policy.py::validate_redirect_location (~L141-L149)` — ajouter `allow_external_https: bool = False` (ou dériver du scope de `base_url`) pour confiner `loopback -> loopback` et `external -> external HTTPS` uniquement.
- `plugin/core/models.py::UiSession (~L144-L234)` — ajouter `ALLOWED_URL_SCOPES: tuple[str, ...] = ("", "loopback", "external")` et le champ `url_scope: str = ""` validé dans `__post_init__` et géré dans `to_dict()` / `from_dict()`.
- `plugin/core/__init__.py (~L26-L57)` — exporter `ALLOWED_URL_SCOPES`, `ProxyTarget`, `UrlPolicyError`, `validate_target_url`.
- `plugin/proxy/html_injector.py::STRIPPED_SECURITY_HEADERS (~L21-L24)` — ajouter `"strict-transport-security"`.
- `plugin/proxy/html_injector.py::rewrite_csp_header (~L55-L99)` — supprimer également `"upgrade-insecure-requests"` et `"block-all-mixed-content"` en plus de `"frame-ancestors"`.
- `plugin/proxy/html_injector.py::process_upstream_response (~L133-L205)` — supporter `deflate` (`zlib.decompress`, zlib & raw `-zlib.MAX_WBITS`) en plus de `gzip`/`x-gzip`, et `strip_set_cookie: bool = False` pour retirer `Set-Cookie` sur cible externe.
- `plugin/proxy/loopback_proxy.py::_handle_upstream_relay (~L266-L359)` & `LoopbackProxyServer (~L366-L443)` — implémenter `_PinnedHTTPSConnection(HTTPSConnection)`, injection optionnelle de `resolver` / `ssl_context` pour tests offline, rejet `405` hors `GET`/`HEAD` sur externe, filtrage des en-têtes sensibles, `strip_set_cookie=True`, et suivi borné des redirections externes `3xx` (`MAX_EXTERNAL_REDIRECTS = 5`, revalidation `validate_redirect_location` à chaque saut).
- `tests/test_url_policy.py`, `tests/test_url_policy_and_proxy.py`, `tests/test_models_and_ux_pin.py` — tests unitaires 100 % hors ligne (DNS resolver mocké, serveur HTTPS loopback local de test).
- `CHANGELOG.md` — entrée `[Unreleased]` en worktree.

## Invariants à respecter
- Branche `dev` uniquement (exécution en worktree isolé, aucun commit/push/tag par le worker).
- 100 % stdlib Python 3.10+, `< 800` lignes par fichier `.py`, UTF-8 sans BOM, LF.
- Zéro dépendance réseau ou DNS réel dans les tests unitaires.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `validate_target_url()` accepte `http`/`https` loopback et `https` public FQDN, et rejette fail-closed `http` public, LAN, metadata cloud, IP littérales publiques, IPv4-mapped et DNS rebinding.
- [ ] `LoopbackProxyServer` relaie `https` local et `https` externe en TLS épinglé, applique la lecture seule (`405` hors `GET`/`HEAD`, sans cookies/`Set-Cookie`), décompresse `gzip`/`deflate`, sanitize CSP (`upgrade-insecure-requests`, `block-all-mixed-content`, `frame-ancestors`) et suit `<= 5` redirections `external -> external HTTPS`.
- [ ] `UiSession.url_scope` est validé et rétro-compatible dans `models.py`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
