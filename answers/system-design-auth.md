# Authentication / SSO — system design outline

**Prompt:** Design **login + SSO** for several first-party apps (web + mobile): users sign in once, APIs authorize requests, logout and “disable this user” take effect fast.

**Not** [system-design-payment.md](system-design-payment.md) (money + idempotency). **Not** [system-design-webhook.md](system-design-webhook.md) (outbound HMAC). Identity flavor: [../companies/okta.md](../companies/okta.md). OWASP [Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html); OAuth [RFC 6749](https://www.rfc-editor.org/rfc/rfc6749); OIDC [Core](https://openid.net/specs/openid-connect-core-1_0.html).

## Requirements (clarify first)

| Functional | Non-functional |
| --- | --- |
| Register / login / MFA / logout | Login p99 small; authz on every API cheap |
| SSO across apps; “login with company IdP” optional | Compromise: revoke in seconds, not at JWT expiry only |
| Sessions for browsers; tokens for APIs / mobile | Rotate keys; audit auth events |
| Password change, disable user, session list | No plaintext passwords; hashed + salted (or a KMS-backed IdP) |

Out of v1 unless asked: full CIAM product, social-login N providers deep-dive, passwordless-only, fine-grained ReBAC.

## Name the jobs (do not mash the acronyms)

| Term | Job |
| --- | --- |
| **Authentication** | Who is acting |
| **Authorization** | Whether this action is allowed |
| **OAuth 2.0** | Delegated **access** to an API — not login by itself |
| **OIDC** | Identity layer on OAuth: **ID token** + UserInfo |
| **Session** | Server-side login state; browser holds an **opaque** ID |
| **JWT** | Signed claims format — decoding is **not** verification |

## High-level — central IdP, apps as clients

```
Browser / app → RP (your app)
  redirect /authorize?client_id&redirect_uri&scope&state&nonce&code_challenge
IdP: authenticate (password + MFA), set **IdP session cookie**,
     return one-time **authorization code**
RP token endpoint: code + code_verifier (+ client secret if confidential)
  → ID token (RP only) + access token (APIs) + refresh (IdP store)
API: verify access token (JWKS or introspection), then **app policy**
```

OIDC: the RP verifies the **ID token** (iss, aud = this client, exp, nonce). APIs must **not** accept the ID token as an access token.

## Deep dives

### Browser session vs JWT access

**First-party web:** prefer **server session** (opaque cookie: `Secure`, `HttpOnly`, `SameSite`). OWASP: session ID is as strong as the login method; **regenerate ID at login** (fixation). Idle + absolute timeouts; logout **destroys** the server record.

**APIs / mobile / SPA talking to APIs:** short-lived **access** tokens (minutes). JWT + cached **JWKS** avoids a hop on every call; **opaque** + introspection wins when you need instant revoke without a denylist. Refresh tokens live in the **IdP**; rotate on use; reuse detection = theft.

### Authorization code + PKCE

Implicit grant and resource-owner password are **legacy / must-not** (RFC 9700). Public clients **MUST** use PKCE ([RFC 7636](https://www.rfc-editor.org/rfc/rfc7636)): `S256` challenge, verifier only at the token endpoint. Confidential clients should too — it blocks code injection. `state` (or PKCE) binds CSRF; OIDC `nonce` binds the ID token to this request.

### Logout, disable, stolen token

Logout: kill IdP session + RP session; delete refresh. JWT access still works until **exp** unless you (1) keep TTL tiny, (2) push `jti` to a **revocation set** APIs poll, or (3) use opaque tokens. Disable-user: same path plus authentication refuses new codes. Password change: regenerate sessions (OWASP privilege-change rule).

## Common mistakes

- “We use JWT” with no iss/aud/exp/alg allowlist — `none` / wrong audience.
- Sending the **ID token** to APIs.
- Week-long access JWTs and no revoke story.
- Skipping PKCE on mobile; custom URL schemes without claimed HTTPS redirect.
- Session cookie without HttpOnly, or not rotating the ID at login.

## Sources

- [RFC 6749 — OAuth 2.0](https://www.rfc-editor.org/rfc/rfc6749) — accessed 2026-12-15
- [RFC 7636 — PKCE](https://www.rfc-editor.org/rfc/rfc7636) — accessed 2026-12-15
- [RFC 9700 — OAuth 2.0 Security BCP](https://www.rfc-editor.org/rfc/rfc9700) — accessed 2026-12-15
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — accessed 2026-12-15
- [Session Management — OWASP Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — accessed 2026-12-15
- [OAuth2 — OWASP Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OAuth2_Cheat_Sheet.html) — accessed 2026-12-15
