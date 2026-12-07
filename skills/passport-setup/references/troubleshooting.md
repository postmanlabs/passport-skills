# Troubleshooting

Find the script's `error.code` in the first table; symptoms seen outside the
script follow. Stop at a failure, show the user what happened and the fix, and
don't retry silently. What has been tested is in `verification.md`.
`passport-onboard doctor` checks this setup's tools; `passport doctor` is the
CLI's own health check.

## Script error codes

| `error.code` | What it means | Fix |
|---|---|---|
| `unsupported_os` | Not macOS or Linux | Stop. Windows isn't supported yet. |
| `missing_tool` | A tool the step needs is absent | Run `doctor`; stage 3. |
| `name_taken` | A container named `passport-vault` or `passport-proxy` exists but this skill didn't make it | Never touch it. The user renames or removes it. |
| `docker_network`, `docker_volume`, `vault_start`, `vault_not_ready` | Docker couldn't start the Secret Vault (HashiCorp) | Check Docker is running; `docker logs passport-vault`. |
| `vault_init`, `vault_unseal`, `vault_kv`, `vault_seed` | The Secret Vault (HashiCorp) started but a setup command failed | `docker logs passport-vault`; rerun `vault up` (it's safe to repeat). |
| `vault_key_missing` | The Secret Vault (HashiCorp) is locked and its unseal key is gone | See **Secret Vault (HashiCorp) data lost**. |
| `vault_down`, `vault_first` | A later step needs the Secret Vault (HashiCorp) running | `vault up`. |
| `keygen` | openssl couldn't create the Proxy's keys | Check `openssl version`; rerun `proxy prepare`. |
| `prepare_first` | `api-key.env` and `proxy.env` don't exist yet | `proxy prepare`. |
| `key_empty` | `PASSPORT_API_KEY` in `api-key.env` is blank: the user pressed Enter before pasting, or the clipboard was empty | The user copies the key again and reruns the command in `error.hint`. |
| `key_not_a_key` | The saved key has spaces or shell characters: the clipboard held something else, often the save command itself | The user copies the key again and reruns the command in `error.hint`. |
| `key_rejected` | Passport Cloud refused the API key (401/403) | The user creates a new key at `<app>/me/api-keys` and saves it with the command in `error.hint`. |
| `not_admin` | The key belongs to a team member | The user creates the key as a team admin, or signs up fresh with a new team. |
| `other_proxy_configuration` | The team already has a Proxy Configuration that isn't the one in `proxy.env` | The user deletes it in the app. The skill never deletes it. |
| `team_unknown` | `PASSPORT_PROXY_ALLOWED_TEAM_IDS` is blank: the user missed the team line, or the app gave two lines | Take the API key first, with the Proxy stage's opening for it (stages.md, Deploy the Proxy, item 3), then `proxy start` again: it checks the key and reads the team from it. Don't ask for the line again. |
| `team_mismatch` | The API key is for another team than the Proxy's lines | The user creates the key in the team they signed up with and saves it again; `key check`. |
| `proxy_not_ready` | The Proxy runs but didn't finish starting in 60 s | Read `error.logs`; say in one or two lines what it says is wrong. |
| `proxy_id_empty`, `proxy_token_empty` | `PASSPORT_PROXY_ID` or `PASSPORT_PROXY_TOKEN` in `proxy.env` is blank | The user copies both lines from the Proxy Configuration in the app and runs the save command from the Proxy stage (step 4). If they ran it already, look for `enrollment_paste_bad` first. |
| `enrollment_paste_bad` | The save command ran, but the paste didn't hold both `PASSPORT_PROXY_ID=…` and `PASSPORT_PROXY_TOKEN=…` (one line only, or something else on the clipboard). The script deleted it | The user copies both lines again with the copy button and reruns the command in `error.hint`. |
| `image_pull` | The Proxy image couldn't be downloaded | See **Proxy image**. |
| `proxy_run` | `docker run` failed for the Proxy | Ports 8443/8081 (and 443/80 with the `.localhost` names) must be free: `doctor`. |
| `proxy_crashed` | The Proxy exited or keeps restarting; the script stopped it | Read `error.logs`: the Proxy names the setting or key at fault. Fix it, then rerun `proxy start`. Keys that don't match what Passport Cloud holds: **Proxy keys lost**. |
| `proxy_env_duplicate` | `proxy.env` has `PASSPORT_PROXY_ID` or `PASSPORT_PROXY_TOKEN` twice: the user edited it by hand and pasted the app's lines next to the empty ones, not over them | The user deletes the empty line of each pair and saves. |
| `proxy_not_found` | No Proxy Configuration in the team has the `PASSPORT_PROXY_ID` in `proxy.env` | The user copies both lines again from the app and saves them with the command in `error.hint`. |
| `proxy_setup_expired` | The enrollment token expired or was revoked before the Proxy registered | The user makes a new token on the Proxy Configuration page (`<app>/access-proxies`) and saves it with the command in `error.hint`; rerun `proxy start`. |
| `proxy_disabled` | The Proxy Configuration is disabled in the app | The user enables it, then rerun `proxy start`. |
| `proxy_not_healthy` | After 90 s Passport Cloud still reports `not_connected` (never registered) or `unreachable` (no heartbeat for 3 minutes); the Proxy keeps retrying | Read `error.logs` for the reason (token refused, wrong Proxy ID, clock, network). Fix it, then rerun `proxy start`. |
| `refresh_failed` | `passport refresh` failed | `passport login` again. |
| `cli_signed_out` | The CLI's sign-in expired mid-call (`WORKOS_REAUTH_REQUIRED`) | `passport login`, then rerun the step. |
| `demo_first`, `verify_first`, `plan_first`, `apply_first`, `secure_first`, `rotate_first` | A step ran out of order | Run the step the hint names. |
| `bad_input` | `own plan` or `vault store-cmd` got a value it can't use | Fix the value the hint names and run it again. |
| `call_failed` | The user's call reached the Proxy, but the API didn't accept it (the demo API: anything but 200; their own API: 4xx/5xx) | See **The user's call**. For their own API, a 401/403 means the stored key is wrong or the header needs a scheme: `own plan … --scheme Bearer`, then `own apply`. |
| `key_not_in_file` | Securing the key: it's in neither `api-key.env` nor the Secret Vault (HashiCorp) | The user creates a key and saves it with the command in `error.hint`; rerun `handson apply`. |
| `vault_write` | Writing the key into the Secret Vault (HashiCorp) failed | `vault up`, then rerun the step. |
| `same_key` | Rotating: the key the user stored is the one the Secret Vault already had | The user creates a new key in the app and runs the command in the hint again. |
| `saved: false` (`own apply`, `handson rotate check`) | The user's store command hasn't written the key to the Secret Vault yet: not run, nothing pasted, or the Secret Vault was stopped | Give `data.saveCmd` again; `Nothing saved.` means the paste was empty. |
| `rotate_failed` | After rotating, the call with the secret reference still fails after the Proxy's 60 s secret cache | The new key may be wrong or revoked: rotate again with a fresh key. |
| `grant_missing` | Approved, but the Access Grant isn't visible yet | Wait a minute; rerun `demo apply` (or `handson apply`). |
| `no_pointer` | The client certificate has no secret reference for the Endpoint, even after `passport refresh`: no active Access Grant covers it yet | Check the Access Grant in the app (pending, expired, or on another Resource Group), then rerun. |
| `demo_failed`, `handson_failed` | The call through the Proxy didn't pass | The hint shows only part of the response. Capture it in full as in `references/read-response.md`, then see **Calls through the Proxy**. |
| `api_error` | The public API returned an unexpected status, or no reply at all (status `000`: network or VPN) | Show the status and its `code`; don't retry. |

## Calls through the Proxy

| Symptom | Cause / fix |
|---|---|
| Any `X-Passport-` response header | Follow `references/read-response.md`. The rows below are fixes for this local setup only after that docs step. |
| `x-passport-proxy-error: unsupported-vault-type` | The Vault Reference's vault type isn't one this Proxy reads. Use HashiCorp. |
| `x-passport-proxy-error: vault-error` | The Secret Vault (HashiCorp) is down, sealed or unreachable: `vault up`, then the call again. |
| Demo API answers 401 with `"key":"{{vau…"` | The secret reference arrived unchanged. Check the response as in `references/read-response.md`: if it lists the reference as passed through, the docs say why. With no `X-Passport-` header at all, the request skipped the Proxy: an old terminal without `HTTPS_PROXY`, or a `NO_PROXY` host. Otherwise the reference isn't the UUID from `passport whoami --json` (for example a Vault Reference's name, or a typo). |
| The reference is passed through as not covered by its grant, though the grant exists | This setup's Proxy (v0.14.0) can't match an Endpoint `host` stored with a port. Recreate the Endpoint with a bare host, then `passport refresh`. |
| `Dry run  not supported, the request was sent` | The Proxy is too old for dry-run, so the request reached the API. Check whether it changed anything there and tell the user; don't use `--dry-run` with this Proxy again. |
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
| `Passport daemon is not running` from the `eval` line | `passport daemon start --skip-vpn-check` (Linux needs it after every reboot), then the `eval` line again. |
| `cannot reach https://(unknown — run setup first)/knockknock` from `passport daemon start` | Not a setup problem: CLI 0.9.6's pre-start check calls the wrong address for a Proxy on this machine. Run `passport daemon start --skip-vpn-check`. |
| `curl: (35)` or `curl: (60)`, a certificate or TLS error, such as `block type is not 01` | curl doesn't trust the Proxy's certificate for the API. Most often the machine already trusts another Passport Proxy's CA with the same name, and curl picks the wrong one. A Proxy this setup starts names its CA `passport-proxy-<Proxy ID>` (`PASSPORT_PROXY_CA_COMMON_NAME` in `proxy.env`); older Proxies, and ones set up on this machine before, all use `passport-proxy`. Fix for this call: add `--cacert ~/.passport/ca.pem` to the command. To fix it for good, remove the old Passport CAs from the system trust store. |
| `curl: (56)` or `502` | The daemon, the Proxy or the API failed the call. Ask them to run it again with `curl -v` and follow **Calls through the Proxy**. `call verify` tells whether the Proxy works. |
| The right answer, but `call check` doesn't see it | The call went through another Proxy, such as one a team admin set up on this machine before. `passport whoami` names the Proxy the CLI uses. |

## Proxy image

The Proxy image in `references/urls.env` is public. A `404`, `403` or
`denied` on download means Docker can't reach the registry or the tag in
`urls.env` is wrong. Check the network first. Never ask for registry
credentials.

## Proxy keys lost

`~/.passport/onboarding/keys/ref.pem` decrypts every Vault Reference made
for this Proxy. If it was deleted or changed, Passport Cloud refuses the Proxy
(`409`) and old References can't be decrypted. Explain this and stop: there's
no automatic fix. The user can delete the Proxy Configuration in the app and
start the Proxy stage again; the sample API's and the first API's References
then need creating again.

## Secret Vault (HashiCorp) data lost

If the `passport-vault-data` volume or `~/.passport/onboarding/vault/` is
gone, run `vault up`: it creates a fresh Secret Vault (HashiCorp), stores the demo secret again
and writes the new `VAULT_TOKEN` into `proxy.env`. Then `proxy start` (it
recreates the Proxy so it reads the new token). The user stores the first API's
secret again in the Secret Vault (HashiCorp) UI. References keep working: they point at paths.

## Coming back to a broken setup

| What broke | What to do |
|---|---|
| Docker isn't running | The user starts Docker Desktop, OrbStack or Colima. |
| A container stopped | `vault up` / `proxy start` start it again. |
| Secret Vault (HashiCorp) locked | It unlocks itself at start; if not, `vault up` unlocks it. |
| Proxy not Healthy | `proxy start` again, then follow its error code above. |
| CLI signed out | `passport login`. |
| The API key's team differs from the one recorded | Ask which team to continue with; a different team starts again from the sign-in step. |
| `~/.passport/onboarding/` deleted | **Proxy keys lost**: explain and stop. |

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
5. The destination's own certificate: read `docker logs passport-proxy`.
