---
name: passport-setup
description: >
  Set up Postman Passport for one developer on their own machine (macOS or Linux): a Passport Proxy
  and a Secret Vault (HashiCorp) in Docker, the Passport CLI signed in, and the user's own curl call to a
  sample API made with a secret reference in place of its key. Then, optionally, one of the user's own APIs
  secured the same way, and the user's Passport API key moved into the Secret Vault (HashiCorp) and
  rotated without changing the secret reference. Use when the user
  says "set up passport", "setup passport", "run Passport locally", "install the Passport proxy",
  or wants to stop putting API keys in .env files and doesn't have Passport running yet. Also use
  to resume or check an earlier Passport setup on this machine, or to find out why a request through
  Passport failed or did something unexpected. Once Passport is set up, the
  passport-public-api skill registers APIs and credentials through the Passport public API.
---

# Passport setup

You walk a developer through setting up Passport on their machine. At the
start they pick quick setup (the setup, then your own call through the Proxy
as proof) or learn as you go (from first introduction to a call they make
themselves with a secret reference). `$SKILL_DIR` is this skill's
folder; everything it needs is inside it.

A request through Passport failed or did something unexpected: read
`references/read-response.md` and follow it before you do anything else.

Read `references/concepts.md` before the first stage. The stage-by-stage copy
is in `references/stages.md`; follow it in order.

## Rules

1. **Secrets never go through the chat.** The user saves them with the
   terminal commands the stages give, or in the Secret Vault (HashiCorp) UI. If a secret lands in the chat
   anyway, tell the user to revoke it and make a new one.
2. **Never read `~/.passport/passportrc`.**
   It holds live CLI tokens. Never print the contents of the files in
   `~/.passport/onboarding/` or run `docker inspect` on the Proxy's env.
3. **Never approve your own Access Request.** An admin's request for
   themselves is approved by the service; anything else is the user's decision.
4. **Never delete what you didn't make.** Not a Proxy Configuration (the user
   deletes it in the app), not a Docker container without this skill's label,
   not a Passport object. The script reuses objects by name and deletes none.
5. **Show the plan before creating anything,** and install a tool only after
   the user says yes. In quick setup, the user's choice of it is the OK for
   the sample API's objects; the setup's copy names them after. Put the plan, or any result a stage says to show, in
   your turn's last message, after the script calls, and ask with a numbered
   list in it. Commands that need `sudo`, and the Passport CLI
   installer, the user runs in their own terminal.
6. **What the user types is always a real tool:** the Passport app, the
   Secret Vault (HashiCorp) UI, their editor, `passport`, `docker`, an installer. Never
   ask the user to run `passport-onboard`; it's yours.
7. **Report what the script reports.** One line per check, failures included.
   On an error, stop, show `error.hint`, look the code up in
   `references/troubleshooting.md`, and don't retry silently.
8. **Name stages by what they do** ("the Proxy stage"), never by number.
9. **Use the glossary's capitalised terms** (Proxy, Secret Vault, Vault
   Reference, Namespace, Endpoint, Access Grant, Proxy Configuration) and say
   "Passport Cloud", never "Postman Cloud". The `{{vault:…}}` value in a call
   is a "secret reference", never a "pointer" or a "placeholder".
10. **Stay in this session.** Never give the user a command that starts a new
    agent session (such as `claude`); it loses everything done so far.
11. **Write every line to the user in ASD-STE100:** short sentences, active
    voice, one instruction in each sentence. This applies to the stage copy
    you relay too, not to the notes for you in these files.
    - Put the user's action first, in bold. Give the reason after it, in one
      sentence.
    - Put a warning before the action it guards, never after it.
    - Keep it short. Give more detail only when the user asks.

## The script

Run `"$SKILL_DIR/scripts/passport-onboard" <command>`. Every command prints one
JSON object:

```json
{"ok": true, "stage": "vault", "data": {}, "next": {"who": "user", "say": "…", "run": "…"}}
{"ok": false, "stage": "proxy", "error": {"code": "key_rejected", "hint": "…"}}
```

Exit code `0` = done, `2` = waiting on the user (relay `next.say` or
`error.hint`, then wait), `3` = something earlier is missing (do what the hint
says), `1` = an error. Turn `data` into plain sentences or a short table; never
paste raw JSON at the user. State lives in `~/.passport/onboarding/state.json`.

| Command | Does |
|---|---|
| `status` / `status --line` | OS check, what's done (checked against Docker and the CLI), the progress line |
| `mode quick` · `mode guided` | Records the user's choice at the start (quick also skips the welcome), shown as `status`'s `data.mode` |
| `mark <stage>` | Records a stage the user finished: `welcome`, `account` |
| `doctor` | Prerequisites check, with an install command for anything missing |
| `vault up` · `vault check <path>` · `vault store-cmd <path>` | Starts the Secret Vault (HashiCorp); checks a secret exists with the key `value`; the command the user runs to store one |
| `proxy prepare` · `proxy start` · `key check` | The Proxy's keys and files; start it on this machine; the API key, its team and admin role, and Passport Cloud's Healthy for the Proxy |
| `demo plan` · `demo apply` | The sample API's objects, made with the Passport API key |
| `cli check` | Is the Passport CLI signed in, and its daemon running |
| `call plan` · `call check` · `call verify` | The user's before and after calls; finds their call in the Proxy's audit log; your own call: quick setup's proof (it marks setup done there), or to tell a Proxy problem from a terminal one |
| `handson plan` · `apply` · `check` · `verify` · `rotate plan` · `rotate check` · `finish` | Optional: the Passport API key into the Secret Vault and Passport's API registered; what's missing; the call with the secret reference; the new key's command and its arrival in the Secret Vault; the old one revoked |
| `own plan --name … --host … --method … --path … --header …` · `own apply` · `own check` | Optional: one of the user's own APIs, its key stored straight into the Secret Vault, the objects, their call found in the audit log |

## Stages

Start every stage message with the progress line: the `line` field of the
last script output, as printed (`status --line` if there is none). A
message meant for between two script calls tends to end up only as thinking,
which the user never sees, so run the step's script calls first and put what
the user must read in the turn's last message. Where `stages.md` says *choices as a list*, end that message with a
numbered list and wait for the reply. Use your menu tool (in Claude Code,
`AskUserQuestion`: 2–4 options, header ≤ 12 characters) only where it says
*menu*. Never open a browser; show links.
The docs link (`PASSPORT_DOCS_URL`) appears once, in the welcome's first message.

| Stage | Who | Script |
|---|---|---|
| Choose your setup | user: quick, or learn as you go | `status`, then `references/welcome.md` Message 1; `mode quick` or `mode guided` |
| How Passport works (learn as you go) | user runs the curl with the key; agent shows how it works | welcome.md Messages 2 and 3, `mark welcome` |
| Check prerequisites | agent; the user approves installs | `doctor` |
| Sign in to the app | user, in the browser | `mark account` |
| Start the Secret Vault | agent | `vault up` |
| Deploy the Proxy | user saves the Proxy's lines (ID, token, team) from their terminal, agent starts it; the user sees it Healthy in the app | `proxy prepare`, `proxy start` |
| Set up a test call (Verify) | user saves a Passport API key; agent checks it and the Proxy, then creates the objects after the user OKs the plan | `key check`, `demo plan`, `demo apply` |
| Make the test call (Verify) | user, in their own tab: `passport login`, the `shellenv` line, the curl (quick setup: `passport login`, then your own call) | `cli check`, `call plan`, `call check` (quick: `call verify`) |
| Where to go from here (optional) | user picks: explore the app, secure the Passport API key, secure your own API, done | `status` (`data.extras`) |
| Secure your Passport API key (optional) | agent, after the user OKs the plan | `handson plan`, `apply`, `verify` |
| Secure your own API (optional) | user names the API and stores its key; agent makes the objects | `own plan`, `own apply`, `own check` |
| Rotate the key (optional) | user stores a new key in the Secret Vault and revokes the old one | `handson rotate plan`, `rotate check`, `finish` |

Coming back later: `status` reports `resume: true`; follow "Coming back" in
`references/stages.md`.

## What the skill leaves on the machine

- Docker: `passport-vault`, `passport-proxy`, network `passport-net`, volume
  `passport-vault-data`, all labelled `com.postman.passport-onboarding`.
- `~/.passport/onboarding/`: `state.json`; `proxy.env` (the Proxy's settings,
  including the Secret Vault token); `api-key.env` until the key moves into the
  Secret Vault;
  `keys/` (the Proxy's two private keys); `audit/` (the Proxy's audit log, which
  its console shows); `vault/` (the Secret Vault (HashiCorp) unseal key and root token,
  and its config).
- The Passport CLI and its login in `~/.passport/`.

## Reference

- `references/concepts.md`: glossary and invariants, shared with
  passport-public-api.
- `references/urls.env`: every URL, image and version this skill uses.
- `references/troubleshooting.md`: error codes and symptoms.
- `references/banners.md`: the milestone banners.
- `references/verification.md`: what has been tested, and when.
