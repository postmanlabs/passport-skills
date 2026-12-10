# Stages

Five stages in order, then **Where to go from here**: optional extras the
user picks from a list. The user sees the stages as three steps: **Get
ready** (Choose your setup to Check prerequisites), **Sign in** (`passport
login`, which also starts the Proxy) and **Verify** (the test call with the
demo API). Passport is set up once `passport login` has a live Proxy; say so,
and present the last step as checking that it works. Talk about those three
steps, never "5 stages" or a stage's number. Every stage message starts with
the progress line from the `line` field of the last script output (or
`status --line`), which counts the three steps. Copy that line exactly as
printed: never redraw its bar or reword it. Values in `<angle brackets>` come
from `references/urls.env` or from the script's JSON output. The script is
always `"$SKILL_DIR/scripts/passport-onboard"`; the user never runs it.

Words in **bold quotes** are copy to show as written. Everything else is
guidance for you.

**The Passport CLI does the setup.** `passport login` signs the user in, sets
up this machine, and, when the team has no Proxy, offers to start one here
(`passport proxy up`: the Proxy and a Secret Vault (HashiCorp) in Docker).
`passport proxy test` checks the whole path. This skill checks the machine
first, explains, and verifies after. Never script what those commands do.

The user picks one of two modes at the start (`status`'s `data.mode`). In
`guided` (learn as you go), or with no mode (a setup from an older version),
follow the stages as written. In `quick`, follow them too, but show what
**Quick setup** below says instead of their copy.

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
   (learn as you go) or Quick setup's first line. Show `data.checks` as a
   table: tool, why it's needed here, status. Never hide a row. Rows other
   than tools (a busy port, Passport Cloud unreachable, a Proxy from an older
   setup) appear only when they apply.
2. Not all `ok`/`info`: end the message with *choices as a list*: **"1.
   Install what's missing 2. I'll do it myself"**.
3. Install only after a yes. Run `brew install …` yourself. Anything with
   `sudo`, and the Passport CLI installer, the user runs in their own
   terminal: give the exact `fix` command from the check, in a `bash` block.
   Never install Docker; give its link.
4. `conflict` (old community CLI from npm): ask before the user runs
   `npm uninstall -g @postman/postman-passport`.
5. Run `doctor` again until `data.ready` is true. Then, in the same message,
   the Sign in stage. If `data.signedIn` is true already, run `login check`
   first and follow Sign in, item 3.

## 4. Sign in — the user, in their own terminal

1. First, in the same message, *choices as a list*: **"Do you have a
   Passport account? 1. No, create one (recommended) 2. Yes"**. On 1:
   **"Open this link and sign up: `<data.links.signup>`. A new signup makes
   you the admin of a new team. Tell me when you're signed up."** Show the
   link only; never open a browser. On 2: **"To start a Proxy, you need to
   be an admin of that team."** Both links come from `doctor`'s output.
   Then, when they're ready, say: **"Now sign in. In the terminal tab you opened at the start, not in
   this chat, run:**

   ```bash
   passport login
   ```

   **It opens your browser; sign in there. If no browser opens, open the link
   it prints.**

   **If your team has no Proxy yet, it asks `Start a Proxy on this machine
   now? (Y/n)`. Answer Y: it starts the Proxy and a Secret Vault (HashiCorp)
   in Docker. That takes about a minute. Tell me when it says you're signed
   in."**

   Never run `passport login` yourself, and never suggest a `!` prefix: the
   browser sign-in and the Proxy question need the user's own terminal.
2. If the user wants the Proxy somewhere else (hosted, Kubernetes, a shared
   one), say: **"Answer n. Deploy the Proxy as in
   `<PASSPORT_DOCS_DEPLOY_URL>`, then run `passport login` again."** If their
   machine is managed by their company (MDM), `passport setup` is the
   command, not `passport login`: **"Your company sets up Passport on this
   machine. Follow `<PASSPORT_DOCS_MDM_URL>`, or ask your IT team."**
3. When they say done: `passport-onboard login check`.
   - `signedIn: false`: ask what `passport login` printed; `troubleshooting.md`,
     "passport login". Then `login check` again.
   - `mode` is `managed`: the user's company set up this machine (MDM), and
     its Proxy runs elsewhere. Passport is set up: skip Verify and go to
     **Where to go from here**.
   - `data.proxy` is `none`: no Proxy runs here. Ask what login printed:
     - It offered no Proxy, or they answered n, and they want one here: **"Run
       `passport proxy up` in that tab. When it says your Proxy is live, run
       `passport login` once more."** Then `login check` again.
     - They're a member: **"An admin of your team sets up the Proxy. Send them
       `<PASSPORT_APP_URL>/setup`. When it's live, run `passport login`
       again."** Stop until then.
     - The team's Proxy runs elsewhere and login set this machine up: Passport
       is set up. Skip `call verify` (it tests a local Proxy) and go to
       **Where to go from here**.
   - `data.proxy` is `skill`: an older setup; `troubleshooting.md`, "Coming
     back to an older setup". It works as it is: go on to Verify.
   - `data.proxy` is `cli`: Passport is set up. Show the *Proxy live* banner,
     then **"You're signed in, and your Proxy runs in Docker on this
     machine."** Read `data.proxyStatus` (what `passport proxy status`
     printed) and, if `data.proxyStatusOk` is false, say in one line what it
     reports and its fix. Then go on to Verify in the same message.
   - On Linux, `daemonRunning: false`: first, as its own message: **"On
     Linux, the Passport daemon doesn't start on its own. Start it in that
     tab:**

     ```bash
     passport daemon start
     ```

     **Tell me when it says it started."** Run `login check` again.

## 5. Verify — agent first, then the user

1. Run `passport-onboard call verify`. It runs `passport proxy test`: the CLI
   registers a demo API in your team (Namespace `Passport demo`, 7 days of
   access), stores the demo key in the Secret Vault (HashiCorp), and calls
   the demo API through the Proxy with a secret reference. Don't run
   `passport proxy test` again yourself.
   - On `proxy_test_failed`: read `error.logs`, say in one or two lines what
     the CLI says is wrong, and give its fix; `troubleshooting.md`,
     "passport proxy test".
2. On a pass, learn as you go: say what was made, as a table: object, name,
   and *What it is*:

   | Object | What it is |
   |---|---|
   | Proxy Configuration | **"The app's record of your Proxy, named after this machine. `passport proxy up` made it."** |
   | Namespace | **"`Passport demo`. Groups the demo API and the rules for who may call it."** |
   | Resource Group | **"The demo API, `Passport demo API`. It shows its Endpoints in the app."** |
   | Vault Reference | **"`demo`. Says where the key lives: in the Secret Vault (HashiCorp), at `secret/demo-api-key`. It holds only that path, never the key, and only your Proxy can read it."** |
   | Endpoint | **"The call Passport protects: `GET <PASSPORT_DEMO_API_HOST>/`, with the key sent in `x-demo-api-key`."** |
   | Access Grant | **"Your permission to call it for 7 days. It gives you your secret reference, `{{vault:…}}`: what goes in your call where the key would be."** |

   Under it: **"`passport proxy up` also wrote the Proxy's files to
   `~/.passport/proxy/`: its settings (`proxy.env`), its two private keys
   (`keys/`) and the Secret Vault's (HashiCorp) keys (`vault/`). You never
   edit them."**
3. Then the user's own call, in the same message. Run `passport-onboard call
   plan` first. Say: **"Now let that tab use Passport. Run this in it:**

   ```bash
   eval "$(passport daemon shellenv)"
   ```

   Right below it, one line. On macOS (`data.os` is `Darwin`): **"It's a
   one-time step for this tab: once you restart your terminal app, new
   terminals and apps get Passport on their own."** On Linux: **"It's for this
   tab; on Linux, nothing sets it for new terminals, so add it to your
   `~/.bashrc` too."**

   Then: **"At the start you ran this, with the key in the command:**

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
4. When they say done: `passport-onboard call check`. It looks for their call
   in the Proxy's audit log.
   - `pass: true`: one message, which also holds **Where to go from here**.
     Start it with the *It works* banner, then: **"The Proxy saw your call: it
     carried only your secret reference, and the demo API got the real key.
     Open the Proxy's console to see it: `<data.console.url>`, username
     `admin`, password `passport-local`. Your call is under *Activity*; its
     *Resolved refs* is your secret reference."** Then **Where to go from
     here**, in the same message.
   - `seen: false`: relay `next.say`. If they saw `"status":"rejected"` with
     `"key":"{{vau…"`, most often the call went straight to the API: the
     `eval` line wasn't run in that tab. If they ran it with `!` in this chat:
     `troubleshooting.md`, "The user's call".
   - Still failing: `call verify` passed, so the Proxy works and the problem
     is in their terminal: `troubleshooting.md`, "The user's call".

## Where to go from here — optional, the user picks

*Choices as a list*: never the menu tool here. Say **"Passport is set up.
Everything from here is optional. Pick one:"**, then these as a numbered
list, in this order, and wait for the reply. Every time you show it, show
all four, with the same numbers in the same order, so a number always means
the same option. Once `data.extras.keySecured` is true (`status`), keep
*Let your agent call the Passport API* as option 2 with **"(done)"** after its name,
and if the user picks it, say it's done and show the list again. The others
can repeat.

1. **"Explore the app: see what was created, with a short tour."**
2. **"Let your agent call the Passport API: a Passport API key goes into your
   Secret Vault (HashiCorp), and your agents set up Passport through the Proxy
   with only a secret reference."**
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
- **Let your agent call the Passport API**: follow **Secure your Passport
  API key** below.
- **Secure your own API**: follow **Secure your own API** below.
- **Done for now**: if `data.extras.setupKeyInFile` is true, say **"Your
  Passport API key is still in `~/.passport/onboarding/api-key.env`. Say
  "secure my Passport API key" any time, or revoke the key in the app."**
  Then: **"Continue in the Passport app: `<PASSPORT_APP_URL>/setup`."**

When an option is done, end that message with the list again: the same four,
the same numbers.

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
   in Passport: the passport-public-api skill does it this way."**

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

## The Passport API key — for the extras

Both extras create objects through Passport's public API, which takes a
Passport API key. The quick and guided setups don't need one: `passport
login` and `passport proxy test` use your sign-in.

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

## Quick setup — when `data.mode` is `quick`

The same stages, script calls and rules (secrets, installs, never approving
your own Access Request). Only what you show changes: short, no explanations,
no tables of objects. Every message still starts with the progress line. If
the user asks why or how, answer in one or two sentences, then go on.

- **Check prerequisites**: start with **"Quick setup. You install the
  Passport CLI and sign in with `passport login`; it starts the Proxy and a
  Secret Vault (HashiCorp) in Docker on this machine. Then I check it works
  with one call. Open a terminal tab and keep it open: you run a few commands
  in it, not in this chat."** Then the `doctor` table, as in the stage.
- **Sign in**: the stage's item 1 as written. After `login check` with
  `data.proxy` `cli`: the *Proxy live* banner and **"You're signed in, and
  your Proxy is running."**, then run `call verify` straight away, in the same
  turn, with no text between the two calls. The other `login check` cases: as
  in the stage.
- **Verify**: `call verify` only: not `call plan` and not the user's curl.

The end, when `call verify` passes: one message with the *It works* banner,
then **"`passport proxy test` called a demo API through your Proxy with only a
secret reference, `{{vault:<data.pointer>}}`. The Proxy added the real key,
and the API accepted it. Passport is set up."** Then **"Try it yourself:"**
and `data.after` in a `bash` block. Then one line for the user's own terminals. On macOS: **"To use
Passport in a terminal that's already open, run `eval "$(passport daemon
shellenv)"` in it first. After you restart your terminal app, new terminals
get Passport on their own."** On Linux: **"To use Passport in a terminal, run
`eval "$(passport daemon shellenv)"` in it, and add that line to your
`~/.bashrc`."** Then: **"Continue in the Passport app:
`<PASSPORT_APP_URL>/setup`. Say "set up passport" any time to see how it
works, secure one of your own APIs, or let your agent call the Passport
API."** No **Where to go from here** list.

`call verify` fails: show what the CLI said and its fix, then
`troubleshooting.md` for its code (`proxy_test_failed`, `no_local_proxy`,
`cli_signed_out`).

## Coming back

When `status` shows `data.resume: true`:

1. Run `passport-onboard doctor` first; things change between sessions.
   `data.proxy` `skill` means an older setup: `troubleshooting.md`, "Coming
   back to an older setup".
2. Show the progress line and the check results, then *choices as a list*:
   **"1. Continue from <next stage> 2. Stop for now"**.
3. Everything done: show the check results, then the **Where to go from
   here** list (the same four, the same numbers), plus a fifth, **"5. Run the
   call with your secret reference again"** (`call plan`, then the user runs
   `data.after`). Never just say "already set up". After a quick setup
   (`data.mode` is `quick`) add a sixth, **"6. See how Passport works: what
   runs where, and what was created"**: welcome.md Message 3's diagram,
   without its plan, then the object table from Verify, item 2. Option 5
   reads **"5. Run the call yourself, with your secret reference"** there.
4. Don't repeat the welcome or explain finished stages again; one line is
   enough. Something broken: `troubleshooting.md`, "Coming back to a broken
   setup".
5. Not done yet after a quick setup: carry on with **Quick setup**.
