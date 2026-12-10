# Troubleshooting

Find the script's `error.code` in the first table; what the Passport CLI
prints follows. Stop at a failure, show the user what happened and the fix,
and don't retry silently. What has been tested is in `verification.md`.
`passport-onboard doctor` checks this setup's tools; `passport doctor` is the
CLI's own health check.

The CLI's own messages name their fix (a numbered *To fix* list). Relay that
list; the tables here only add what the CLI can't know.

## Script error codes

| `error.code` | What it means | Fix |
|---|---|---|
| `unsupported_os` | Not macOS or Linux | Stop. Windows isn't supported by this skill yet; the user can still run `passport login` there. |
| `missing_tool` | A tool the step needs is absent | Run `doctor`. |
| `no_local_proxy` | `call verify`: no Proxy runs on this machine | If the team's Proxy runs elsewhere, Passport works through it: skip the test. To run one here, the user runs `passport proxy up`. See **This machine has a Proxy already**. |
| `proxy_test_failed` | `passport proxy test` failed | Read `error.logs`: the CLI's `✕` line says what failed, and its *To fix* list what to do. See **passport proxy test** below. |
| `refresh_failed`, `cli_signed_out` | The CLI's sign-in lapsed (`WORKOS_REAUTH_REQUIRED`) | The user runs `passport login`, then rerun the step. |
| `verify_first`, `plan_first`, `apply_first`, `secure_first`, `rotate_first` | A step ran out of order | Run the step the hint names. |
| `key_not_a_key` | The saved key has spaces or shell characters: the clipboard held something else, often the save command itself | The user copies the key again and reruns the command in `error.hint`. |
| `key_rejected` | Passport Cloud refused the API key (401/403) | The user creates a new key at `<app>/me/api-keys` and saves it with the command in `error.hint`. |
| `not_admin` | The key belongs to a team member | The user creates the key as a team admin. |
| `team_mismatch` | The API key is for another team than the one `passport login` signed in to | The user creates the key in that team and saves it again; `key check`. |
| `vault_down` | The Secret Vault (HashiCorp) isn't running, or it is locked after a restart | The user runs `passport proxy up`: it starts and unlocks it and changes nothing else. |
| `bad_input` | `own plan` or `vault store-cmd` got a value it can't use | Fix the value the hint names and run it again. |
| `call_failed` | The user's call reached the Proxy, but the API didn't accept it (the demo API: anything but 200; their own API: 4xx/5xx) | See **The user's call**. For their own API, a 401/403 means the stored key is wrong or the header needs a scheme: `own plan … --scheme Bearer`, then `own apply`. |
| `key_not_in_file` | The Passport API for agents: the key is in neither `api-key.env` nor the Secret Vault (HashiCorp) | The user creates a key and saves it with the command in `error.hint`; rerun `handson apply`. |
| `vault_write` | Writing the key into the Secret Vault (HashiCorp) failed | As `vault_down`, then rerun the step. |
| `same_key` | Rotating: the key the user stored is the one the Secret Vault already had | The user creates a new key in the app and runs the command in the hint again. |
| `saved: false` (`key check`, `own apply`, `handson rotate check`) | The user's save command hasn't written the key yet: not run, nothing pasted, or the Secret Vault was stopped | Give `data.saveKeyCmd` or `data.saveCmd` again; `Nothing saved.` means the paste was empty. |
| `rotate_failed` | After rotating, the call with the secret reference still fails after the Proxy's 60 s secret cache | The new key may be wrong or revoked: rotate again with a fresh key. |
| `grant_missing` | Approved, but the Access Grant isn't visible yet | Wait a minute; rerun `own apply` (or `handson apply`). |
| `no_pointer` | The client certificate has no secret reference for the Endpoint, even after `passport refresh`: no active Access Grant covers it yet | Check the Access Grant in the app (pending, expired, or on another Resource Group), then rerun. |
| `demo_failed`, `handson_failed` | The call through the Proxy didn't pass | The hint shows only part of the response. Capture it in full as in `references/read-response.md`, then see **Calls through the Proxy**. |
| `not_ours`, `docker_rm` | `legacy remove`: a container has another label, or Docker refused | Never touch a container this skill didn't make. The user removes it. |
| `api_error` | The public API returned an unexpected status, or no reply at all (status `000`: network or VPN) | Show the status and its `code`; don't retry. |

## Signing up

| What happened | Fix |
|---|---|
| The page asks to sign in, not sign up | The user has an account already: they sign in, or pick *I already have an account*. |
| Signed up, but the page didn't say *continue in your agent* | Carry on: the account works. `passport login` says if the team is missing. |
| The email address is taken | The user signs in with it, or signs up with another one. |
| Signed up with an invitation, into someone else's team | They're a member, not an admin: see **Members** below. |

## The install command

`<data.loginCmd>` installs the CLI, then runs `passport login`. The user runs
it in their own terminal; ask what it printed.

| It printed | Cause / fix |
|---|---|
| `Password:`, then nothing | sudo waits for the user's Mac or Linux password, typed blind. Not the Passport password. |
| `not enough permissions` / `sudo is not available` | The installer can't write to its folder. The user installs as an admin user, or with sudo available. |
| `curl: (6)`, `(7)` or `(35)` | No network to the download host, or a VPN or proxy blocks it. The user checks the network, then runs the command again. |
| `passport: command not found` after the install | The install folder isn't on PATH, or the shell cached an old lookup. The user opens a new terminal tab and runs `passport login`. |
| A version older than `<PASSPORT_CLI_MIN_VERSION>` | An old CLI comes first on PATH. `doctor` lists every `passport` on PATH; the user removes the old one. |

## passport login

The user runs it in their own terminal; ask what it printed. The CLI's own
messages end in a numbered *To fix* list: relay it.

| It printed | Cause / fix |
|---|---|
| `Start a Proxy on this machine now? (Y/n)` | The team has no Proxy, and the user is its admin. They press Enter (yes): login runs `passport proxy up`, then finishes setup. |
| `<team> has no Proxy yet` and `passport proxy up` under *To fix*, with no question | An admin, but login couldn't ask: no terminal (run with `!` in the chat, or piped), no `docker` on PATH, or the user answered `n`. Docker running: the user runs `passport proxy up`, then `passport login`. |
| `<team> has no Proxy yet` and *Send an admin* | The user is a **member**: see **Members** below. |
| `your account isn't in a Passport organization` | The account has no team: the signup didn't finish, or the user signed in with another account. They sign up with `doctor`'s `data.links.signup` (or accept an invitation), then run `passport login` again. |
| `isn't ready`, `Not connected` or `setup expired` | The team already has a Proxy, running elsewhere, and it isn't Healthy. An admin fixes it at `<app>/access-proxies`. Or, as admin, the user deletes it there and runs `passport proxy up` to run it on this machine. |
| A `passport proxy up` finding (after the user answered Y) | See **passport proxy up** below. |
| `passport whoami`: `Managed Passport credentials could not be verified. Run passport setup again.` | Not a managed (MDM) machine, despite the word: login signed in, but this machine's certificate isn't in place (seen with CLI 0.9.16 after login said the Proxy is live). The user runs `passport setup` in their terminal, then `login check`. |
| `Login succeeded, but Passport credentials were not refreshed` | Setup failed after sign-in. The user runs `passport login` again; `passport doctor` says why. |
| `Default authentication details already exist: Override it / Store as an alias / Abort` | Login ran before on this machine. The user picks **Override it**. |
| The browser didn't open | The user opens the link login prints. On a remote machine (SSH), they open it in their own browser. |
| The browser shows an error, or login times out | The user runs `passport login` again. A company SSO page that refuses: their IT team. |
| Signed in to the wrong account or team | The user runs `passport logout`, then `passport login`, and picks the right account in the browser. |
| `Use Passport from your coding agent: install the skill…` | The CLI's hint for this skill. The user has it already: carry on. |

`login check` after a login that didn't finish: `setUp: false`. With
`signedIn: true` the user signed in, but setup stopped (one of the rows
above). With `signedIn: false` they never finished signing in.

### Members

A member can't start a Proxy; an admin does. Say: **"Your team's admin sets
up the Proxy. Send them `<PASSPORT_APP_URL>/setup`. When it's live, run
`passport login` again."** Then stop. To try Passport on their own, the user
signs up again with another email address: a new signup makes a new team,
with them as its admin.

### This machine has a Proxy already

| What | Fix |
|---|---|
| `doctor` `data.proxy` is `cli` | `passport proxy up` ran here before. Login uses it; nothing to do. A second `proxy up` changes nothing. |
| `data.proxy` is `skill` | An older setup of this skill: **Coming back to an older setup**. |
| `data.proxy` is `other`, or `passport proxy up` says `passport-proxy` exists and isn't ours | A container with that name that neither made. The user renames or removes it. |
| The team's Proxy is deployed (hosted, Kubernetes) | Login uses it: no Proxy on this machine. `login check` shows `proxy: none`, `setUp: true`, `localProxyFiles: false`. Passport is set up; skip Verify. |
| The team's Proxy was set up on another machine with `passport proxy up` | It listens only on that machine, so it never works from this one: `passport proxy test` and calls fail here. To run it here, the user deletes it at `<app>/access-proxies`, then runs `passport proxy up` here. Vault References made for it need making again. For a team, deploy a Proxy instead: `<PASSPORT_DOCS_DEPLOY_URL>`. |
| `~/.passport/proxy/` exists, but no Proxy container runs (`login check`: `localProxyFiles` true) | The Proxy on this machine is stopped: Docker stopped, or the containers were removed. Docker running, the user runs `passport proxy up`: it starts what is stopped. |

## passport proxy up

The CLI checks everything before it creates anything, and a second run
changes nothing. Its finding names the fix; these need more.

| Finding | Cause / fix |
|---|---|
| `passport-proxy` (or `passport-vault`) exists and isn't ours | An older setup of this skill: **Coming back to an older setup**. Any other container: the user renames or removes it. It names one container at a time. |
| `your team already has a Proxy` | The team's default Proxy runs elsewhere; Passport works through it. To move it here, an admin deletes it at `<app>/access-proxies` first. |
| Proxies but no default | The user makes one the default at `<app>/access-proxies`. |
| `has already started elsewhere` | That Proxy Configuration is in use on another machine. Pick another, or delete it in the app. |
| `Docker` not running / no Compose v2 | The user starts Docker Desktop, OrbStack or Colima, or installs Compose v2. |
| A port in use | Something else listens on 127.0.0.1:8443, 8081 or 8200. The user stops it. |
| `proxy.port-busy` on 8200 | Something holds the Secret Vault UI's port: a Vault of the user's own, or the `passport-vault-ui` forwarder from *The Secret Vault UI*. The forwarder: `docker rm -f passport-vault-ui`, then `passport proxy up` again. |
| `Secret Vault` failed | `passport proxy logs` shows why. |
| `not Healthy after 120s` | The finding quotes the Proxy's log lines: say in one line what they say is wrong. |

## passport proxy test

| `✕` line | Cause / fix |
|---|---|
| `Passport daemon not running` | Linux: the user runs `passport daemon start` (after every reboot), then the test again. macOS: `passport login` again. If `daemon start` says it `cannot reach` the management host, add `--skip-vpn-check`. |
| `Client certificate couldn't get a new one` | `passport login` again. |
| `Proxy isn't Healthy` | `passport proxy status`, then `passport proxy up`. |
| `Proxy round trip …` | The daemon, the Proxy or the demo API failed the call. `passport proxy logs` and **Calls through the Proxy**. |
| Passport on this machine sends calls to another Proxy | The test points this machine at the local Proxy itself; on Linux, it then asks for `passport daemon restart`. |

## Calls through the Proxy

| Symptom | Cause / fix |
|---|---|
| Any `X-Passport-` response header | Follow `references/read-response.md`. The rows below are fixes for this local setup only after that docs step. |
| `x-passport-proxy-error: unsupported-vault-type` | The Vault Reference's vault type isn't one this Proxy reads. Use HashiCorp. |
| `x-passport-proxy-error: vault-error` | The Secret Vault (HashiCorp) is down, sealed or unreachable: the user runs `passport proxy up`, then the call again. |
| Demo API answers 401 with `"key":"{{vau…"` | The secret reference arrived unchanged. Check the response as in `references/read-response.md`: if it lists the reference as passed through, the docs say why. With no `X-Passport-` header at all, the request skipped the Proxy: an old terminal without `HTTPS_PROXY`, or a `NO_PROXY` host. Otherwise the reference isn't the UUID from `passport whoami --json` (for example a Vault Reference's name, or a typo). |
| The reference is passed through as not covered by its grant, though the grant exists, and the Endpoint's `host` has a port | The Proxy version an older CLI pins can't match a `host` with a port. Update the Passport CLI and run `passport proxy up`, or recreate the Endpoint with a bare host, then `passport refresh`. |
| `failed to decrypt vault reference: <uuid>` | The Reference was encrypted for another Proxy. Create it again now that yours is the team's Proxy. |
| Secret value empty or not found | The Secret Vault path or key is wrong: path relative to `secret/`, value under the key `value`. `vault check <path>` reports both. |
| Endpoint works but isn't in the app | It has no Resource Group. Attach one. |
| `code=WORKOS_REAUTH_REQUIRED` | The CLI's login lapsed: `passport login`. |
| `echo $HTTPS_PROXY` is empty after login | The terminal predates login. Run `eval "$(passport daemon shellenv)"` in it, or quit the terminal app and open it again. |

## The user's call

The user runs the call in their own tab; you can't see it. Ask what
it printed.

| They saw | Cause / fix |
|---|---|
| `{"status":"rejected","key":"{{vau…"` | Most often the call went straight to the API, past the Proxy: that tab has no `HTTPS_PROXY`. Run `eval "$(passport daemon shellenv)"` in it, then the call again. If `echo $HTTPS_PROXY` is set there, ask them to run the call again with `curl -v` and follow **Calls through the Proxy**. |
| The same, from a `!` command in the agent's chat | The chat's shell forgets the `eval` line between commands. Give one command with both: `! eval "$(passport daemon shellenv)" && <data.after>`. Then say that it needs no `eval` later in a Claude started from a terminal that has Passport: on macOS, once the terminal app has restarted; on Linux, once the line is in `~/.bashrc` and the terminal is new. |
| `Passport daemon is not running` from the `eval` line | `passport daemon start` (Linux needs it after every reboot), then the `eval` line again. |
| `cannot reach …` from `passport daemon start` | Its pre-start check couldn't reach the management host. With a Proxy on this machine, check `passport proxy status`; then `passport daemon start --skip-vpn-check`. |
| `curl: (35)` or `curl: (60)`, a certificate or TLS error, such as `block type is not 01` | curl doesn't trust the Proxy's certificate for the API. Most often the machine already trusts another Passport Proxy's CA with the same name, and curl picks the wrong one. Older Proxies, and ones set up on this machine before, all name their CA `passport-proxy`. Fix for this call: add `--cacert ~/.passport/ca.pem` to the command. To fix it for good, remove the old Passport CAs from the system trust store. |
| `curl: (56)` or `502` | The daemon, the Proxy or the API failed the call. Ask them to run it again with `curl -v` and follow **Calls through the Proxy**. `call verify` (`passport proxy test`) tells whether the Proxy works. |
| The right answer, but `call check` doesn't see it | The call went through another Proxy, such as one a team admin set up on this machine before. `passport whoami` names the Proxy the CLI uses. |


## The Secret Vault UI

The UI is at `http://127.0.0.1:8200/ui`, *Token* sign-in, token in
`~/.passport/proxy/vault/root-token` (an older setup of this skill:
`~/.passport/onboarding/vault/root-token`). The user copies it with
`pbcopy < …` on macOS; never print it or read it into chat.

| Symptom | Cause / fix |
|---|---|
| `127.0.0.1:8200/ui` doesn't load | The CLI predates publishing port 8200. Update the Passport CLI and run `passport proxy up`. Or, for now, a forwarder on loopback only (below). |
| The console's store-secret command says `403 permission denied` | An older console read the token from `~/.passport/onboarding/vault/root-token`, which a `passport proxy up` setup doesn't have, so it sent an empty token. Copy the command again from a current console, or change the token path in it to `~/.passport/proxy/vault/root-token`. Or store it with `vault store-cmd`. |
| `passport proxy up` says port 8200 is in use | See *passport proxy up*, `proxy.port-busy`. |

The forwarder, for a CLI without port 8200 (the user runs it):

```bash
docker run -d --name passport-vault-ui --network passport_default -p 127.0.0.1:8200:8200 alpine/socat tcp-listen:8200,fork,reuseaddr tcp-connect:passport-vault:8200
```

Remove it with `docker rm -f passport-vault-ui`, and always before updating
the CLI: a newer `passport proxy up` stops on `proxy.port-busy` while it runs.

## Coming back to an older setup

Setups from skill 0.5 and older ran the Proxy and the Secret Vault
(HashiCorp) themselves: containers `passport-proxy` and `passport-vault` with
this skill's label, files in `~/.passport/onboarding/`. `doctor` shows
`data.proxy` as `skill`.

- **It still works.** The team already has that Proxy, so `passport login`
  just signs in and uses it. The extras use its files. Nothing to do.
- **To move to the CLI's Proxy** (`passport proxy up`, files in
  `~/.passport/proxy/`), in this order, each after the user says yes:
  1. The user deletes the old Proxy Configuration at `<app>/access-proxies`.
     Vault References made for it stop working; the user makes them again.
  2. `passport-onboard legacy remove`: removes only this skill's two
     containers. The Secret Vault's data volume and `~/.passport/onboarding/`
     stay.
  3. The user runs `passport proxy up`, then `passport login`.
  4. `login check`, then `call verify`.

## Coming back to a broken setup

| What broke | What to do |
|---|---|
| Docker isn't running | The user starts Docker Desktop, OrbStack or Colima. |
| A container stopped, or the Secret Vault is locked | The user runs `passport proxy up`: it starts what is stopped. An older setup: `docker start passport-vault passport-proxy`. |
| Proxy not Healthy | `passport proxy status`; then `passport proxy up`, and follow its finding. |
| CLI signed out | `passport login`. |
| `~/.passport/proxy/` deleted | The Proxy's keys are gone. The user deletes the Proxy Configuration at `<app>/access-proxies`, then runs `passport proxy up`; Vault References need making again. |

## Certificate errors on this machine

`curl: (60) unable to get local issuer certificate`, `self signed certificate
in certificate chain`, or Node's `UNABLE_TO_VERIFY_LEAF_SIGNATURE`. Check in
order and stop at the first that's wrong:

1. The trusted CA is this Proxy's: compare
   `openssl x509 -in ~/.passport/ca.pem -noout -fingerprint -sha256` with
   `curl -s <management URL>/ca.pem | openssl x509 -noout -fingerprint -sha256`.
   Different: `passport login` again.
2. macOS trusts it for SSL:
   `security verify-cert -c ~/.passport/ca.pem -p ssl -k /Library/Keychains/System.keychain`.
   Fails: the user runs `passport ca install`.
3. The tool reads the right trust store: curl `SSL_CERT_FILE`, Node
   `NODE_EXTRA_CA_CERTS`, Python `REQUESTS_CA_BUNDLE`.
4. The certificate is current: `passport whoami`. Expired: `passport login`.
5. The destination's own certificate: `passport proxy logs`.
