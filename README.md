# OAN Messaging console

A staff console that lists every message sent through
[oan_messaging_service](https://github.com/Centre-for-Open-Societal-Systems/oan_messaging_service),
newest first, with the callbacks received for each message and the provider
attempts. Click a row for the full detail and the callback timeline.

It shows message **metadata only**: the service never stores message text, so
the console cannot show it, and recipients arrive already masked. Telegram
messages have no delivery receipts and are shown as such.

Next.js 16 (standalone server) with its own backend-for-frontend (Elysia,
mounted under `/api`), Tailwind v4, Radix, lucide and Geist.

## Security

- Staff sign in through the registry IAM (cookie session) and need the
  Keycloak client role `Messaging Viewer` on the client `oan-messaging-ui`.
- The browser never talks to the messaging service. The BFF calls it with a
  reader token (`MESSAGING_API_TOKEN`) held on the server; the token is never
  sent to the browser or logged.
- The BFF forwards only the documented filters (channel, status, caller,
  purpose, source_reference, limit, cursor) and answers with
  `Cache-Control: no-store`.

## Run locally

```bash
npm ci
cp .env.example .env.local     # then edit
npm run dev
```

For UI work without IAM or a messaging service, set `AUTH_ENABLED=false` and
`MESSAGING_API_MOCK=1`: a few built-in sample messages (with callbacks) are
served. The mock is ignored in production builds (`NODE_ENV=production`).

Checks (what CI runs): `npm run lint`, `npm run typecheck`, `npm test`,
`npm run build`; or `bash ci/run-isolated.sh` for the same inside Docker.

## Configuration

| Variable | Required | Meaning |
| --- | --- | --- |
| `MESSAGING_API_URL` | yes (not with mock) | Base URL of the messaging service, e.g. `http://oan-messaging-api` |
| `MESSAGING_API_TOKEN` | yes (not with mock) | Reader token of this console; server side only |
| `MESSAGING_API_MOCK` | no | `1` with `AUTH_ENABLED=false`: built-in sample data, never in production |
| `PUBLIC_URL` | yes | Public origin of the console; login return URLs, canonical host |
| `IAM_URL` | yes | The registry IAM (staff portal API) |
| `LOGIN_PROVIDER_ID` | no | IAM login provider; discovered when empty |
| `MESSAGING_CLIENT_ID` | no | Keycloak client and IAM application mnemonic, default `oan-messaging-ui` |
| `MESSAGING_ROLE` | no | Client role that grants access, default `Messaging Viewer` |
| `MESSAGING_CLIENT_SECRET` | iam/ scripts only | Secret of that client; the server does not read it |
| `COOKIE_DOMAIN` | no | Domain IAM scopes its session cookies to |
| `OIDC_LOGOUT_URL`, `OIDC_CLIENT_ID` | no | End the Keycloak session when IAM cannot |
| `SESSION_CACHE_SECONDS` | no | How long a validated session is trusted, default 60 |
| `AUTH_ENABLED` | no | `false` only for local UI work |
| `STAFF_PORTAL_URL` | no | Header link to the staff portal |

## Layout

| Path | What it is |
| --- | --- |
| `app/`, `proxy.ts` | Pages, auth routes, and the session/role gate for every request |
| `components/messages/` | The console: filter bar, table, detail dialog, data hook |
| `components/ui/` | Small UI primitives |
| `server/` | BFF (`app.ts`), query whitelist, messaging API client, mock, auth, config |
| `lib/messages.ts` | Types of the messaging API list response |
| `iam/` | Keycloak setup, IAM registration (tile, permission, role) and smoke check |
| `ci/`, `scripts/ci/`, `Jenkinsfile`, `init.yaml` | Validation, image naming, build and publish |
| `docs/` | Architecture, deployment and CI notes |

See [docs/architecture.md](docs/architecture.md), [docs/deployment.md](docs/deployment.md)
and [docs/ci.md](docs/ci.md).

## From develop to staging

A develop build publishes the image and pins it for New Dev in oan-helm. To move it to staging, run **Promote branch**
in Actions and choose `develop to staging` ([promote button](#promote-button)). The button checks the develop commit and
moves `staging` directly to that commit, without a pull request or a merge commit. GitHub starts no workflow for the
move; the commit keeps the green checks it already has. A push to `staging` still starts Jenkins, which pins New Dev's
image into oan-helm's staging values when the source commit matches; `oan-helm-staging-commons` then delivers it.

## Branches, environments and promotion

| Branch | Purpose | Deploys to |
| --- | --- | --- |
| `develop` | Integration branch. Every change is a pull request into `develop`. | New Dev |
| `staging` | What runs on staging. Changes only through the promote button. | staging |
| `main` | Released code; release tags are cut here. | (release) |

1. Branch from `develop` (`feat/...`, `fix/...`, `ci/...`, `docs/...`) and open the pull request against `develop`. Merge once the checks are green and the change is reviewed.
2. The merge builds and delivers to New Dev automatically.
3. **Promotion:** in Actions, choose **Promote branch** and `develop to staging`. It moves `staging` directly to the checked `develop` commit, without a pull request or a merge commit, and refuses if `staging` has commits `develop` lacks. GitHub starts no workflow for the move; the commit keeps its green checks from `develop`. A push to `staging` still starts Jenkins, which pins New Dev's image into oan-helm's staging values when the source commit matches. After the move, the button raises the patch version in `init.yaml` on `develop` when it still matches the version promoted to staging, then dispatches `checks.yml` for the version commit.
4. Never commit to `staging` directly. A fix goes into `develop` first and is promoted.
5. Release: after staging sign-off, choose **Promote branch** with `staging to main`. It checks the staging commit and moves `main` directly to it, without a pull request or a merge commit; GitHub starts no workflow for the move. Then tag the release.

Requested protection (set by an organisation admin): on `develop` no force push and no deletion, but no required pull request or checks, because the promote button commits the new version there; on `staging` and `main` the commit status `promotion` from GitHub Actions required, no force push and no deletion, but no required pull request, because the promote button moves them directly. The default branch should be `develop`.

**This repository**

- Jenkins job: Oan Services » Messaging » oan_messaging_ui
- `develop`: builds `eoan/oan_messaging_ui/oan-messaging-ui` and pins it in oan-helm's dev values; oan-helm-dev-commons delivers it to New Dev
- `staging`: pins the image New Dev ran into oan-helm's staging values when `staging` holds exactly the code it was built from; oan-helm-staging-commons delivers it
- Versions: `eoan/<repo>/<image>:<version>-develop.<build>` (the image tag equals the chart version where there is a chart); tags are immutable, so the version is raised whenever the Jenkins job is recreated

### Promote button

In Actions, run **Promote branch** and choose `develop to staging` or `staging to main`; no pull request number is
needed. It checks that the source commit is green and moves the target branch directly to that commit, without a pull
request or a merge commit. It never forces. GitHub starts no workflow for the move, and the moved commit keeps the green
checks it already has from `develop`.

- It refuses when a check of that commit is missing, running or red, and names it.
- It refuses when the target branch has commits that the source branch lacks, and lists them. Merge the target branch
  back into the source branch first, with a merge commit.
- With nothing to promote it says so and ends green. A new version number alone is nothing to promote.
- After `develop to staging`, when `init.yaml` still has the version promoted to `staging`, it raises the patch number
  with one commit on `develop` and dispatches the checks in `PUSH_CHECKS` for that version commit. A number that already
  differs from the one on `staging` stays. `staging to main` changes no number.
- It ends red when `staging` moved but the number could not be raised, and says so. Run it again: when `staging` has the
  same number as `develop`, it only raises the number.
- When all checks are green, and right before the move, it sets the commit status `promotion` on that commit. A rule on
  `staging` and `main` can require this status from GitHub Actions, and forbid force pushes and deletion.
- The move starts no GitHub workflow that runs on a push. The checks of the moved commit are the ones it already has.
- GitHub shows the button only when `promote.yml` is on the default branch.
