---
name: passport-setup
description: >
  Set up Postman Passport for one developer on their own machine (macOS or Linux): the user installs
  the Passport CLI and runs `passport login`, which signs in and starts a Passport Proxy and a Secret
  Vault (HashiCorp) in Docker; then `passport proxy test` and the user's own curl call to a demo API
  with a secret reference in place of its key. Then, optionally, one of the user's own APIs secured
  the same way, and a Passport API key moved into the Secret Vault so agents call the Passport API
  through the Proxy, then rotated. Use when the user
  says "set up passport", "setup passport", "run Passport locally", "install the Passport proxy",
  or wants to stop putting API keys in .env files and doesn't have Passport running yet. Also use
  to resume or check an earlier Passport setup on this machine, or to find out why a request through
  Passport failed or did something unexpected. Once Passport is set up, the
  passport-public-api skill registers APIs and credentials through the Passport public API.
---

# Passport setup

You walk a developer through setting up Passport on their machine. The
Passport CLI does the setup: the user installs it and runs `passport login`,
which signs in, sets up this machine and, when the team has no Proxy, starts
one here (`passport proxy up`). You check the machine first and verify after
(`passport proxy test`). At the start they pick quick setup (login, then the
test as proof) or learn as you go (from first introduction to a call they make
themselves with a secret reference). `$SKILL_DIR` is this skill's folder;
everything it needs is inside it.

A request through Passport failed or did something unexpected: read
`references/read-response.md` and follow it before you do anything else.

Read `references/concepts.md` before the first stage. The stage-by-stage copy
is in `references/stages.md`; follow it in order.

## Rules

1. **Secrets never go through the chat.** The user saves them with the
   terminal commands the stages give. If a secret lands in the chat
   anyway, tell the user to revoke it and make a new one.
2. **Never read `~/.passport/passportrc`.**
   It holds live CLI tokens. Never print the contents of the files in
   `~/.passport/proxy/` or `~/.passport/onboarding/`, or run `docker inspect`
   on the Proxy's env.
3. **Never approve your own Access Request.** An admin's request for
   themselves is approved by the service; anything else is the user's decision.
4. **Never delete what you didn't make.** Not a Proxy Configuration (the user
   deletes it in the app), not a Docker container without this skill's label,
   not a Passport object. The script reuses objects by name and deletes none.
   Never run `passport proxy down`; the user does, if they want to.
5. **Show the plan before creating anything,** and install a tool only after
   the user says yes. `passport proxy test` makes only the demo API's
   objects; the user's choice of a setup is the OK for it. Put the plan, or
   any result a stage says to show, in your turn's last message, after the
   script calls, and ask with a numbered list in it. Commands that need
   `sudo`, the Passport CLI installer, `passport login` and `passport proxy
   up`, the user runs in their own terminal: they need its browser, its
   keyboard or its password.
6. **What the user types is always a real tool:** the Passport app, their
   editor, `passport`, `docker`, an installer. Never ask the user to run
   `passport-onboard`; it's yours.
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
| `status` / `status --line` | OS check, what's done (checked against the CLI), the progress line |
| `mode quick` · `mode guided` | Records the user's choice at the start (quick also skips the welcome), shown as `status`'s `data.mode` |
| `mark <stage>` | Records a stage the user finished: `welcome` |
| `doctor` | Prerequisites (Docker, curl, jq, the Passport CLI and its version), signed in or not, who runs this machine's Proxy |
| `login check` | After the user's `passport login`: signed in, managed (MDM) or not, this machine's Proxy (`cli`, `skill` for an older setup, `none`), the daemon |
| `call verify` · `call plan` · `call check` | Runs `passport proxy test` (the proof; marks setup done); the user's before and after calls; finds their call in the Proxy's audit log |
| `key check` | The Passport API key the extras need: saved, an admin's, the signed-in team |
| `own plan --name … --host … --method … --path … --header …` · `own apply` · `own check` | Optional: one of the user's own APIs, its key stored straight into the Secret Vault, the objects, their call found in the audit log |
| `handson plan` · `apply` · `check` · `verify` · `rotate plan` · `rotate check` · `finish` | Optional: a Passport API key into the Secret Vault and Passport's API registered, so agents call it with a secret reference; the key rotated |
| `vault check <path>` · `vault store-cmd <path>` | Is a secret at that path; the command the user runs to store one |
| `legacy remove` | An older setup only: removes this skill's own two containers, after the user's yes |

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
| Check prerequisites | agent; the user installs the CLI and approves other installs | `doctor` |
| Sign in | user, in their own terminal: `passport login`, answers Y to start a Proxy here | `login check` |
| Verify | agent: `passport proxy test`; then the user's own curl (quick setup: the test only) | `call verify`, `call plan`, `call check` |
| Where to go from here (optional) | user picks: explore the app, let your agent call the Passport API, secure your own API, done | `status` (`data.extras`) |
| Let your agent call the Passport API (optional) | user saves a Passport API key; agent, after the user OKs the plan | `key check`, `handson plan`, `apply`, `verify` |
| Secure your own API (optional) | user names the API and stores its key; agent makes the objects | `key check`, `own plan`, `own apply`, `own check` |
| Rotate the key (optional) | user stores a new key in the Secret Vault and revokes the old one | `handson rotate plan`, `rotate check`, `finish` |

Coming back later: `status` reports `resume: true`; follow "Coming back" in
`references/stages.md`.

## What the skill leaves on the machine

- From `passport login` and `passport proxy up` (the CLI's, not the skill's):
  Docker containers `passport-vault` and `passport-proxy` (label
  `ai.usepassport.cli`), and `~/.passport/proxy/` (the Proxy's settings, its
  two private keys, the Secret Vault's keys, the audit log). `passport proxy
  down` stops them; the user runs it.
- From the skill: `~/.passport/onboarding/`: `state.json`, and `api-key.env`
  from the extras until the key moves into the Secret Vault.
- An older setup (skill 0.5 and before) also has the skill's own containers,
  with the label `com.postman.passport-onboarding`, and its files in
  `~/.passport/onboarding/`.

## Reference

- `references/concepts.md`: glossary and invariants, shared with
  passport-public-api.
- `references/urls.env`: every URL, image and version this skill uses.
- `references/troubleshooting.md`: error codes and symptoms.
- `references/banners.md`: the milestone banners.
- `references/verification.md`: what has been tested, and when.
