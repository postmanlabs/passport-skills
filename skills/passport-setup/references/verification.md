# What has been tested

The single record of what was run, where and when. Static reading of source is
marked as such; it isn't a test.

## 0.6.2, Secret Vault UI (2026-12-10): not run

Copy only, from reading: CLI PR #357 (`passport proxy up` publishes the
Secret Vault on 127.0.0.1:8200 and stops on `proxy.port-busy`), console PR
#506 (store-secret reads `~/.passport/proxy/vault/root-token`), and proxy
PR #239 (a grant host with a port matches, from Proxy v0.19.0). The UI, the
`passport-vault-ui` forwarder and the port-busy stop were not run through
the skill: no real `passport proxy up` on the developer's Mac. CI lint and
the smoke test ran.

## 0.6.0, login-first (2026-12-10, macOS): not run end to end

**Simplified flow (same day).** Setup is now three steps with no
quick-or-guided choice: sign up (the `origin=agent` link, whose page sends
the user back to the agent), one command that installs the CLI and runs
`passport login` (`doctor`'s `loginCmd`), and `call verify`. Run: the CI
smoke test with `passport` off PATH (`loginCmd` is the installer plus login
there), `doctor` and `login check` against CLI 0.9.15 on macOS. `login
check`'s `setUp: false` with `signedIn: true` (read from `passport auth
status`) was not run against a real member or a declined Proxy offer.

**The login-first path was not run end to end.** No `passport login` with
the Proxy offer, no `passport proxy up` and no `passport proxy test` ran
through the skill: the rule for this work was never to run a real `proxy up`
or `proxy down` on the developer's Mac. The flow comes from reading the CLI's
source on `origin/main` (3fd6d164, after v0.9.15): `login-proxy-offer.ts`,
`setup.ts` (`runPassportPostLogin`), `setup-findings.ts`, `proxy/*.ts`.

Run, on macOS 26 with CLI 0.9.15 and a Proxy that `passport proxy up` had
made earlier:
- The CI smoke test, with the new `key check`, `legacy remove`, `proxy
  prepare` (now an unknown command) and the 0.5 state-file migration, run
  with `passport` off PATH, as on the CI runner.
- `doctor` and `login check` against the real CLI (read-only): signed in,
  `data.proxy` `cli`, `passport proxy status` read back as text.
- `call verify` with a stub `passport` that prints `proxy test`'s success
  lines: the curl and the secret reference parsed, colour codes stripped; a
  failing stub gives `proxy_test_failed` with the lines in `error.logs`; no
  Proxy gives `no_local_proxy`.
- shellcheck 0.12: only the existing SC2337 warnings remain (the `grep -q`
  pipes in `own plan` and `vault store-cmd`).

Not run: the offer's Y, n and no-terminal answers; a member; a new signup
with no team; `call plan` and `call check` against the CLI's audit log;
`legacy remove` on a real 0.5 setup and the move to the CLI's Proxy; the
extras (`own`, `handson`) against the CLI's Secret Vault and its
`~/.passport/proxy/vault/root-token`; Linux.

## Third run (2026-12-01, test build 0.5.2, Linux)

The same container, reset, with a new signup on production, Sonnet 5.5.
Passed: the two-part welcome (the agent stopped after the curls), links only,
the save commands, setup to 8/8, the pointer call, one message with the
*It works* banner, the console login and **What next** as a list, and
Explore's `/setup` link. Found: between two script calls in one turn, the agent
put what it should have said only in its thinking (the session's transcript
has those lines as `thinking`, none as text), so the user saw a one-line
summary in place of the *Proxy live* banner, the sample API's plan, the
Secret Vault's result and the prerequisites table. So each step now runs
its script calls first and puts what the user must read, with any question as
a numbered list, in the turn's last message. The user's `!` call in the chat
went straight to the API: that shell forgets the `eval` line between
commands, so troubleshooting gives a one-line form for it
(`eval … && curl …`, which returned `authenticated` from the chat in the
fourth run), only after a `!` call fails. Not run:
`own plan/apply/check`, rotation.

## Second run (2026-12-01, test build 0.5.1, Linux)

The same container, reset, with a new signup on production. The
`/plugin marketplace update` then `/plugin update` path took the installed
0.5.0 to 0.5.1. Passed: setup to 8/8, the user's pointer call (origin 200),
`handson apply` and `verify`. The agent (Sonnet 5.5) still went straight from a
script call to a menu at four points (the pointer call's result, *Explore*,
the secure-key plan, the secured key's result), although the stage copy said
to send a message first. Its thinking summary showed instead, with the app's
home page in place of `/setup`. So those points now end with the choices as a
numbered list, and no menu. A key pasted as the save command itself now stops
with `key_not_a_key`. In that container, `passport login` started the daemon
this time, and nothing on Linux sets `HTTPS_PROXY` for new terminals. Not run:
`own plan/apply/check`, rotation.

## Run (2026-12-01, plugin 0.5.0 before release, Linux)

A Debian 12 container with Docker inside, Claude Code, CLI 0.9.6 from the
production installer, production Passport Cloud, a new signup. Passed: the
CLI install, signup, both save commands (the two Proxy lines pasted at once),
`proxy start` (Healthy), `demo apply`, `passport login`, the `eval` line, the
user's curl with a pointer (`call check` found it, origin 200),
`handson apply` and `verify` (200, `api-key.env` deleted). Found and fixed
afterwards:

- `passport daemon start` on Linux fails with
  `cannot reach https://(unknown — run setup first)/knockknock`. The CLI's
  check ignores the saved `http://localhost:8081`. The skill now gives
  `--skip-vpn-check`; the CLI fix is separate.
- The agent went straight from a script call to a menu three times (the
  sample API's plan, the pointer call's result, the secured key's result).
  The rule and the stage copy now put those in a message first.
- The app's `vault kv put` command needs the `vault` CLI, which this setup
  doesn't install, and its `read -p` fails in zsh. The skill now gives a
  `docker exec` command (`vault store-cmd`).
- `.api-body` was left in `~/.passport/onboarding/`; it's now deleted when
  each command ends.

Then, on macOS and in that container: the new save commands (they print where
to get the secret, then wait) in bash and zsh through a pseudo-terminal that
reads output as a terminal does: nothing echoed, `Saved.`, and
`Nothing saved.` on an empty paste; the `docker exec` store command writing a
new version into `passport-vault`; shellcheck 0.10.0; the CI smoke test.
Not run yet: `own plan/apply/check`, `handson rotate plan/check` and `finish`
against Passport Cloud.

## Not yet run end to end (2026-12-01, plugin 0.5.0)

The optional rotate path (`handson rotate`, `finish`) has not run against
Passport Cloud yet. Checked earlier, on macOS: the script's
syntax and the CI smoke test; `vault kv put … value=-` reading the value from
stdin and keeping the old version (Vault 2.1.2, dev mode); the demo API's
answers to the sample key and to an unswapped pointer; Apple's
`/usr/bin/curl` (LibreSSL) honouring `SSL_CERT_FILE`, which fails TLS with
`block type is not 01` when the bundle holds several Passport Proxy CAs
named `passport-proxy`. `passport daemon shellenv` needs CLI 0.9.6.

## Run

2026-11-24 · macOS (Darwin 25.5, arm64) · `/bin/bash` 3.2.57 · Docker 29.6.2 ·
`passport-onboard` with test-only Docker names:

- `status`, `status --line`, `mark`, `doctor`, `demo plan`, `handson plan`:
  correct JSON and exit codes; unknown stage exits 1.
- `vault up`: starts `hashicorp/vault:2.2.1`, initialises it, enables
  `secret/` (KV v2), stores `secret/demo-api-key`. Running it twice changes
  nothing. After `docker restart` the Secret Vault is unlocked again. After the
  container is removed and recreated, the secrets are still there. The UI
  answers 200.
- `vault check`: reports a missing path, and a secret without the key `value`,
  without printing any value.
- `proxy prepare`: creates `ca.pem`, `ref.pem`, `api-key.env`, `proxy.env`
  (all owner-only) and fills every skill-owned line of `proxy.env`.
- The two save commands in the Proxy stage (2026-12-01, in a pseudo-terminal,
  zsh and macOS `/bin/bash` 3.2): nothing is echoed but `Saved.`; the files
  come out mode 600, new or overwritten; the two-line paste works with or
  without a trailing newline. `proxy start` moves the two lines into
  `proxy.env` and deletes `proxy-enrollment.env`; a token-only paste stops
  with `enrollment_paste_bad`.
- `proxy start` with an earlier Proxy image and a fake enrollment token: the
  Proxy starts as the host user, reads its keys from the read-only mount and
  its settings from `proxy.env`, reaches Passport Cloud, and is refused with
  401. The script reports the refusal in about 7 s and stops the container so
  its restart policy doesn't retry forever.
- Proxy console on the same image (run without registration): `/console`
  answers 200; `/auth/login` accepts `admin` / `passport-local` from
  `proxy.env` (200) and refuses a wrong password (401). With the file audit
  sink from `proxy.env`, the Proxy writes `audit/audit.jsonl` as the host user
  and the console's audit page (`/audit/ui`, `/audit/api/list`) answers 200 and
  lists that file. No request went through, so no audit event was seen yet.

2026-11-24 · Proxy image `v0.13.0` (`linux/amd64` and `linux/arm64`, built
from the Proxy's `v0.13.0` release): downloads without signing in to the
registry. Started by `proxy start` with the skill's `proxy.env`, a made-up
Proxy ID and token, and a test Passport Cloud, it reads its keys and the Secret
Vault (HashiCorp) settings, calls Passport Cloud, and is refused.

2026-11-26 · Proxy image `v0.14.0` (`linux/amd64` and `linux/arm64`, built
from the Proxy's `v0.14.0` release): downloads without signing in to the
registry. Started by `proxy start` with the skill's `proxy.env`, a made-up
Proxy ID and token, and production Passport Cloud, it reads its keys and the
Secret Vault (HashiCorp) settings, calls Passport Cloud, and is refused.

2026-11-25 · Secret Vault (HashiCorp) 2.2.1 UI in a browser: the link from
`handson plan` (`/ui/vault/secrets-engines/secret/kv/create?initialKey=passport%2Fapi-key`)
survives the Token sign-in and opens the form with *Path for this secret* set
to `passport/api-key`; the older `/ui/vault/secrets/…` route redirects without
the path. Typing the key `value` and a value, then *Save* without *Add*,
stores the secret, and `vault check passport/api-key` finds it. The Proxy
escapes the path, so it asks for `secret/data/passport%2Fapi-key`; the Secret
Vault (HashiCorp) answers that with the secret.

2026-11-25 · production, a new user's run with Proxy `v0.13.0`: setup reached
*Protect your first API*. The hands-on check there failed on the slot's name
although the setup was correct; fixed 2026-11-26 (any slot name works).

2026-11-26 · every `passport-onboard` branch against stand-ins for `docker`,
`curl` and `passport` (59 cases, passing on macOS bash 3.2; an earlier 45-case
version also passed on Debian bash 5.2 with GNU tools). The `passport`
stand-in parses `-H` the way the real CLI does. `key check` for an admin, a
member, a rejected key, a missing `/me` and another team's Proxy Configuration;
`proxy start` for an empty Proxy ID or token, a Healthy status, a reuse without
recreating, `not_connected`, `setup_expired`, `disabled`, an unknown Proxy ID,
a crash, a restart loop, Passport Cloud unreachable (log lines handed over with
secrets hidden) and a failed download; `demo apply` creating, reusing across
paginated lists without writes, a pending Access Request and a 500;
`demo verify` passing with the pointer from the certificate and finding that
request's entry in the Proxy's audit file (lines in the format Proxy v0.13.0's
file sink writes), passing before the entry is written, no pointer yet,
receiving the unswapped pointer, and a Proxy refusal; `handson plan`'s link to the
Secret Vault (HashiCorp) form; `handson check` complete (any slot name) and
incomplete (saying what differs on the Endpoint), `verify` with the user's
pointer and its audit entry and without a check first, `finish` with the first key
still live and revoked; public API calls through the Proxy after the hands-on;
no network, an API error during the hands-on check, a non-JSON reply, and an
expired CLI sign-in mid-call, each reported as a clear error; `status`
resuming, and noticing a stopped Secret Vault and a signed-out CLI.

2026-11-24 · Passport CLI 0.9.5 on macOS:

- `passport request -H` takes every value up to the next option: a URL right
  after a header is read as another header and the CLI stops with
  `missing required argument 'url'`. With `--` before the URL, the request is
  sent.
- `passport request --show-headers` prints the status line, the headers, a
  blank line, then the body, with no carriage returns, and exits 22 on a
  non-2xx status.

2026-11-24 · a test Passport Cloud, a full run of the skill: the Proxy
registered, and the sample API answered 200 with the 19-character key to a
request that carried the pointer from `passport whoami`. The Secret
Reference's own ID passed through the Proxy unchanged.

## Not run yet

With Proxy v0.14.0 against production: a real registration and everything
after it: `passport login` finding the Proxy, `demo apply/verify`,
`handson check/verify/finish`, the console showing those requests, resume
after a reboot. The Secret Vault (HashiCorp) and the Proxy on Linux Docker.

## Read in source, not run (Proxy v0.13.0 audit log, 2026-11-25)

- For each request, the Proxy records the time, a request ID, the user ID and
  email from the client certificate, the host, method and path, the pointers
  it resolved (never a value), missing, unauthorized and passed-through
  pointers, the upstream status, the duration and the outcome. The file sink
  appends this as one OTLP JSON line after the Proxy has replied.
- The console's *Activity* tab lists these newest first, over the last 15
  minutes by default. A row opens *Outcome*, *Origin status*, *Request ID*,
  *User* and *Resolved refs*.
- v0.13.0 sends no `X-Passport-Proxy-Request-Id` header, so `demo verify` and
  `handson verify` read the request ID from the audit file.

## Read in source, not run (production, 2026-11-24)

- With `PASSPORT_CONTROL_PLANE_URL` unset, Proxy v0.13.0 uses
  `https://api.usepassport.ai`, so `proxy.env` leaves it out.
- The Passport CLI from the production installer (0.9.5) signs in to
  `app.usepassport.ai` and keeps its files in `~/.passport`.

## Read in source, not run (2026-11-24)

- Proxy v0.13.0, the first release that registers with a Proxy ID and token,
  calls Passport Cloud only with
  `PASSPORT_PROXY_HEARTBEAT_ENABLED=true`, then requires `PASSPORT_PROXY_ID`,
  enrols its reference key once with `PASSPORT_PROXY_TOKEN`, and sends
  heartbeats. It still requires `PASSPORT_PROXY_ALLOWED_TEAM_IDS`, reads KV v2
  key `value`, replaces only the `{{vault:…}}` text in headers, and matches `*`
  methods and trailing-`*` paths.
- Passport Cloud issues each pointer per Access Grant, Endpoint and slot, and
  lists it in the client certificate under `"<METHOD> <host><path>"`;
  `passport whoami --json` prints it with the Secret Reference's name.
  `GET /public/v1/proxies` reports each Proxy's status (`healthy`,
  `not_connected`, `unreachable`, `setup_expired`, `disabled`), and
  `GET /public/v1/me` the key's team and role.
- Passport Cloud approves an admin's request for themselves, and stores the
  Proxy's public URLs at registration; the CLI reads them after login to find
  the Proxy.

## Assumptions to check on the first full run

- `passport login` sets up the daemon and `HTTPS_PROXY` on its own.
- The Proxy reads its key files on Linux when run with the host user's ID
  (`--user`).
- `*.localhost` resolves to 127.0.0.1 for the CLI; otherwise the script uses
  `https://localhost:8443`.
