# Agents and service principals

A principal is a non-human identity that calls APIs through the Proxy with its
own secret references, never a key. Terms are in `references/concepts.md`,
"Glossary". The contract is the API's own `/openapi.json` (tag Principals and
Workload identity providers); this page is what an agent must get right.

| | Agent (`kind: attached`) | Service principal (`kind: detached`) |
|---|---|---|
| Belongs to | One person, its owner | The team; admins manage it |
| Access | At most its owner's, and never past when the owner's ends; on an Endpoint where the owner has personal access, the owner's own secret | Any team access in the catalog an admin grants; never personal secrets |
| Lives | Until deleted, or for `lifespanDays` (1, 7, 30 or 90) chosen at create | Until deleted |
| Signs in with | A key made on its host by a one-time enrollment token | Its platform's OIDC token (Kubernetes, GitHub Actions, GitLab, Google Cloud, any OIDC issuer); no key on disk |
| Its Access Requests go to | Its owner | Every admin |

## Who may call what

Manage principals with the Passport API key, through the Proxy, exactly as in
SKILL.md, "Authenticate". These routes take an API key only: a principal's own
token gets `401`, whatever its role. If `passport whoami` shows you are an
agent or a service principal, you can't manage principals; say so.

| Route under `/public/v1` | Member key | Admin key |
|---|---|---|
| `POST principals` (agent) | For its own person | For any active member with `ownerId` (an org-owned key must pass it), but then without `initialAccess` (`403`, `principal-owner-only:`) |
| `POST principals` (`kind: detached`), `federation-bindings`, `workload-identity-providers` | `403` | Yes |
| `GET principals` (`?kind=attached\|detached`, `?status=active\|suspended`, `?ownerId=me`, cursor paged) | Its own agents | Every principal |
| `GET`, `DELETE`, `/suspend`, `/resume`, `/access`, `/credentials` | Its own agents | Any principal |
| `PATCH`, `POST /access-grants`, `POST /enrollment-tokens` on an agent | Its owner's key only | Its owner's key only; anyone else's gets `403`, message `principal-owner-only:` |
| `PATCH` (name, description, `role`) and grants on a service principal | `403` | Yes |
| `GET access-requests?view=review`, then `…/approve` or `…/reject` | Its own agents' requests | People's and service principals' requests, and its own agents'; another person's agent only its owner decides (`403`, `approver-mismatch:`) |

- An agent's access, at create (`initialAccess`) or later, must be within its
  owner's: `422`, message `creator-access-required:`, with one `details` entry
  per Endpoint the owner lacks. The owner requests that access first. For an
  agent made for someone else, the owner grants it afterwards.
- To give an agent the owner's own secret on an Endpoint, name it
  `{type:"resource_endpoint", id, ownership:"personal"}`, with no
  `personalSecrets`: the agent uses the owner's, and only while the owner holds
  personal access there. An Endpoint with keys of both kinds needs both entries.
- `403` with `principal-admin-only:` = the call needs an admin key; with
  `principal-owner-only:` = only the agent's owner may do it. Report it; don't retry.
- A `404` on every principal route = principals are off for this team. With
  only service principals off, `GET principals?kind=detached` returns an empty
  list and creating one or a provider is refused, so an empty list may mean
  the feature is off, not that the team has none.
- **Creating an agent and `POST …/enrollment-tokens` take no `Idempotency-Key`.**
  The response is the only copy of the one-time token; it is never stored for a
  replay. Don't resend a create whose response you lost: list, delete the
  unused agent, or issue a new token.
- Suspending stops the principal's tokens at once. Resume depends on
  `statusReason`: `owner` (a member suspended their own agent) = the owner or an
  admin key; `admin` (any admin's, their own agent included) = only an admin
  signed in to Passport, so every API key gets `403` `principal-resume-human-only:`:
  tell the user to resume it in the app; `owner_deactivated` (the owner left the
  team) = only the owner, once a member again, and the agent's revoked access
  isn't restored. `DELETE` revokes its credentials, tokens, bindings and grants
  and cancels its pending requests.
- An agent past its lifespan is refused everywhere (`403` `principal-expired`;
  changes `409`). Nothing restores it: create a new agent.

## Agent

1. `POST /public/v1/principals` `{name, description?, ownerId?, lifespanDays?, initialAccess?:[{namespaceId, entities:[{type, id, ownership?}], durationDays?}]}`.
   Omit `ownerId` to own it yourself, and `lifespanDays` for no end.
2. The response's `data.enrollment.token` (`psp_enr_…`, valid 60 minutes by
   default) is a credential. Don't echo it, log it or put it in a file in the
   project. Hand it straight to the host's enroll, or tell the user where to
   find it and let them carry it.
3. On the agent's host, in a Passport directory no person is signed in to:
   another machine, OS user or container, or its own `PASSPORT_DIR` (for
   example `PASSPORT_DIR=~/.passport-agent` on the person's machine):
   `passport principal enroll` (hidden prompt), `--token-file <path>`, or
   `PASSPORT_PRINCIPAL_ENROLLMENT_TOKEN` in its environment. Enroll refuses
   where a person's login exists, and `passport login` refuses where a principal
   is set up; a separate `PASSPORT_DIR` keeps both. A token already redeemed by
   another host: tell the owner.
4. More access later: the owner grants it (`POST …/access-grants`), or the
   agent runs `passport principal request` and the owner decides it.

**Done when** `GET /public/v1/principals/{principalId}/credentials` lists an
entry with `status: active`, and `passport whoami` on the host names the agent, its
end (`expires`) and its access. A new host or a lost key needs a new enrollment
token. CLI errors on the host: `PRINCIPAL_EXPIRED` = its lifespan is over, make
a new agent; `PRINCIPAL_CLOCK_SKEW` = the host's clock is off, fix NTP and run
the same command again (don't re-enroll); `PRINCIPAL_REENROLL_REQUIRED` = its
credential is gone, the owner issues a new token. The CLI sends principal
credentials over `https` only (plain `http` only to localhost).

## Service principal (admin key)

1. **Register the platform once:** `POST /public/v1/workload-identity-providers`
   `{name, type, issuer, claimConditions?}`; `type` is `kubernetes`,
   `github_actions`, `gitlab`, `gcp` or `oidc`. Passport fetches the issuer's
   OpenID configuration and keys itself, so the issuer must be reachable from
   the public internet (`422 provider-discovery-failed:` otherwise; there are no
   inline keys and no private issuers). `github_actions` needs the condition
   `{claim:"/repository_owner_id", equals:"<org's numeric id>"}`, and GitLab on
   gitlab.com needs `/namespace_id`. `409 provider-issuer-exists:` = reuse it.
2. **Get the exact subject:** where the workload runs,
   `passport principal inspect-token --source <source> [--audience <audience>]`
   prints the token's claims, never the token. Copy `sub` exactly: no
   wildcards, and some GitHub orgs use immutable-id subjects
   (`repo:acme@<id>/deploy@<id>:…`). On Kubernetes, also add a condition on
   `/kubernetes.io/serviceaccount/uid`. **Stop and ask the user** for the
   subject if you can't run it there; it isn't guessable.
3. **Create it:** `POST /public/v1/principals`
   `{kind:"detached", name, role:"member", bindings:[{providerId, subject, claimConditions?}], initialAccess?}`.
   Use `role: "admin"` only when the user asks for it. Keep `data.setup.audience`:
   the workload asks its platform for a token with it. It isn't a secret.
   `409 binding-subject-exists:` = that subject is already bound to a principal.
4. **On the workload:** `passport principal connect --source <source> --audience <audience>`,
   with `--source` `file:<path>` (a projected token), `github-actions` (needs
   `permissions: id-token: write`) or `exec:<command>` (GitLab, Google Cloud,
   anything that prints a token); then `passport daemon start`. A `file:` or
   `exec:` token must be minted for that audience: the CLI refuses any other
   (the default ServiceAccount token, say) before it leaves the host. On Kubernetes,
   each pod runs its own sidecar, `passport daemon start --foreground` with
   `PASSPORT_PRINCIPAL_TOKEN_SOURCE` and `PASSPORT_DIR` on its own `emptyDir`.
   The CLI's `docs/PRINCIPAL_SERVICE_HOSTS.md` has the recipes. The CLI trades
   the platform token at `POST /api/v1/principal-auth/token` (RFC 8693 token
   exchange); don't write that exchange yourself. Connect and the sidecar refuse
   where a person is signed in to Passport.

**Done when** `connect` (or the sidecar's `passport whoami`) prints the service
principal's name and binding. `PRINCIPAL_FEDERATION_DENIED` (`invalid_grant`)
deliberately doesn't say why: run `inspect-token` with the same source and
compare `aud`, `iss`, `sub` and the conditions with the provider and binding.
`PRINCIPAL_SUSPENDED` = an admin resumes it. A `503` on the exchange = Passport
couldn't fetch the issuer's keys; retry, and read `keys.error` on
`GET /public/v1/workload-identity-providers/{providerId}`.

## Calling APIs as a principal

Both kinds call through the Proxy with their own secret references, read from
`passport whoami --json` on their host as in `references/concepts.md`,
"Invariants". With a key, its owner or an admin reads the same ones from
`GET /public/v1/principals/{principalId}/access`, as
`data.resources[].secrets[].secretReference`. A person's secret references
don't work for a principal. An agent with personal access gets its owner's own
secret under its own reference; a service principal never has personal access
(a request for it is `422` `principal-personal-unsupported:`). The Proxy swaps
the reference on the way out, so the workload never holds the value.

A principal asking for more access files `POST /public/v1/access-requests` with
its own token (or `passport principal request`): an agent's goes to its owner,
a service principal's to the admins. A principal never decides another
principal's request or one for personal access, and never grants personal
access (`403` `principal-human-only:`).

## A service principal with `role: admin`

With its own token it may manage the catalog, but only what it created:
namespaces, resource groups, Vault References and Endpoints. Changing, deleting
or adding an Endpoint to anyone else's is `403` `principal-not-creator:`, and so
is deleting a namespace or group that holds someone else's. It never writes
zones or Proxy configuration, and never touches members' personal secrets.
