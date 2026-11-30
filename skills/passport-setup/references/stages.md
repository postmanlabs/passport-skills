# Stages

Eight stages in order, then **What next**: optional extras the user picks
from a menu. Every stage message starts with the progress line from
`passport-onboard status --line`. Values in `<angle brackets>` come from
`references/urls.env` or from the script's JSON output. The script is always
`"$SKILL_DIR/scripts/passport-onboard"`; the user never runs it.

Words in **bold quotes** are copy to show as written. Everything else is
guidance for you.

## 1. Welcome — agent

1. Run `passport-onboard status`. On `unsupported_os`, show its hint and stop.
   If `data.resume` is true, follow **Coming back** at the end of this file.
2. Show `references/welcome.md` as written.
3. `passport-onboard mark welcome`.

## 2. Choose your setup — user

Menu, header "Setup type":

- **"Just me, on this machine"**: "The Proxy and a Secret Vault (HashiCorp) run in Docker
  here, for you and your agents on this machine."
- **"A team (coming soon)"**: "Hosted in the cloud and shared by the whole team."

A team: say it's coming soon and offer the same menu again with "Stop for now".
Just me: `passport-onboard mark setup-type`, then say: **"By the end, the
call you just ran works with a pointer in place of the key. A Proxy and a
Secret Vault (HashiCorp) run in Docker on this machine, and the Passport CLI
is signed in."**

## 3. Check prerequisites — agent, the user approves installs

1. `passport-onboard doctor`. Show `data.checks` as a table: tool, why it's
   needed here, status. Never hide a row. Rows other than tools (a busy port,
   Passport Cloud unreachable) appear only when they fail.
2. All `ok`/`info`: go on. Otherwise menu, header "Missing":
   **"Install what's missing"** / **"I'll do it myself"**.
3. Install only after a yes. Run `brew install …` yourself. Anything with `sudo`,
   and the Passport CLI installer (it asks for the user's password), the user
   runs in their own terminal: give the exact `fix` command from the check.
   Never install Docker; give its link.
4. `conflict` (old community CLI from npm): ask before the user runs
   `npm uninstall -g @postman/postman-passport`.
5. Run `doctor` again until `data.ready` is true.

## 4. Sign in to the app — user

Menu, header "Account": **"Create a new account (recommended)"** /
**"Use an existing account"**.

- New: open `<PASSPORT_APP_URL>/signup?design=next&origin=agent` in the browser
  (`open` on macOS, `xdg-open` on Linux) and show the link too. A new signup
  makes them the admin of a new team.
- Existing: **"You need to be an admin of that team, or sign up fresh with a new
  team."** Send them to `<PASSPORT_APP_URL>`.

Wait until they say they're signed in, then `passport-onboard mark account`.

## 5. Start the Secret Vault — agent

Say first: **"I'm starting the Secret Vault (HashiCorp) in Docker on this machine. It holds
the real secret values; Passport Cloud never sees them."**

Run `passport-onboard vault up`. Report the container, the Secret Vault (HashiCorp) UI address
(`data.ui`) and that the demo secret is stored at `secret/demo-api-key`.

## 6. Deploy the Proxy — user and agent

1. Run `passport-onboard proxy prepare`, then say: **"I made two private keys
   for the Proxy and two files, in `~/.passport/onboarding/`:**

   - **`keys/ca.pem` signs the client certificate that tells the Proxy who you
     are.**
   - **`keys/ref.pem` decrypts your Secret References. Passport Cloud encrypts
     them for this Proxy only.**
   - **`api-key.env` holds a temporary setup key. You save it next, with a
     command I give you.**
   - **`proxy.env` holds the Proxy's settings. I filled in all but two: the
     Proxy's ID and enrollment token, which you save soon. Read it to see
     how your Proxy is configured.**

   **You never edit the keys."**
2. The API key, as its own short message. Say: **"Create an API key in the
   Passport app under Account → API keys (`<PASSPORT_APP_URL>/me/api-keys`)
   and copy it. Don't paste it here. Then run this in your own terminal, not
   in this chat:**

   ```bash
   (umask 077; read -rs k && printf 'PASSPORT_API_KEY=%s\n' "$k" > ~/.passport/onboarding/api-key.env && echo Saved.)
   ```

   **Nothing appears while you paste, like a password prompt for `sudo`.
   That's expected: it keeps the key off your screen. Paste the key once,
   press Enter, and wait for `Saved.`"** Give the command exactly as above:
   the key never appears in it, so it stays out of shell history. It works
   in bash and zsh. Never run it yourself, and don't suggest a `!` prefix:
   it reads from the user's keyboard, which only their own terminal has.
3. When they say done: `passport-onboard key check`. On `not_admin`,
   `key_rejected` or `other_proxy_configuration`, show the hint and wait. When
   it passes, say:
   **"Your key works. One thing to know: keeping an API key in a file like this
   isn't safe — any program running as you, including me, can read it. That's
   the exact problem Passport solves. Once setup is done, I can move it into
   the Secret Vault (HashiCorp) for you."**
4. The Proxy Configuration. Say: **"In the Passport app, open Proxy
   Configuration (`<PASSPORT_APP_URL>/access-proxies`) and create one; pick
   any name. The app shows two lines, `PASSPORT_PROXY_ID=…` and
   `PASSPORT_PROXY_TOKEN=…`. Copy them with the copy button. Don't paste
   them here. Then run this in your own terminal:**

   ```bash
   (umask 077; read -rs a && read -rs b && printf '%s\n%s\n' "$a" "$b" > ~/.passport/onboarding/proxy-enrollment.env && echo Saved.)
   ```

   **Again, nothing appears while you paste. Paste both lines at once, press
   Enter, and wait for `Saved.`"** The same rules as the API key command
   apply: give it exactly as above and never run it yourself. When the
   Proxy starts, the script moves the two lines into `proxy.env` and
   deletes `proxy-enrollment.env`.

   If the app shows only the enrollment token, open `proxy.env` for them
   instead and tell them to paste the token after `PASSPORT_PROXY_TOKEN=`,
   and the Proxy ID (in the Proxy Configuration list) after
   `PASSPORT_PROXY_ID=`.
5. When they say done: `passport-onboard proxy start`. It waits up to 90 s for
   Passport Cloud to report the Proxy Healthy. Report `data.proxyId` and `data.proxyUrl`. If
   `data.cloudStatus` is null, Passport Cloud couldn't be asked: read
   `data.logs`, say in one line whether the Proxy looks registered, and ask
   them to check it shows Healthy in the app. On an error that has
   `error.logs`, read them and tell the user in one or two lines what the
   Proxy says is wrong and what to change; never paste the logs. Then say:
   **"Your Proxy also has a console at `<data.consoleUrl>`. Its audit log lists
   every request the Proxy allowed or refused; the Proxy writes it to
   `~/.passport/onboarding/audit/audit.jsonl`. It's empty until your first
   request; I'll show you that request there after the sample API call. Sign
   in with:**

   ```text
   Username: admin
   Password: passport-local
   ```

   **Both are written in `~/.passport/onboarding/proxy.env`, under *Proxy
   console*, which also says how to change the password."**

## 7. Register the sample API — agent, plan shown first

1. `passport-onboard demo plan`. Before creating anything, show the five
   objects as a table: object, name or value, and *What it is*, from these
   lines:

   | Object | What it is |
   |---|---|
   | Namespace | **"Groups the sample API and the rules for who may call it."** |
   | Resource Group | **"The sample API, `Passport demo API`. It shows its Endpoints in the app."** |
   | Secret Reference | **"Where the sample key lives in the Secret Vault (HashiCorp): `secret/demo-api-key`. Never the key itself. It's the key from the call you ran at the start."** |
   | Endpoint | **"The call Passport protects: `GET <host>/`, with the key sent in `x-demo-api-key`."** |
   | Access Request | **"Asks for 7 days of access to that Endpoint, enough for this check. As the admin, yours is approved automatically."** |
   | Access Grant | **"Your permission to call the Endpoint for 7 days. Your pointer comes with it."** |

   The plan has no Access Grant; it appears after the request is approved.
2. Menu, header "Sample API": **"Create these"** / **"Stop for now"**.
3. `passport-onboard demo apply`. Show one row per object: type, ID, whether
   it was created or already there, and its *What it is* line from step 1. If
   the Access Request isn't approved, show the hint and wait; never approve it
   yourself. The app's setup page (`<PASSPORT_APP_URL>/setup`) now shows
   *Set up with your agent* as done.

## 8. Sign in and call it with a pointer — the user, in their own tab

1. Say: **"In the terminal tab you opened at the start, run `passport login`.
   It opens your browser; sign in there. If no browser opens, open the link it
   prints."** It gets the client certificate your calls use, and starts the
   Passport daemon. Wait until they say they're signed in.
2. `passport-onboard cli check`. `signedIn: false`: ask them to finish
   `passport login`, then check again. `daemonRunning: false` (Linux): tell
   them to run `passport daemon start` in that tab.
3. `passport-onboard call plan`. Say: **"Now let that tab use Passport. Run
   this in it:**

   ```bash
   eval "$(passport daemon shellenv)"
   ```

   Right below it, on macOS (`data.os` is `Darwin`): **"After we're done here,
   quit your terminal app fully (⌘Q) and open it again, once. Until then, a
   new tab needs this line too. After that, every new terminal works with
   Passport on its own."** On Linux: **"Add the same line to the end of your
   `~/.bashrc` or `~/.zshrc`, so new terminals get it too."**

   If the line prints that the daemon isn't running, they run
   `passport daemon start`, then the line again.
4. Say: **"At the start you ran this, with the key in the command:**

   ```bash
   <data.before>
   ```

   **Now run the same call with a pointer in place of the key:**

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
   - `pass: true`: say it worked. Add, as one optional line: **"The Proxy's
     console at `<data.console.url>` (`admin` / `passport-local`) shows this
     call under *Activity*; its *Resolved refs* is your pointer."**
   - `seen: false`: relay `next.say`. If they saw `"status":"rejected"` with
     `"key":"{{vau…"`, the call went straight to the API: the `eval` line
     wasn't run in that tab.
   - Still failing: `passport-onboard call verify` makes the same call
     through the Proxy from here. If it passes, the Proxy works and the
     problem is in their terminal: `troubleshooting.md`, "The user's call".

## What next — optional, the user picks

Say: **"Passport is set up. Everything from here is optional."** Then menu,
header "Next", with the options not done yet (`data.extras` from `status`):

- **"Explore in the app"**: say **"Open `<PASSPORT_APP_URL>/setup`. Under
  *See what was created*, click *Show me what was created* for a short tour.
  Skip its *Run the demo call yourself* box; its command is outdated. Then
  *Add your own API* walks you through an API you really use. Add it there
  yourself, or ask me to do it."** Don't open it for them. You add APIs with
  the passport-public-api skill, which calls Passport through the Proxy: it
  needs *Secure your Passport API key* first. Offer that if they want your
  help and it isn't done.
- **"Secure your Passport API key"**: follow the section below.
- **"Done for now"**: if `data.extras.setupKeyInFile` is true, say **"Your
  setup key is still in `~/.passport/onboarding/api-key.env`. Pick *Secure
  your Passport API key* any time, or revoke the key in the app."**

After each option, show the menu again with what's left.

## Secure your Passport API key — optional, plan shown first

1. Say: **"The setup key you saved earlier is a Passport API key, and it sits
   in a file: any program running as you, me included, can read it. I'll
   protect it the way Passport protects the sample key. It goes into the
   Secret Vault (HashiCorp), Passport's own API gets registered, and you call
   it with a pointer."**
2. `passport-onboard handson plan`. Show the plan as a table, as in the
   sample API stage: the secret `secret/passport/api-key` in the Secret Vault
   (HashiCorp), then the five objects, then a last row: `api-key.env` is
   deleted once the call with the pointer works. Say the Access Request is for 90 days,
   the longest there is, because this grant keeps your access to the
   Passport API working. Menu, header "Secure key": **"Create these"** /
   **"Not now"**.
3. `passport-onboard handson apply`. It copies the key from `api-key.env`
   into the Secret Vault (HashiCorp) and creates the objects. Show one row per
   object. If the Access Request isn't approved, show the hint and wait.
4. `passport-onboard handson verify`. Show the Namespaces it returned, then
   say: **"I called Passport's API with only your pointer. I also deleted
   `api-key.env`: the key now lives only in the Secret Vault (HashiCorp). You
   can make the same call in your tab:**

   ```bash
   <data.userCall>
   ```

   **Passport's own API skips the daemon, so this call uses `passport
   request`, which goes to the Proxy directly."** Then: **"On
   `<PASSPORT_APP_URL>/setup`, *Add your own API* is now ticked off part by
   part. Tick *My request went through and the API received the real key* to
   finish it."**

   If it fails: `passport-onboard handson check`. Show each missing item with
   its `why`, then run `handson apply` again.
5. Say: **"Rotating the key shows what the pointer is for: the key changes,
   and your pointer doesn't."** Menu, header "Rotate": **"Rotate the key
   now"** / **"Not now"**.

## Rotate the key — optional

1. Say: **"Create a new API key in the app (`<PASSPORT_APP_URL>/me/api-keys`)
   and copy it. Don't paste it here. Save it with the same command as before,
   in your own terminal:**

   ```bash
   (umask 077; read -rs k && printf 'PASSPORT_API_KEY=%s\n' "$k" > ~/.passport/onboarding/api-key.env && echo Saved.)
   ```

   **Nothing appears while you paste. Press Enter and wait for `Saved.`"**
2. When they say done: `passport-onboard handson rotate`. It stores the new
   key as a new version of `secret/passport/api-key` and deletes
   `api-key.env`. Say: **"The Secret Vault (HashiCorp) now holds the new key.
   Your pointer is still `<data.pointer>`. Now revoke the old key in the app
   (`<PASSPORT_APP_URL>/me/api-keys`): it's the one you created first."**
3. When they say done: `passport-onboard handson finish`. If the old key still
   works, revocation takes about 45 seconds; wait and run it again. The call
   can take up to a minute to pass, because the Proxy caches a secret for
   60 s. On a pass, say: **"The old key is revoked, and the same call still
   works:**

   ```bash
   <data.userCall>
   ```

   **Your pointer didn't change, so nothing that uses it had to change. With
   Passport, you rotate a key in the Secret Vault, never in code or config."**

## Coming back

When `status` shows `data.resume: true`:

1. Run `passport-onboard doctor` first; things change between sessions.
2. Show the progress line, then menu, header "Resume":
   **"Continue from <next stage>"** / **"Stop for now"**.
3. Everything done: show the check results, then the **What next** menu with
   what's left in `data.extras`, plus **"Run the pointer call again"**
   (`call plan`, then the user runs `data.after`). Never just say "already
   set up".
4. Don't repeat the welcome or explain finished stages again; one line is
   enough. Something broken: `troubleshooting.md`, "Coming back to a broken
   setup".
