# Stages

Three steps, then **Where to go from here**: optional extras the user picks
from a list.

1. **Sign up**: the user creates a Passport account in the browser. The
   signup link sends them back here when it's done.
2. **Sign in**: the user runs one command in their own terminal. It installs
   the Passport CLI and runs `passport login`, which signs in, sets up this
   machine and starts a Proxy and a Secret Vault (HashiCorp) in Docker.
3. **Verify**: you run `passport proxy test`, and say Passport is set up.

Every message after the first starts with the progress line: the `line`
field of the last script output (or `status --line`). Copy it exactly as
printed. Values in `<angle brackets>` come from `references/urls.env` or the
script's JSON output. The script is always
`"$SKILL_DIR/scripts/passport-onboard"`; the user never runs it.

Words in **bold quotes** are copy to show as written. Everything else is
guidance for you. Keep every message short: no tables of tools, no
explanations the user didn't ask for. If the user asks why or how, answer in
one or two sentences, then go on.

**The Passport CLI does the setup.** Never script what `passport login`,
`passport proxy up` or `passport proxy test` do.

Run a step's script calls first, then send one message, last in the turn,
with everything the step says to show. When it asks something, end it with a
numbered list and wait. Milestone banners are in `references/banners.md`.

## Start

1. Run `passport-onboard status`. On `unsupported_os`, show its hint and stop.
2. Run `passport-onboard doctor`. You need its output for every step; don't
   show its table.
   - `data.signedIn` true: this machine is set up already. Skip Sign up: run
     `login check` and follow Sign in, item 3.
   - `data.resume` (from `status`) true: follow **Coming back** at the end.
   - Otherwise: show `references/welcome.md` Message 1 and wait.

## 1. Sign up — the user, in the browser

Message 1 holds the link. Show the link only; never open a browser. On
either answer, run `passport-onboard mark signup`, then Sign in, in the same
turn. On 2 (an existing account), add one line to the Sign in message:
**"To start a Proxy on this machine, you need to be an admin of your
team."**

If the user says the signup failed or the page showed something else:
`troubleshooting.md`, "Signing up".

## 2. Sign in — the user, in their own terminal

1. Check `doctor`'s `data.checks` first. Only these rows block this step:
   - `docker` not `ok`: Docker runs the Proxy. Give its `fix`, and say
     **"Start Docker, then tell me."** Never install Docker. Run `doctor`
     again when they say done.
   - `curl` or `jq` missing: ask **"Install <tool>? 1. Yes 2. I'll do it
     myself"**. On yes, run a `brew install` yourself; anything with `sudo`,
     the user runs.
   - `conflict` (the old CLI from npm): ask before the user runs
     `npm uninstall -g @postman/postman-passport`.
   - A port in use, a `Proxy container` that isn't ours, Passport Cloud
     unreachable: give the row's `fix`, then run `doctor` again.
   A missing or old Passport CLI isn't a blocker: the command installs it.
   Other rows (`info`) don't block; don't show them.
2. Then say: **"Step 2: install the Passport CLI and sign in. Run this in
   your own terminal, not in this chat:**

   ```bash
   <data.loginCmd>
   ```

   **It may ask for your password to install the CLI. Then it opens your
   browser: sign in with the account you just made. When it asks `Start a
   Proxy on this machine now? (Y/n)`, press Enter: it starts the Proxy and a
   Secret Vault in Docker, which takes about a minute. Tell me when it says
   you're signed in."**

   When the CLI is installed already, `data.loginCmd` is `passport login`
   alone; say **"Run this in your own terminal"** and drop the password
   sentence. Never run it yourself, and never suggest a `!` prefix: the
   password, the browser and the Proxy question need the user's own terminal.
3. When they say done: `passport-onboard login check`.
   - First, on Linux with `daemonRunning: false`: as its own message: **"On
     Linux, the Passport daemon doesn't start on its own. Run this in your
     terminal:**

     ```bash
     passport daemon start
     ```

     **Tell me when it says it started."** Then `login check` again.
   - `data.proxy` is `cli` and `proxyRunning` true: Passport is set up. Go
     on to Verify straight away, in the same turn, with no message between.
   - `proxyRunning` false with `data.proxy` `cli`, or `data.proxy` `none`
     with `localProxyFiles` true: the Proxy on this machine is stopped. Say
     **"Your Proxy on this machine isn't running. Start Docker if it's
     stopped, then run `passport proxy up` in your terminal. It starts what
     is stopped and changes nothing else. Tell me when it says your Proxy is
     live."** Then `login check` again.
   - `setUp: false`: login didn't finish. Ask what it printed last, and
     follow `troubleshooting.md`, "passport login". If the user says login
     worked, ask them to run `passport whoami`: a `Managed Passport
     credentials could not be verified` error is not MDM; they run
     `passport setup`. `signedIn: true` with it
     most often means a member of a team with no Proxy, or the Proxy
     question answered `n`.
   - `mode` is `managed`, or `data.proxy` is `none` with `setUp: true` and
     `localProxyFiles` false: the team's Proxy runs elsewhere, and this machine uses it. Passport is set
     up: skip Verify, say so in one line, and show **Where to go from here**.
   - `data.proxy` is `skill`: an older setup that still works;
     `troubleshooting.md`, "Coming back to an older setup". Go on to Verify.
   - `data.proxy` `cli`, `proxyRunning` true, `data.proxyStatusOk` false: say in one line what
     `data.proxyStatus` reports, and its fix, before Verify.

## 3. Verify — the agent

1. Run `passport-onboard call verify`. It runs `passport proxy test`, which
   registers a demo API in your team (Namespace `Passport demo`), stores the
   demo key in the Secret Vault, and calls the demo API through the Proxy
   with only a secret reference. Never run `passport proxy test` yourself.
2. On a pass, one message: the *It works* banner, then **"Passport is set
   up. `passport proxy test` called a demo API through your Proxy with only a
   secret reference, `{{vault:<data.pointer>}}`. The Proxy added the real
   key, and the API accepted it."** Then: **"See what was just created, with a
   short tour: open `<PASSPORT_APP_URL>/setup` and click *Show me what was
   created*."** Then **Where to go from here**, in the same message.
3. On `proxy_test_failed`: read `error.logs`, say in one or two lines what
   the CLI says is wrong, and give its fix; `troubleshooting.md`, "passport
   proxy test". On `no_local_proxy`: as `login check` with `data.proxy`
   `none`.

## Where to go from here — optional, the user picks

Say **"What next? Pick one:"**, then this numbered list, and wait. Show all
five every time, with the same numbers in the same order. Once
`data.extras.keySecured` is true (`status`), add **"(done)"** after option 4.

1. **"Add your own API: an API you really call. Its key goes into your
   Secret Vault, and your calls hold only a secret reference."**
2. **"How Passport works: what runs where, a tour of what was just created
   in the app, and the call with a secret reference, run by you."**
3. **"Invite your team, and run the Proxy in the cloud."**
4. **"Let your agent call the Passport API: your Passport API key goes into
   the Secret Vault, so I set up Passport with only a secret reference."**
5. **"Done for now."**

When an option is done, end that message with the list again.

- **Add your own API**: follow **Secure your own API** below.
- **How Passport works**: follow **How Passport works** below.
- **Invite your team**: one message, then the list. **"Your Proxy runs on
  this machine and listens only on this machine, so your team can't use it.
  For a team:**

  **1. Run the Proxy in your own cloud or cluster:
  `<PASSPORT_DOCS_DEPLOY_URL>`.**
  **2. Make it your team's default Proxy at
  `<PASSPORT_APP_URL>/access-proxies`.**
  **3. Invite your team at `<PASSPORT_APP_URL>/org/members`: click *Invite
  people*. Each of them installs the CLI and runs `passport login`, and
  asks for access in the app; you approve it.**

  **Vault References are made for one Proxy, so make them again for the new
  one."**
- **Let your agent call the Passport API**: follow **Secure your Passport
  API key** below.
- **Done for now**: if `data.extras.setupKeyInFile` is true, say **"Your
  Passport API key is still in `~/.passport/onboarding/api-key.env`. Say
  "secure my Passport API key" any time, or revoke the key in the app."**
  Then: **"Continue in the Passport app: `<PASSPORT_APP_URL>/setup`. Say
  "set up passport" any time to come back to this list."** Then one line for
  the user's other terminals. On macOS: **"A terminal that was open before
  you signed in needs `eval "$(passport daemon shellenv)"` once; after you
  restart your terminal app, new ones get Passport on their own."** On Linux:
  **"Add `eval "$(passport daemon shellenv)"` to your `~/.bashrc`, so new
  terminals use Passport."**

## How Passport works — optional

1. Show the diagram from `references/welcome.md`, "How Passport works".
2. Then the tour, in the same message: **"Now see it in the app. Open
   `<PASSPORT_APP_URL>/setup` and click *Show me what was created*: a short
   tour of each part of the demo, where it lives in Passport."** Always the
   full `/setup` link, never the app's home page.
3. Then what `passport proxy test` made, as a table: object, *What it is*.

   | Object | What it is |
   |---|---|
   | Proxy Configuration | **"The app's record of your Proxy, named after this machine."** |
   | Namespace | **"`Passport demo`. Groups the demo API and the rules for who may call it."** |
   | Resource Group | **"`Passport demo API`. The API, with its Endpoints."** |
   | Vault Reference | **"`demo`. Says where the key lives: in the Secret Vault, at `secret/demo-api-key`. It holds only that path, never the key."** |
   | Endpoint | **"The call Passport protects: `GET <PASSPORT_DEMO_API_HOST>/`, with the key in `x-demo-api-key`."** |
   | Access Grant | **"Your permission to call it, for 7 days. It gives you your secret reference, `{{vault:…}}`: what goes in your call where the key would be."** |

   Under it: **"The Proxy's files are in `~/.passport/proxy/`: its settings,
   its two private keys and the Secret Vault's keys. You never edit them.
   To see the demo key in the Secret Vault, open http://127.0.0.1:8200/ui
   and sign in with *Token*: on a Mac, `pbcopy <
   ~/.passport/proxy/vault/root-token` copies it."** Never print the token
   or read it yourself.
4. Then the call, run by the user, in the same message. Run
   `passport-onboard call plan` first. Say: **"Try it yourself. In your
   terminal, first run this, so that tab uses Passport:**

   ```bash
   eval "$(passport daemon shellenv)"
   ```

   **Then the call, with a secret reference where the key would be:**

   ```bash
   <data.after>
   ```

   **It answers `<data.expected>`. Your command held only the secret
   reference; the Proxy swapped in the real key on the way. Tell me when
   you've run it."**
5. When they say done: `passport-onboard call check`.
   - `pass: true`: **"The Proxy saw your call. See it in the Proxy's
     console: `<data.console.url>`, username `admin`, password
     `passport-local`, under *Activity*."** Then the list.
   - `seen: false`, or they saw `"status":"rejected"`: `troubleshooting.md`,
     "The user's call".

## Secure your own API — optional, plan shown first

The same thing the demo API showed, for an API the user really calls: a
Namespace, a Resource Group, a Vault Reference, an Endpoint and an Access
Grant.

1. You call Passport's API to create the objects, with a Passport API key or,
   once it's secured, with its secret reference. If
   `data.extras.keySecured` is false, follow **The Passport API key** below
   first.
2. Ask in one message: which API it is, its host, the call they make today
   (method and path), which header carries the key, and whether the value is
   `Bearer <key>` or the key alone. **"If you paste your usual command,
   replace the key with `KEY` first. Never paste the key here."**
3. `passport-onboard own plan --name <short name> --host <host> --method
   <METHOD> --path <path> --header <header> [--scheme Bearer]`. Prefer a path
   with a trailing `*` (like `/v1/*`) so it covers their other calls too. On
   `bad_input`, fix the value and run it again. Show the plan as a table:
   the secret `secret/<data.vault.path>`, then each object with its name and
   what it is. End with a numbered list: **"Create these? 1. Create
   these 2. Not now"**.
4. Say: **"Run this in your terminal tab. It asks for the key and writes it
   straight into the Secret Vault (HashiCorp), with no file:**

   ```bash
   <data.saveCmd>
   ```

   **Nothing appears while you paste. Press Enter and wait for `Saved to the
   Secret Vault (HashiCorp)`. You can see it afterwards at
   http://127.0.0.1:8200/ui (sign in with *Token*, from
   `~/.passport/proxy/vault/root-token`)."** Never run it yourself.
5. When they say done: `passport-onboard own apply`. `saved: false`: the key
   isn't there yet; give `data.saveCmd` again. Otherwise show one row per
   object (name, created or already there; no IDs). If the Access Request
   isn't approved, show the hint and wait.
6. Write their call for them, from what they told you, with `data.header` in
   place of the key's header, and say: **"Run your call like this, in a terminal
   that uses Passport (one opened before you signed in needs `eval "$(passport
   daemon shellenv)"` first):**

   ```bash
   curl -s -H '<data.header>' https://<host><path…>
   ```

   **It carries only a secret reference."**
7. When they say done: `passport-onboard own check`.
   - `pass: true`: start with the *Secured* banner, then: **"Your call
     carried only the secret reference, and `<host>` got the real key: it answered
     `<data.originStatus>`. Delete the key from wherever it lived before, a
     `.env` file or your shell history; the Secret Vault (HashiCorp) has it
     now. On `<PASSPORT_APP_URL>/setup`, tick *My request went through and the
     API received the real key* under *Add your own API*."** Then the **Where to go from here** list.
   - `seen: false` or `call_failed`: relay the hint; `troubleshooting.md`,
     "The user's call".

## Secure your Passport API key — optional, plan shown first

1. Say: **"Agents set up Passport through its API, and that needs a Passport
   API key. I'll protect it the way Passport protects the demo key. It goes
   into the Secret Vault (HashiCorp), Passport's own API gets registered, and
   you and your agents call it with a secret reference."** Then follow **The
   Passport API key** below, if `data.extras.setupKeyInFile` is false.
2. `passport-onboard handson plan`. Send the plan as a table (object, name,
   what it is): the secret `secret/passport/api-key` in the Secret Vault
   (HashiCorp), then the five objects, then a last row: `api-key.env` is
   deleted once the call with the secret reference works. Say the Access Request is for
   90 days, the longest there is, because this grant keeps your access to the
   Passport API working. End with a numbered list: **"Create these?
   1. Create these 2. Not now"**.
3. `passport-onboard handson apply`. It copies the key from `api-key.env`
   into the Secret Vault (HashiCorp) and creates the objects. If the Access
   Request isn't approved, show the hint and wait. Otherwise run
   `handson verify` straight away.
4. One message after `handson verify`. Start with the *Secured* banner, then
   one row per object `handson apply` made (no IDs), then the Namespaces
   it returned, then say: **"I called Passport's API with only your secret reference.
   I also deleted `api-key.env`: the key now lives only in the Secret Vault
   (HashiCorp). You can make the same call in your tab:**

   ```bash
   <data.userCall>
   ```

   **Passport's own API skips the daemon, so this call uses `passport
   request`, which goes to the Proxy directly."** Then: **"On
   `<PASSPORT_APP_URL>/setup`, *Add your own API* now shows this API. Tick *My
   request went through and the API received the real key* to finish it."**
   Then: **"This machine, and I, now call Passport's API with only a secret reference:
   the key is in the Secret Vault, behind the Proxy. Ask me to set up anything
   in Passport: the passport-public-api skill does it this way."**

   If it fails: `passport-onboard handson check`. Show each missing item with
   its `why`, then run `handson apply` again.
5. In the same message, a numbered list: **"Rotating the key shows what
   the secret reference is for: the key changes, and your secret reference doesn't. Rotate it
   now? 1. Rotate the key now 2. Not now"**, and wait. On *Not now*, show the
   **Where to go from here** list.

## Rotate the key — optional

The new key goes straight into the Secret Vault (HashiCorp), as a new version
of the same secret. No file is involved.

1. `passport-onboard handson rotate plan`. Say: **"Run this in your terminal
   tab. It asks for a new key and writes it straight into the Secret Vault
   (HashiCorp):**

   ```bash
   <data.saveCmd>
   ```

   **Don't paste it here. Nothing appears while you paste. Press Enter and
   wait for `Saved to the Secret Vault (HashiCorp)`."** Don't repeat where to
   get the new key: the command's prompt says it.
2. When they say done: `passport-onboard handson rotate check`. `saved:
   false`: give `data.saveCmd` again. `same_key`: relay the hint. Otherwise
   say: **"The Secret Vault (HashiCorp) now holds the new key, as version
   `<data.newVersion>`. Your secret reference is still `<data.pointer>`. Now revoke
   the old key in the app (`<PASSPORT_APP_URL>/me/api-keys`): it's the one
   you created first."**
3. When they say done: `passport-onboard handson finish`. If the old key still
   works, revocation takes about 45 seconds; wait and run it again. The call
   can take up to a minute to pass, because the Proxy caches a secret for
   60 s. On a pass, say: **"The old key is revoked, so any copy of it still on
   this machine, in a file or your shell history, is now useless. The same
   call still works:**

   ```bash
   <data.userCall>
   ```

   **Your secret reference didn't change, so nothing that uses it had to change. With
   Passport, you rotate a key in the Secret Vault, never in code or config.
   And no Passport API key is on this machine any more: this machine, and I,
   use Passport's API through the Proxy alone."** Then the **Where to go from here**
   list.

## The Passport API key — for the extras

Both extras create objects through Passport's public API, which takes a
Passport API key. Setup itself doesn't need one: `passport login` and
`passport proxy test` use your sign-in.

1. `passport-onboard key check`. `saved: false`: say **"I need a Passport API
   key to create these. Run this in your terminal tab. It tells you where to
   get the key, then waits for it:**

   ```bash
   <data.saveKeyCmd>
   ```

   **Don't paste the key here. Nothing appears while you paste. Press Enter
   and wait for `Saved to ~/.passport/onboarding/api-key.env.`"** Give
   `data.saveKeyCmd` exactly: the key never appears in it, so it stays out of
   shell history. Never run it yourself, and don't suggest a `!` prefix: it
   reads from the user's keyboard, which only their own terminal has. Don't
   repeat where to get the key: its prompt says it.
2. When they say done: `key check` again. On `not_admin`, `key_rejected`,
   `key_not_a_key` or `team_mismatch`, show the hint and wait. On a pass, say:
   **"Your key works. Note: a key in a file isn't safe, since any program
   running as you, including me, can read it. *Let your agent call the
   Passport API* moves it into the Secret Vault (HashiCorp)."** Say *Note*,
   never *Warning*.

## Coming back

When `status` shows `data.resume: true`:

1. You ran `doctor` already at the start; things change between sessions.
   `data.proxy` `skill` means an older setup: `troubleshooting.md`, "Coming
   back to an older setup".
2. Not done yet: one line on what's done, then carry on from the next step
   (`data.next`): `signup` is Message 1, `login` is Sign in, `verify` is
   Verify. Don't repeat finished steps.
3. Everything done: run `login check`. Set up: one line, **"Passport is set
   up on this machine."**, then the **Where to go from here** list. Never
   just say "already set up". Something broken: `troubleshooting.md`,
   "Coming back to a broken setup".
