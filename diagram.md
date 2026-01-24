```mermaid
sequenceDiagram
  participant B as Browser
  participant A as App (Express :3001)
  participant HP as Hydra Public (:4444)
  participant HA as Hydra Admin (:4445)
  participant K as Kratos (:4433)

  B->>A: GET / (главная)
  A-->>B: HTML (кнопка Start OAuth)

  B->>A: POST /start-oauth (scope)
  A->>HA: PUT /admin/clients/web (ensureHydraClient)
  HA-->>A: 200 OK
  A->>A: генерит state + PKCE verifier/challenge\nсохраняет в express-session: oauth{state,verifier}
  A-->>B: 302 Redirect -> HP /oauth2/auth?client_id=...&state=...&code_challenge=...

  B->>HP: GET /oauth2/auth (authorize request)
  HP->>B: 302 Redirect -> A /login?login_challenge=...

  B->>A: GET /login?login_challenge=...
  A-->>B: 302 Redirect -> /?login_challenge=...

  B->>A: GET /?login_challenge=...
  A-->>B: HTML Login Form (POST /auth/login)

  B->>A: POST /auth/login (email,password,challenge)
  A->>K: GET /self-service/login/api (получить flow)
  K-->>A: {id: flowId}
  A->>K: POST /self-service/login?flow=flowId (password login)
  K-->>A: {session.identity{id, traits{...}}}
  A->>A: сохраняет userTraits в session (req.session.userTraits)

  A->>HA: PUT /admin/oauth2/auth/requests/login/accept?login_challenge=...
  HA-->>A: {redirect_to: HP /oauth2/auth?...}

  A-->>B: 302 Redirect -> redirect_to (в Hydra)
  B->>HP: GET ... (продолжение authorize)

  HP->>B: 302 Redirect -> A /consent?consent_challenge=...

  B->>A: GET /consent?consent_challenge=...
  A->>HA: GET /admin/oauth2/auth/requests/consent?consent_challenge=...
  HA-->>A: requested_scope, audience, etc
  A->>A: берёт userTraits из session
  A->>HA: PUT /admin/oauth2/auth/requests/consent/accept?consent_challenge=...
  Note over A,HA: кладёт userTraits в session.id_token и session.access_token\n(твои claims: email, name, traits)
  HA-->>A: {redirect_to: REDIRECT_URI (A /callback?code=...&state=...)}

  A-->>B: 302 Redirect -> A /callback?code=...&state=...
  B->>A: GET /callback?code=...&state=...
  A->>A: проверяет state из session.oauth

  A->>HP: POST /oauth2/token (grant_type=authorization_code, code, code_verifier)\n+ Basic auth client_id/secret
  HP-->>A: {access_token, id_token, refresh_token, scope, expires_in}
  A->>A: сохраняет token в session (req.session.token)\nудаляет session.oauth
  A-->>B: 302 Redirect -> /
  B->>A: GET /
  A-->>B: HTML "You are logged in" + показывает токены/claims
```
