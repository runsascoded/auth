# Open broker: any verified email, several callback domains

Status: proposed 2026-12-25, from the `~/c/awair` session. First deployment: RAC's broker at `auth.rbw.sh`. Changes 1 and 2 are implemented (`broker/src/domains.ts`; first on branch `rac`, then adapted for OA so that open mode takes an explicit `*`); 3 is per-org operations.

## Why

`broker/` assumes one organization: Google sign-in is restricted to `WORKSPACE_DOMAIN` (the `hd` parameter and claim, `domainPolicy`), and callbacks to one `CLIENT_REDIRECT_DOMAIN`. That fits OA and HCCS, whose users are staff.

A personal fleet is different. Ryan's sites (rbw.sh, air.rbw.sh, watchy.rbw.sh, disk.rbw.sh, r2.rbw.sh, more to come) want sign-in from anyone with a verified email: friends and family, people requesting access to a gated view, users of verified-only features (large downloads, expensive operations, contributions; see [verified-actions]). Today each such site needs its own Google OAuth client, which [`oauth-client-iac`] established can't be created by API. A broker turns that into one manual console step per org, then `oa-client.mjs create … | wrangler secret put` per app, and gives zero-click sign-in across the fleet.

Nothing in the protocol blocks this. The broker already works across registrable domains with top-level redirects (no third-party cookies); the only blockers are the two single-value settings above.

## Changes

1. **Open admission.** `WORKSPACE_DOMAIN = "*"` means "any Google account whose `email_verified` is true": no `hd` parameter or `hd` claim check, and `anyEmailPolicy` in place of `domainPolicy`. Unset or blank is refused (every request fails, as before this change), not read as open: otherwise a dropped or misspelled line would silently open a Workspace's broker to every Google account, as `member`, and any app that takes the broker's word for membership would admit them. The broker still asserts identity only; every app keeps applying its own policy (allowlist, request-access, verified-only scopes). This is the trust boundary [cross-service-sso] already draws ("authentication at OA is not automatic authorization"), and it's why the open mode is safe for a fleet whose apps all authorize. OA's and HCCS's brokers keep `WORKSPACE_DOMAIN` set; nothing changes for them.
   - The pages' copy changes accordingly ("Sign in with Google", no "only <domain> accounts" refusal).
   - Later, optionally: email-code sign-in at the broker (the library's `emailCodeAuth`) for people without a Google account, and phone ([phone-verification]).
2. **Several callback domains.** `CLIENT_REDIRECT_DOMAIN` takes a comma-separated list, as `ADMIN_EMAILS` and `PREVIEW_HOST_SUFFIXES` do, read by `/admin`, the management API and `oa-client.mjs` (the code already passed a list internally). One variable rather than a plural with a fallback; existing single-domain configs are unchanged.
3. **Host naming: `auth.<domain>` for new brokers.** Existing brokers can move with no flag day:
   - Add the new host as a second custom domain on the same Worker, and the new callback to its Google client. The issuer is the request's origin, so both hosts answer, each with its own issuer, and the client registry (D1) is shared.
   - Move apps one at a time by switching `OA_LOGIN_ISSUER`. Each visitor signs in once more on the new host (the broker cookie is host-only).
   - Once no app uses the old host, 308 it to the new one, or drop it. Not before: app backends posting to `/oidc/token` often don't follow redirects.
   - OA: `auth.oa.dev` is the library's public demo, so the demo has to move first (e.g. `demo.auth.oa.dev`). HCCS: one app (odo); cheap. Decide per org.

## RAC deployment

Mirrors HCCS's (`~/c/hccs/auth`, branch `hccs`, a peer of OA's branches kept in step by cherry-picks):

- Worktree `~/c/rac/auth`, branch `rac`, pushed to [runsascoded/auth] (public, like hudcostreets/auth; `rac` is its default branch, remote `r`).
- `broker/wrangler.toml`: name `rac-auth`, RAC's Cloudflare account, route `auth.rbw.sh` (custom domain), D1 `rac-auth`; vars `ORG_NAME = "rbw.sh"`, `WORKSPACE_DOMAIN = "*"`, `ADMIN_EMAILS = "ryan@runsascoded.com"`, `CLIENT_REDIRECT_DOMAIN = "rbw.sh,runsascoded.com"`.
- Google client "RAC Auth (auth.rbw.sh)" in GCP project `runsascoded`, redirect `https://auth.rbw.sh/auth/google/callback`. The consent screen must be **External** and **In production**: "Testing" status admits only listed test users, with 7-day grants. `openid email profile` are non-sensitive scopes, so publishing needs no Google verification review.
- First clients, in order: air.rbw.sh (awair; its worker gate currently signs in with Google directly, so it switches to the broker relying-party routes), disk.rbw.sh and r2.rbw.sh (disky, already an oa/auth app with the OA-broker cookies), watchy.rbw.sh, rbw.sh.

## Deployed (2026-12-25)

RAC's broker is live at `https://auth.rbw.sh`: Worker `rac-auth` (first deployed as version `f335416e`), D1 `rac-auth` (`9d42b782-691a-4dc6-9f2b-59c4a36a0d20`, migrations 0001–0011 plus the provider SQL), secrets `SESSION_SECRET`, `OIDC_SIGNING_KEY`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`. Google client "rac-auth (auth.rbw.sh)" in GCP project `runsascoded`, whose consent screen was already External and In production. Deploy token: Cloudflare account token "rac-auth deploy (auth.rbw.sh)", as `CLOUDFLARE_ADMIN_TOKEN` in this worktree's `.envrc`.

That first deploy ran the code as of `7623c84`, the change before OA took it as `6d80915` (which made open mode `WORKSPACE_DOMAIN = "*"`, now set here). Since 2026-12-31 CI deploys it: every push to `rac` runs the tests, then `deploy-broker` in `.github/workflows/ci.yml` (in `broker/`: `pnpm db:remote`, then `pnpm run deploy`). The job is switched on in runsascoded/auth by the repo variable `BROKER_DEPLOY_BRANCH = rac`, with the deploy token as the repo secret `CLOUDFLARE_ADMIN_TOKEN`; OA and HCCS still deploy by hand. The first CI deploy took the Worker from `7623c84` to OA's `f6f98c2`. That brought verified actions (`1ccf23d`; its `migrations/0012_pending_auth_ref.sql` isn't read by `broker/src`, and `pnpm db:remote` just keeps the D1 in step with `migrations/`) and `__Host-` names for the Google sign-in's nonce and hint cookies (`376ee59`). The session cookie (`__Host-oa_login`) and consent cookie (`__Host-oa_preview_ok`) already had those names, so nobody was signed out.

Smoke-checked: the home page is "rbw.sh sign-in"; discovery's issuer is `https://auth.rbw.sh`; `/auth/google/start` redirects to Google with the new client, no `hd`, and `openid email profile`.

First client: `awair` ("Awair dashboard (air.rbw.sh)"), callbacks `https://api.air.rbw.sh/api/auth/oa/callback` and `http://localhost:5151/api/auth/oa/callback`. First interactive sign-in: 2026-12-25 19:47 UTC, ryan@runsascoded.com through air.rbw.sh's CO₂ gate (one `signin` in `access_log`, one spent code).

Second client (2026-12-26): `disk-tree` ("disky (disk.rbw.sh)"), callbacks `https://disk.rbw.sh/auth/oa/callback`, `https://dev.disk.rbw.sh/auth/oa/callback` (Pages project `disk-tree-dev`, same client and secret) and `http://localhost:3263/auth/oa/callback`. disky deployed it at `a43a18cbb` with `OA_LOGIN_ISSUER = "https://auth.rbw.sh"`, `OA_LOGIN_CLIENT_ID = "disk-tree"` and `OA_LOGIN_NAME = "rbw.sh"` (the button reads "Sign in with rbw.sh"). In the same browser as the awair sign-in, one click on that button on each host signed in as ryan@runsascoded.com with no broker or Google page shown: two more spent codes (about 17:10 and 17:12 UTC) and no new `signin` in `access_log`, so the broker reused its session. disky's own policy still decides who gets in: `site/functions/auth/oa.test.ts` pins that an unlisted gmail.com address reaching it through this broker lands on `/?denied=` with no session. `disk-tree.pages.dev` and its per-deploy hosts can't be registered (outside `CLIENT_REDIRECT_DOMAIN`), so a signed-out visit there gets the broker's "redirect_uri is not registered" page; nobody uses those hosts.

Still to check below: a gmail.com account through the broker, a refused unverified email, and zero-click proper. The disky check above took one click, since that browser already had disky sessions and its silent `prompt=none` attempt never fired, and both apps are under rbw.sh, not on different registrable domains. A live zero-click check needs a browser signed in at air.rbw.sh with no disk.rbw.sh session (disky's `silentSignIn.test.ts` covers the code path); the cross-domain one needs a client under runsascoded.com.

The `runsascoded` project's consent-screen branding, shared by every client in it (awair-serve, disk-tree m3, this one), is now app name "rbw.sh" and home page `https://rbw.sh` (was "disk-tree m3" / disk.rbw.sh). The console says branding is shown to users only once Google verifies it ("Verify branding"), not done.

## Next (RAC)

- Register the next clients as their apps adopt `oa-login` with `OA_LOGIN_ISSUER = "https://auth.rbw.sh"`. Of the rest, none has a sign-in to port yet: r2.rbw.sh is public (`AUTH_MODE = "public"`), watchy.rbw.sh has no gate of its own, and rbw.sh has no site (MX records only).
- Optional: "Verify branding" with Google; delete the unused "awair-serve (air.rbw.sh)" client in GCP project `runsascoded`.

## Acceptance

- Open mode (`*`): a gmail.com account signs in at the broker and reaches an app; an app whose policy doesn't admit that email refuses it locally (so broker identity alone grants nothing). `email_verified: false` is refused at the broker.
- Workspace mode unchanged: OA's and HCCS's admin tests pass with their configs.
- Unset or blank `WORKSPACE_DOMAIN`: the broker serves nothing (`broker/test/domains.test.ts`).
- Zero click: signed in at app A, app B on another registrable domain (`*.rbw.sh` → `runsascoded.com`) signs in with no page shown.
- Callbacks outside every listed domain are refused by `/admin`, the management API and the CLI.
- Host move: during the dual-host period an app on the old issuer and one on the new both sign in; after the switch, the old host's 308 doesn't break any app.

[`oauth-client-iac`]: done/oauth-client-iac.md
[runsascoded/auth]: https://github.com/runsascoded/auth
[cross-service-sso]: cross-service-sso.md
[verified-actions]: done/verified-actions.md
[phone-verification]: phone-verification.md
