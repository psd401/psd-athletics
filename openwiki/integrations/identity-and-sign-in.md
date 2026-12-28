---
type: integration
title: Identity, sign-in and sessions
description: How Athletics Studio signs people in with Better Auth and Google limited to the psd401.net domain, how the domain rule is enforced at three points, how the local-only development sign-in is gated, how sessions guard Studio pages and APIs, and how the OAuth and MCP resource settings sit at the boundary.
tags: [authentication, better-auth, google-oauth, sessions, domain-restriction, oauth, mcp, dev-sign-in]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:16:14.982Z
sources:
  - id: openwiki-source-2bebf081ade4d8a6a508e327
    resource: repo://app/connect/page.tsx
  - id: openwiki-source-3e96eb3f64ceeca8c914fb05
    resource: repo://app/mcp/route.ts
  - id: openwiki-source-1d7f0a25e1ca953b5bdaa4a1
    resource: repo://app/sign-in/page.tsx
  - id: openwiki-source-013311f0529f2129ff102baf
    resource: repo://app/studio/layout.tsx
  - id: openwiki-source-e663425dcf4ede2222b5f308
    resource: repo://app/studio/photos/%5Bid%5D/upload/route.ts
  - id: openwiki-source-bc0741f4f24016d50740527e
    resource: repo://app/studio/post/submit/route.ts
  - id: openwiki-source-b88f05a67b8a24b17755e715
    resource: repo://docs/MCP.md
  - id: openwiki-source-3ece8b375c02eb41cadf64c6
    resource: repo://e2e/mcp.spec.ts
  - id: openwiki-source-8505c4ede282a39f4e898e17
    resource: repo://e2e/smoke.spec.ts
  - id: openwiki-source-9ce8bad17235eedde1e124e7
    resource: repo://lib/auth/dev.test.ts
  - id: openwiki-source-eab35248871987d603d536f5
    resource: repo://lib/auth/dev.ts
  - id: openwiki-source-583142f07e97ad44439b4677
    resource: repo://lib/auth/domain.test.ts
  - id: openwiki-source-431974dd71e3febe1360cc08
    resource: repo://lib/auth/domain.ts
  - id: openwiki-source-86aa175f577ba122d731e5a2
    resource: repo://lib/auth/oauth-flow.test.ts
  - id: openwiki-source-dac2c020a8fb1330f5211197
    resource: repo://lib/auth/oauth-flow.ts
  - id: openwiki-source-a8c60518347733e41e772b5f
    resource: repo://lib/auth/redirect.ts
  - id: openwiki-source-7296171e7c0077d963018378
    resource: repo://lib/auth/server.test.ts
  - id: openwiki-source-591616764bfbad75d0eb11e7
    resource: repo://lib/auth/server.ts
  - id: openwiki-source-f33974e50fb6dbaad3ca922a
    resource: repo://lib/studio/context.ts
  - id: openwiki-source-e956602b374be746c587ecf6
    resource: repo://lib/studio/people.ts
  - id: openwiki-source-5e753d9d77984cb67aae1517
    resource: repo://playwright.config.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:16:14.982Z" }
---

# Identity, sign-in and sessions

Athletics Studio lets people in through Better Auth with Google, and only accepts a verified `psd401.net` address. Sign-in, session creation and the OAuth authorization used by AI assistants all pass through one Better Auth instance built in `lib/auth/server.ts`. The domain rule lives in one function, `isDistrictAccount`, and is applied again at two other points so that a single missed check cannot admit an outsider. Roles and what a signed-in person may do are covered in [Roles, permissions and privacy](../domain/roles-permissions-privacy.md); this page covers only how a person becomes a signed-in identity.

## Responsibilities and entrypoints

| Piece | Where | Responsibility |
|---|---|---|
| Better Auth instance | `createAuth` and `getAuth` in `lib/auth/server.ts` | Builds the auth object once per process with the Drizzle adapter, the Google provider, the domain hooks, the `jwt` and `mcp` plugins, and cookie handling. |
| Domain rule | `isDistrictAccount` and `DISTRICT_DOMAIN` in `lib/auth/domain.ts` | Pure check: verified email, exact `psd401.net` domain, and a Google `hd` claim that is absent or `psd401.net`. |
| Sign-in page | `app/sign-in/page.tsx` | Shows the Google button, the local-only development panel when enabled, and the domain error message. Runs the server actions that start Google or development sign-in. |
| Auth handler | `app/api/auth/[...all]/route.ts` | Mounts Better Auth's HTTP routes under `/api/auth`, including the Google callback and the OAuth endpoints such as `/api/auth/oauth2/authorize`. |
| Current person | `currentPerson` in `lib/auth/server.ts` | Returns the signed-in user for Server Components and actions, or null. |
| Studio guard | `requireStudio` in `lib/studio/context.ts`, called from `app/studio/layout.tsx` | Redirects signed-out visitors to `/sign-in?next=...` and loads the actor for the session user. |
| Development sign-in | `lib/auth/dev.ts` | Gate `devSignInEnabled`, the made-up people, and the seeding of their password accounts. |
| OAuth helpers | `lib/auth/oauth-flow.ts`, `lib/auth/redirect.ts` | Carry a signed authorization request through sign-in, and restrict post-sign-in redirects to Studio paths. |

## The domain rule

`isDistrictAccount` returns true only when all of the following hold:

- The email is verified (`emailVerified` is exactly `true`) and is a string.
- The address has exactly one `@`, a non-empty local part, and the domain is exactly `psd401.net` after trimming and lower-casing. Subdomains, look-alike domains such as `psd401.net.evil.com` or `evilpsd401.net`, and addresses with a second `@` are rejected.
- When Google sends a hosted-domain (`hd`) claim, that claim must also be `psd401.net`. A missing `hd` is accepted by this function; the Google provider itself is configured to request `psd401.net` (see below).

The rule is applied at three points:

1. **Google sign-in (`user.validateUserInfo`).** On each Google sign-in, Better Auth passes the provider's email, verification flag and `hd` claim. A failure returns the error `district_account_required`.
2. **Session creation (`databaseHooks.session.create.before`).** Before any session is created, the hook reads the person row by user id and runs the same check on the stored email and verification flag. A failure throws a `FORBIDDEN` error with the same message. This check also covers the development sign-in path.
3. **Provider request.** The Google provider is configured with `hd: psd401.net` and `prompt: "select_account"`, so Google shows Workspace accounts for the district and the user picks one.

Because the session hook checks the stored person row, a row whose email is not verified cannot receive a session even if the provider later reports otherwise.

## Google sign-in flow

Google is the only production sign-in method. The sign-in page shows the button, and the button is disabled when `googleConfigured()` is false. That function requires both `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` to be set; otherwise the Google provider is left out of the configuration. The OAuth client is created outside this repository, and its credentials are supplied through environment variables. The repository stores neither the client ID nor the secret, and this page records no values.

The button runs the `signInWithGoogle` server action. The action asks Better Auth for a Google sign-in URL with a callback URL, then redirects the browser to Google. The callback URL is either the authorization path for an AI assistant (when a verified signed request is pending) or the Studio path chosen by `safeNext`.

```mermaid
sequenceDiagram
  participant P as Person browser
  participant SI as Sign-in page
  participant BA as Better Auth under api auth
  participant G as Google
  participant DC as Domain check
  participant DB as Session store
  P->>SI: Open sign-in with next path
  SI->>BA: signInSocial for google with callback URL
  BA-->>SI: Google authorization URL
  SI-->>P: Redirect to Google
  P->>G: Pick a Workspace account
  G-->>BA: Callback with verified profile
  BA->>DC: validateUserInfo on email, verified flag and hd
  alt not a district account
    DC-->>P: Redirect to sign-in with district_account_required
  else district account
    BA->>DB: Create session after person row check
    DB-->>BA: Session stored
    BA-->>P: Redirect to callback URL
  end
```

The diagram shows the path for a successful or refused Google sign-in. Errors from Better Auth are sent to `/sign-in` through `onAPIError.errorURL`, and the page maps the `district_account_required` code to the district-only message.

### Accounts added before their first sign-in

Staff administration can add a person by district address before that person has ever signed in. The person row is created with `emailVerified: false`. Account linking is enabled with `requireLocalEmailVerified: false`, so the first Google sign-in links to that existing row; Google's verification then makes the address verified, and `validateUserInfo` still checks the domain. Email sign-up is disabled (`disableSignUp: true`), so a person row can only come from an administrator or from a Google sign-in.

## Sessions and the Studio guard

A session is a Better Auth session stored through the Drizzle adapter, with the person table as the user table. The session is created only after the domain hook passes.

- `currentPerson()` reads the request headers first, then gets the auth instance and calls `auth.api.getSession`. The request is read first so that the route is dynamic before the auth instance, which needs runtime secrets, is created.
- `requireStudio` performs the same session lookup. With no session it redirects to `/sign-in?next=<path>` and returns nothing. With a session it loads the actor for the session user's id. Every Studio page reaches this through `app/studio/layout.tsx`.
- Some route handlers check the session directly and redirect with status 303 when there is none, for example the photo upload and post submit routes.
- Sign-out is a server action in the Studio layout that calls `auth.api.signOut` and redirects to `/sign-in`.
- `safeNext` accepts only `/studio` or a path under it, falling back to `/studio`. This keeps the sign-in page from being used as an open redirect.

## Development sign-in

Password sign-in exists only for development and end-to-end runs. `devSignInEnabled()` is true only when all of these hold:

- `ATHLETICS_DEV_SIGN_IN` is exactly `1`;
- neither `DATABASE_URL` nor `DATABASE_HOST` is set;
- the host of `BETTER_AUTH_URL`, defaulting to `http://localhost:3000`, is `localhost` or `127.0.0.1`.

The setting is read once when `createAuth` runs. Email and password sign-in is enabled only when `devSignInEnabled()` is true, and `disableSignUp` is always true. The unit tests check the gate for a set database URL, a set database host, a public host name, and the value `true` instead of `1`; each case returns false.

When the gate is on, the sign-in page shows a "Local development only" panel with the made-up people from `devPeople`. The server action `signInAsDevPerson` repeats the gate and accepts only an email that matches one of those people, then signs in with the fixed local password `local-dev-only`. That value is a test value that works only against the in-memory database. The made-up people are seeded by `seedDevPeople` into the in-memory database only. Their addresses are on `psd401.net`, and they go through the same session-creation hook as everyone else, so the domain rule still applies to them.

Dev sign-in never grants production access. It needs the local URL and the absence of a database URL or host, and it creates no accounts in a real Postgres database. The Playwright configuration sets `ATHLETICS_DEV_SIGN_IN` to `1` for end-to-end runs. The [Roles, permissions and privacy](../domain/roles-permissions-privacy.md) page covers what the seeded roles can do.

## OAuth and MCP at the boundary

The `mcp` plugin in `createAuth` makes Studio an OAuth 2.1 authorization server for AI assistants, with the `jwt` plugin supplying signed tokens. Its configuration sets the boundaries:

- `loginPage` is `/sign-in` and `consentPage` is `/connect`, so an assistant's request goes through the same Google sign-in and then to a consent screen.
- `resource` is `mcpResource()`, which is the base URL with `/mcp` appended. Access tokens are bound to that resource.
- Dynamic client registration (RFC 7591) is allowed, including without authentication. Registering grants nothing: the person still signs in and allows the assistant on `/connect`.

The MCP route checks each bearer token with `requireMcpAuth` against this resource, and answers unauthenticated requests with a challenge that points clients to the protected-resource metadata. Full tool behavior and the consent and revocation rules are in [Studio agents and MCP server](mcp-server-and-agents.md).

Two helpers keep the assistant flow safe:

- `verifiedOAuthQuery` accepts the signed authorization query only when `verifyOAuthQueryParams` confirms its signature with the auth secret. The sign-in page and the `/connect` page both use it, and `/connect` returns not found for an unsigned or unknown request.
- `authorizePath` rebuilds the authorization URL without the signature fields (`sig`, `exp`, `ba_iat`, `ba_pl`, `ba_param`) and without a `prompt=login` that the person has just satisfied. The authorization endpoint then re-checks the client, redirect URI and PKCE, so this path does not create an open redirect.

## Configuration and operations

| Setting | Effect |
|---|---|
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Both required to enable Google sign-in. Supplied from outside the repository. |
| `BETTER_AUTH_SECRET` | Secret used for sessions and signed OAuth queries. Read at runtime; not stored in the repository. |
| `BETTER_AUTH_URL` | Base URL for callbacks and the MCP resource. Defaults to `http://localhost:3000`. |
| `ATHLETICS_DEV_SIGN_IN` | Set to `1` to allow development sign-in, subject to the gate above. |

Without the Google variables the sign-in page still renders, shows a notice that sign-in is not set up on the server, and keeps the Google button disabled. The Google OAuth client is requested from Technology Services.

## Tests that matter

- `lib/auth/domain.test.ts` covers the domain rule: accepted district addresses, rejected look-alikes and subdomains, unverified addresses, a non-district `hd`, and missing email.
- `lib/auth/server.test.ts` covers session creation for a verified district person, refusal for an outside or unverified person, the Google `validateUserInfo` results, and the account-linking settings.
- `lib/auth/dev.test.ts` covers the development gate.
- `lib/auth/oauth-flow.test.ts` covers rebuilding the signed query, stripping signature fields, and reading the next URL.
- The end-to-end sign-in and MCP specs exercise the redirect to `/sign-in`, the district-only error, the development panel, and the OAuth authorize and consent flow.

Run the unit tests for this area with `bun run test lib/auth`.
