# Stages

Eight stages in order, then **Where to go from here**: optional extras the
user picks from a list. The user sees the stages as three steps: **Get
ready** (Choose your setup to Sign in to the app), **Get the Proxy live** (the Secret
Vault and the Proxy) and **Verify** (the test call with the sample API).
Passport is set up once the Proxy is live; say so, and present the last step
as checking that it works. Talk about those three steps, never "8 stages" or a stage's number.
Every stage message starts with the progress line from
the `line` field of the last script output (or `status --line`), which
counts the three steps. Copy that line exactly as printed: never redraw its
bar or reword it. Values in `<angle brackets>` come from
`references/urls.env` or from the script's JSON output. The script is always
`"$SKILL_DIR/scripts/passport-onboard"`; the user never runs it.

Words in **bold quotes** are copy to show as written. Everything else is
guidance for you.

The user picks one of two modes at the start (`status`'s `data.mode`). In
`guided` (learn as you go), or with no mode (a setup from an older version),
follow the stages as written. In `quick`, follow
them too, but show what **Quick setup** below says instead of their copy.

Between two script calls in one turn, agents tend to only think what a step
says to show, and never send it; the user sees a one-line summary of the
thought. A menu shows only its question. So run a step's script calls first,
then send one message, last in the turn, with everything the step says to
show (a banner, a table, a link, a command). When that message asks
something, ask it as *choices as a list*: a numbered list at its end, then
wait. Use the menu tool only where a step says *menu*. Milestone banners are
in `references/banners.md`.

## 1. Choose your setup — the user

1. Run `passport-onboard status`. On `unsupported_os`, show its hint and stop.
   If `data.resume` is true, follow **Coming back** at the end of this file.
2. Show `references/welcome.md` Message 1 as written, and wait for the reply.
   It asks quick or learn-as-you-go; welcome.md says what each answer runs.

## 2. How Passport works — agent, learn as you go only

welcome.md Messages 2 (the user's curl) and 3 (the diagram and the plan).
Message 3 opens the prerequisites message. `mode quick` marks this stage done.

## 3. Check prerequisites — agent, the user approves installs

1. `passport-onboard doctor`. The message starts with welcome.md Message 3
   (learn as you go) or Quick setup's first line. Show `data.checks` as a table: tool, why it's
   needed here, status. Never hide a row. Rows other than tools (a busy port,
   Passport Cloud unreachable) appear only when they fail.
2. All `ok`/`info`: in the same message, the account question (Sign in to
   the app). Otherwise end it with *choices as a list*: **"1. Install what's
   missing 2. I'll do it myself"**.
3. Install only after a yes. Run `brew install …` yourself. Anything with `sudo`,
   and the Passport CLI installer (it asks for the user's password), the user
   runs in their own terminal: give the exact `fix` command from the check.
   Never install Docker; give its link.
4. `conflict` (old community CLI from npm): ask before the user runs
   `npm uninstall -g @postman/postman-passport`.
5. Run `doctor` again until `data.ready` is true.

## 4. Sign in to the app — user

*Choices as a list*, at the end of the prerequisites message: **"Which
Passport account? 1. Create a new account (recommended) 2. Use an existing
account"**.

- New: **"Open this link and sign up: `<data.links.signup>`. A new signup
  makes you the admin of a new team."** Show the link only; never open a
  browser.
- Existing: **"You need to be an admin of that team, or sign up fresh with a new
  team."** Send them to `<data.links.app>`.

Both links come from `doctor`'s output; use them as they are.

Wait until they say they're signed in, then `passport-onboard mark account`.

## 5. Start the Secret Vault — agent

Run `passport-onboard vault up`, then go straight on to `proxy prepare`.
The Proxy stage's first message starts with: **"The Secret Vault (HashiCorp)
is running in Docker on this machine, at `<data.ui>`. It holds the real
secret values; Passport Cloud never sees them. I stored the key from your
first curl in it, at `secret/demo-api-key`."**

## 6. Deploy the Proxy — user and agent

The Proxy needs no Passport API key: the app's lines carry its team. The key
comes in the next step, to register the sample API.

1. Run `passport-onboard proxy prepare`, then say: **"I made two private keys
   for the Proxy and two files, in `~/.passport/onboarding/`:**

   - **`keys/ca.pem` signs the client certificate that tells the Proxy who you
     are.**
   - **`keys/ref.pem` decrypts your Vault References. Passport Cloud encrypts
     them for this Proxy only.**
   - **`proxy.env` holds the Proxy's settings. I filled in all but its ID,
     enrollment token and team, which you save next. Read it to see how your
     Proxy is configured.**
   - **`api-key.env` will hold a Passport API key. You save it once the Proxy
     is live, so I can verify the setup with a sample API.**

   **You never edit the keys."**
2. The Proxy Configuration, in the same message. Say: **"Now the Proxy's ID,
   enrollment token and team. Run this in the terminal tab you opened at the
   start, not in this chat:**

   ```bash
   <data.saveProxyCmd>
   ```

   **Any name works for the Proxy Configuration. Nothing appears while you
   paste, like a password prompt for `sudo`: that keeps the token off your
   screen. Press Enter and wait for `Saved to
   ~/.passport/onboarding/proxy-enrollment.env.` Alternatively, do it by
   hand: copy the lines from `<PASSPORT_APP_URL>/access-proxies` and paste
   them over the empty `PASSPORT_PROXY_ID=`, `PASSPORT_PROXY_TOKEN=` and
   `PASSPORT_PROXY_ALLOWED_TEAM_IDS=` lines in
   `~/.passport/onboarding/proxy.env`."** Give `data.saveProxyCmd` from
   `proxy prepare` exactly: the token never appears in it, so it stays out of
   shell history. It works in bash and zsh. Never run it yourself, and don't
   suggest a `!` prefix: it reads from the user's keyboard, which only their
   own terminal has. Don't repeat where to get the lines: its prompt says it.
   When the Proxy starts, the script moves the lines into `proxy.env` and
   deletes `proxy-enrollment.env`.

   If the app shows only the enrollment token, open `proxy.env` for them
   instead and tell them to paste the token after `PASSPORT_PROXY_TOKEN=`,
   and the Proxy ID (in the Proxy Configuration list) after
   `PASSPORT_PROXY_ID=`.
3. When they say done: `passport-onboard proxy start`.
   - `team_unknown`: the paste had no team line (the user missed it, or the
     app gave two lines). Don't ask for the line again. Take the API key now,
     with Set up a test call, item 1, but open with **"Your Proxy needs to
     know which team it serves. A Passport API key tells me."** in place of
     everything before *Run this in your terminal tab*: the Proxy isn't live
     yet, so never say "Passport is set up" here. When they say done: `key
     check`, which writes the team into `proxy.env`, and on a pass `proxy
     start` again in the same turn, with no message between them (item 2's
     "Your key works…" claims a Healthy Proxy, which isn't running yet).
     `proxy start` then waits for Passport Cloud to report the Proxy Healthy
     and returns `cloudStatus` healthy: carry on from that case below.
   - `data.cloudStatus` is `"unchecked"` (the usual case): the Proxy is up on
     this machine; Passport Cloud confirms it in the next step. One message
     holds the *Proxy live* banner, then **"Your Proxy is running. Open
     `<data.accessProxiesUrl>`: your Proxy Configuration now shows
     **Healthy**, which means it registered with Passport Cloud. Its console,
     at `<data.consoleUrl>`, lists every request it allows or refuses; I'll
     show you your first one there after the sample API call. Sign in with
     username `admin` and password `passport-local`; both are in
     `~/.passport/onboarding/proxy.env`, under *Proxy console*, which also
     says how to change the password."**, then step 7, item 1, in the same
     message.
   - `data.cloudStatus` healthy (the key was already saved): the same message,
     with **"Your Proxy is registered and Healthy."** in place of its first
     two sentences, then run `demo plan` straight away and show the plan.
   - `data.cloudStatus` null: Passport Cloud couldn't be asked. Read
     `data.logs`, say in one line whether the Proxy looks registered, and ask
     them to check it shows Healthy in the app.
   - An error that has `error.logs`: read them and tell the user in one or two
     lines what the Proxy says is wrong and what to change; never paste the
     logs.

## 7. Set up a test call — agent, plan shown first

The API key first, unless `key check` already passed (it did when the Proxy
started with `cloudStatus` healthy): then go straight to item 3.

1. The API key. Say: **"Passport is set up. Now I can help you verify it,
   with a test call to a sample API. To register that API, I need a Passport
   API key. Run this in your terminal tab. It tells you where to get the key,
   then waits for it:**

   ```bash
   <data.saveKeyCmd>
   ```

   **Don't paste the key here. Nothing appears while you paste. Press Enter
   and wait for `Saved to ~/.passport/onboarding/api-key.env.`
   Alternatively, do it by hand: create a key at
   `<PASSPORT_APP_URL>/me/api-keys`, open `~/.passport/onboarding/api-key.env`
   and paste it after `PASSPORT_API_KEY=`."** `data.saveKeyCmd` comes from
   `proxy prepare` (run `status` or `proxy prepare` again if it's no longer in
   view); the same rules as the Proxy's command apply. Don't repeat where to
   get the key: the command's prompt says it.
2. When they say done: `passport-onboard key check`. It checks the key is an
   admin's, for the same team as the Proxy, and that Passport Cloud reports
   your Proxy Healthy (`data.proxyCloudStatus`). On `not_admin`,
   `key_rejected`, `team_mismatch`, `other_proxy_configuration` or
   `proxy_disabled`, show the hint and wait, then run `key check` again. On
   `proxy_not_found` or `proxy_setup_expired`, show the hint; once they've
   saved new lines, run `proxy start`, then `key check` again. On
   `proxy_not_healthy`, read `error.logs` and say what's wrong in one or two
   lines. When it passes, say: **"Your key works, and Passport Cloud confirms
   your Proxy is registered and Healthy. Note: an API key in a file like this
   isn't safe, since any program running as you, including me, can read it.
   That's the exact problem Passport solves, and it's expected for now: once
   setup is done, I can move it into the Secret Vault (HashiCorp) for you."**
   Say *Note*, never *Warning*: nothing is wrong at this point. Then run
   `demo plan` and show it in the same message.
3. `passport-onboard demo plan`. Before creating anything, show the five
   objects as a table: object, name or value, and *What it is*, from these
   lines:

   | Object | What it is |
   |---|---|
   | Namespace | **"Groups the sample API and the rules for who may call it."** |
   | Resource Group | **"The sample API, `Passport demo API`. It shows its Endpoints in the app."** |
   | Vault Reference | **"Says where the key lives: in the Secret Vault (HashiCorp), at `secret/demo-api-key`. It holds only that path, never the key, and only your Proxy can read it."** |
   | Endpoint | **"The call Passport protects: `GET <host>/`, with the key sent in `x-demo-api-key`."** |
   | Access Request | **"Asks for 7 days of access to that Endpoint, enough for this check. As the admin, yours is approved automatically."** |
   | Access Grant | **"Your permission to call the Endpoint for 7 days. It gives you your secret reference, `{{vault:…}}`: what goes in your call where the key would be."** |

   The plan has no Access Grant; it appears after the request is approved.
   Under the table: **"The key at `secret/demo-api-key` is the one from your
   first curl. I put it there when I started the Secret Vault."**
4. End the message with *choices as a list*: **"Create these? 1. Create
   these 2. Stop for now"**.
5. `passport-onboard demo apply`. Show one row per object: type, name,
   whether it was created or already there, and its *What it is* line from
   item 3. No IDs: they mean nothing to the user. If the Access Request isn't
   approved, show the hint and wait; never approve it yourself. The app's
   setup page (`<PASSPORT_APP_URL>/setup`) now shows *Set up with your agent*
   as done.

## 8. Make the test call — the user, in their own tab

1. In the same message as the table, say: **"Everything the call needs now
   exists in the Passport app: the sample API, where its key lives, and your
   access to it. That lets you run the curl from the start safely, with a
   secret reference in place of the key. For that, sign in to the Passport
   CLI: in the terminal tab you opened at the start, run `passport login`.
   It opens your browser; sign in there. If no browser opens, open the link it
   prints. When you're signed in, I'll give you the secure curl."** Wait until
   they say they're signed in.
2. `passport-onboard cli check`. `signedIn: false`: ask them to finish
   `passport login`, then check again. `daemonRunning: false` (Linux, where
   nothing starts the daemon on its own): first, as its own message, say:
   **"On Linux, the Passport daemon doesn't start on its own. Start it in that
   tab:**

   ```bash
   passport daemon start --skip-vpn-check
   ```

   **Tell me when it says it started."** (`--skip-vpn-check`: CLI 0.9.6's
   pre-start check calls the wrong address for a Proxy on this machine, so it
   always fails here.) Run `cli check` again until `daemonRunning` is true.
3. `passport-onboard call plan`. Say: **"Now let that tab use Passport. Run
   this in it:**

   ```bash
   eval "$(passport daemon shellenv)"
   ```

   Right below it, one line. On macOS (`data.os` is `Darwin`): **"It's a
   one-time step for this tab: once you restart your terminal app, new
   terminals and apps get Passport on their own."** On Linux: **"It's for this
   tab; on Linux, nothing sets it for new terminals, so add it to your
   `~/.bashrc` too."**

   If the line prints that the daemon isn't running, they run
   `passport daemon start --skip-vpn-check`, then the line again.
4. Say: **"At the start you ran this, with the key in the command:**

   ```bash
   <data.before>
   ```

   **Now run the same call with a secret reference in place of the key:**

   ```bash
   <data.after>
   ```

   **You get the same answer: `<data.expected>`."** Then, in two sentences:
   **"Your command held only `{{vault:<data.pointer>}}`. The Proxy swapped in
   the real key on the way to the API; it runs in Docker here, and in your
   own cluster in production. Only the Proxy and the Secret Vault
   (HashiCorp) hold the key: not your terminal, your shell history, or me."**
5. When they say done: `passport-onboard call check`. It looks for their call
   in the Proxy's audit log.
   - `pass: true`: one message, which also holds **Where to go from here**. Start it with
     the *It works* banner, then: **"The Proxy saw your call: it carried only
     your secret reference, and the sample API got the real key. Open the Proxy's
     console to see it: `<data.console.url>`, username `admin`, password
     `passport-local`. Your call is under *Activity*; its *Resolved refs* is
     your secret reference."** Then **Where to go from here**, in the same message.
   - `seen: false`: relay `next.say`. If they saw `"status":"rejected"` with
     `"key":"{{vau…"`, the call went straight to the API: the `eval` line
     wasn't run in that tab. If they ran it with `!` in this chat:
     `troubleshooting.md`, "The user's call".
   - Still failing: `passport-onboard call verify` makes the same call
     through the Proxy from here. If it passes, the Proxy works and the
     problem is in their terminal: `troubleshooting.md`, "The user's call".

## Where to go from here — optional, the user picks

*Choices as a list*: never the menu tool here. Say **"Passport is set up.
Everything from here is optional. Pick one:"**, then these as a numbered
list, in this order, and wait for the reply. Every time you show it, show
all four, with the same numbers in the same order, so a number always means
the same option. Once `data.extras.keySecured` is true (`status`), keep
*Secure your Passport API key* as option 2 with **"(done)"** after its name,
and if the user picks it, say it's done and show the list again. The others
can repeat.

1. **"Explore the app: see what was created, with a short tour."**
2. **"Secure your Passport API key: the one you pasted at the start. It sits
   in a file, so any program running as you can read it. It goes into your
   Secret Vault (HashiCorp), and Passport sends it for you."**
3. **"Secure your own API: an API you really call. Its key goes into your
   Secret Vault (HashiCorp), and Passport sends it for you; your call holds
   only a secret reference."**
4. **"Done for now."**

What each one does:

- **Explore the app**: one message, then wait. **"Open
  `<PASSPORT_APP_URL>/setup`. Under *See what was created*, click *Show me
  what was created* for a short tour. Then *Add your own API* walks you
  through an API you really use: add it there yourself, or come back and pick
  *Secure your own API*."** Always the full `/setup` link, never the app's
  home page.
- **Secure your Passport API key**: follow **Secure your Passport API key**
  below.
- **Secure your own API**: follow **Secure your own API** below.
- **Done for now**: if `data.extras.setupKeyInFile` is true, say **"Your
  Passport API key is still in `~/.passport/onboarding/api-key.env`. Say
  "secure my Passport API key" any time, or revoke the key in the app."**

When an option is done, end that message with the list again: the same four,
the same numbers.

## Secure your own API — optional, plan shown first

The same thing the sample API showed, for an API the user really calls.

1. You call Passport's API to create the objects, with the Passport API key in
   `api-key.env` or, once it's secured, with its secret reference. If
   `data.extras.setupKeyInFile` and `data.extras.keySecured` are both false,
   ask them to save an API key again first (Deploy the Proxy, step 2).
2. Ask in one message: which API it is, its host, the call they make today
   (method and path), which header carries the key, and whether the value is
   `Bearer <key>` or the key alone. **"If you paste your usual command,
   replace the key with `KEY` first. Never paste the key here."**
3. `passport-onboard own plan --name <short name> --host <host> --method
   <METHOD> --path <path> --header <header> [--scheme Bearer]`. Prefer a path
   with a trailing `*` (like `/v1/*`) so it covers their other calls too. On
   `bad_input`, fix the value and run it again. Show the plan as a table:
   the secret `secret/<data.vault.path>`, then each object with its name and
   what it is. End with *choices as a list*: **"Create these? 1. Create
   these 2. Not now"**.
4. Say: **"Run this in your terminal tab. It asks for the key and writes it
   straight into the Secret Vault (HashiCorp), with no file:**

   ```bash
   <data.saveCmd>
   ```

   **Nothing appears while you paste. Press Enter and wait for `Saved to the
   Secret Vault (HashiCorp)`."** Never run it yourself.
5. When they say done: `passport-onboard own apply`. `saved: false`: the key
   isn't there yet; give `data.saveCmd` again. Otherwise show one row per
   object (name, created or already there; no IDs). If the Access Request
   isn't approved, show the hint and wait.
6. Write their call for them, from what they told you, with `data.header` in
   place of the key's header, and say: **"Run your call like this, in a tab
   that has the `eval` line:**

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
     API received the real key* under *Add your own API*."** Then the **What
     next** list.
   - `seen: false` or `call_failed`: relay the hint; `troubleshooting.md`,
     "The user's call".

## Secure your Passport API key — optional, plan shown first

1. Say: **"The Passport API key you saved at the start sits in a file: any
   program running as you, me included, can read it. I'll
   protect it the way Passport protects the sample key. It goes into the
   Secret Vault (HashiCorp), Passport's own API gets registered, and you call
   it with a secret reference."**
2. `passport-onboard handson plan`. Send the plan as a table, as in the
   sample API stage: the secret `secret/passport/api-key` in the Secret Vault
   (HashiCorp), then the five objects, then a last row: `api-key.env` is
   deleted once the call with the secret reference works. Say the Access Request is for
   90 days, the longest there is, because this grant keeps your access to the
   Passport API working. End with *choices as a list*: **"Create these?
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
   in Passport."**

   If it fails: `passport-onboard handson check`. Show each missing item with
   its `why`, then run `handson apply` again.
5. In the same message, *choices as a list*: **"Rotating the key shows what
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

## Quick setup — when `data.mode` is `quick`

The same stages, script calls and rules (secrets, installs, never approving
your own Access Request). Only what you show changes: short, no explanations,
no tables of objects. Every message still starts with the progress line. If
the user asks why or how, answer in one or two sentences, then go on.

- **Check prerequisites**: start with **"Quick setup. By the end, the Proxy
  and a Secret Vault (HashiCorp) run in Docker on this machine, the Passport
  CLI is signed in, and one call through the Proxy proves it works. Open a
  terminal tab and keep it open: you run a few commands in it, not in this
  chat."** Then the `doctor` table and the account question, as in the
  stage.
- **Start the Secret Vault**: nothing of its own; go on to `proxy prepare`.
- **Deploy the Proxy**: **"The Secret Vault (HashiCorp) is running, and the
  Proxy's keys and settings are ready in `~/.passport/onboarding/`."** Then
  item 2 of the stage as written (the command, the paste note, the by-hand
  fallback); no list of files. When the Proxy starts with `cloudStatus`
  `"unchecked"`: the *Proxy live* banner, **"Your Proxy is running."**, and
  the API key (Set up a test call, item 1) in the same message. No
  console, no app link. `team_unknown` (no team line): take the API key
  first, with the stage's opening for it; when `proxy start` then comes back with
  `cloudStatus` healthy, go straight to `demo apply` as below. Errors: as in
  the stage.
- **Set up a test call**: when `key check` passes, or `proxy start`
  reported `cloudStatus` healthy, run `demo apply` straight away, never `demo
  plan`, in the same turn and with no text between the two calls: the user's choice of quick setup is the OK for it. No plan
  and no table. Say **"Your key works, and Passport Cloud reports your Proxy
  Healthy. I registered a sample API in your team, in the Namespace
  `passport-proxy-local-e2e`, with 7 days of access for you. Note: your
  Passport API key is in `~/.passport/onboarding/api-key.env`, where any
  program running as you can read it. I can move it into the Secret Vault
  (HashiCorp) later."** Then **"Sign in to the Passport CLI. In your
  terminal tab, run `passport login`. If no browser opens, open the link it
  prints. Tell me when you're signed in."** An Access Request that isn't
  approved: as in the stage.
- **Make the test call**: `cli check`, and on Linux the daemon start, as in
  the stage. Then `passport-onboard call verify`: your own call, not `call
  plan` and not the user's curl. It marks the setup done when it passes.

The end, when `call verify` passes: one message with the *It works* banner,
then **"I called the sample API through your Proxy with only a secret
reference, `{{vault:<data.pointer>}}`. The Proxy added the real key, and the
API accepted it. Passport is set up."** Then one line for the user's own
terminals. On macOS: **"To use Passport in a terminal that's already open,
run `eval "$(passport daemon shellenv)"` in it. After you restart your
terminal app, new terminals get Passport on their own."** On Linux: **"To
use Passport in a terminal, run `eval "$(passport daemon shellenv)"` in it,
and add that line to your `~/.bashrc`."** Then: **"Continue in the Passport
app: `<PASSPORT_APP_URL>/setup`. Say "set up passport" any time to see how
it works, secure your Passport API key, or secure one of your own APIs."**
No **Where to go from here** list.

`call verify` fails: show the hint, then `troubleshooting.md` for its code
(`demo_failed`, `cli_signed_out`, `no_pointer`).

## Coming back

When `status` shows `data.resume: true`:

1. Run `passport-onboard doctor` first; things change between sessions.
2. Show the progress line and the check results, then *choices as a list*:
   **"1. Continue from <next stage> 2. Stop for now"**.
3. Everything done: show the check results, then the **Where to go from here** list (the
   same four, the same numbers), plus a fifth, **"5. Run the call with your
   secret reference again"** (`call plan`, then the user runs `data.after`). Never just say "already
   set up". After a quick setup (`data.mode` is `quick`) add a sixth, **"6.
   See how Passport works: what runs where, and what I created"**: welcome.md
   Message 3's diagram, without its plan, then the object table from Register
   the sample API, item 3. Option 5 reads **"5. Run the call yourself, with
   your secret reference"** there.
4. Don't repeat the welcome or explain finished stages again; one line is
   enough. Something broken: `troubleshooting.md`, "Coming back to a broken
   setup".
5. Not done yet after a quick setup: carry on with **Quick setup**.
