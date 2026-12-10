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
| `no_local_proxy` | `call verify`: no Proxy runs on this machine | If the team's Proxy runs elsewhere, Passport works through it: skip the test. To run one here, the user runs `passport proxy up`. |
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

## passport login

The user runs it in their own terminal; ask what it printed.

| It printed | Cause / fix |
|---|---|
| `Start a Proxy on this machine now? (Y/n)` | The team has no Proxy. The user answers **Y**; login starts one (`passport proxy up`) and finishes setup. |
| No question, and `passport proxy up` under *To fix* | No terminal to ask on (run with `!` in the chat, or piped), no `docker` on PATH, or the user answered `n`. The user runs `passport proxy up` in their own terminal, then `passport login`. |
| `has no Proxy yet` and *Send an admin* | The user is a member. An admin of the team starts a Proxy; then the user runs `passport login` again. |
| `your account isn't in a Passport organization` | A new account with no team. The user creates one at `doctor`'s `data.links.signup`, or accepts an invitation, then runs `passport login` again. |
| `isn't ready`, `Not connected` or `setup expired` | The team's Proxy runs elsewhere and isn't Healthy. An admin fixes it at `<app>/access-proxies`; or, as an admin, the user runs `passport proxy up` to run it on this machine. |
| `Login succeeded, but Passport credentials were not refreshed` | Setup failed after sign-in. The user runs `passport login` again; `passport doctor` says why. |
| `Default authentication details already exist: Override it / Store as an alias / Abort` | `passport login` run again on a machine already signed in. The same account: **Override it**. |
| `Use Passport from your coding agent: install the skill…` | The CLI's hint for this skill. The user already has it: carry on. |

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
| A port in use | Something else listens on 127.0.0.1:8443 or 8081. The user stops it. |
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
| The reference is passed through as not covered by its grant, though the grant exists | The local Proxy (v0.14.0, pinned by the CLI) can't match an Endpoint `host` stored with a port. Recreate the Endpoint with a bare host, then `passport refresh`. |
| `failed to decrypt vault reference: <uuid>` | The Reference was encrypted for another Proxy. Create it again now that yours is the team's Proxy. |
| Secret value empty or not found | The Secret Vault path or key is wrong: path relative to `secret/`, value under the key `value`. `vault check <path>` reports both. |
| Endpoint works but isn't in the app | It has no Resource Group. Attach one. |
| `code=WORKOS_REAUTH_REQUIRED` | The CLI's login lapsed: `passport login`. |
| `echo $HTTPS_PROXY` is empty after login | The terminal predates login. Run `eval "$(passport daemon shellenv)"` in it, or quit the terminal app and open it again. |

## The user's call

The sample call in the welcome, before setup, answering
`{"status":"rejected",…}`: the command was changed on the way, most often by a
paste that lost or curled a quote. Its `key` shows what arrived. Copy it again
from the welcome and paste it as one line.

The user runs the after command in their own tab; you can't see it. Ask what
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
