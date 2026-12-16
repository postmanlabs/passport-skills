![Postman Passport](assets/logo.svg)

# passport-skills

Set up Postman Passport on your machine and **prove it works end to end**: a client calls an API with
only a `{{vault:<uuid>}}` secret reference, and the Passport Proxy injects the real secret in flight. macOS and
Linux; Windows isn't supported yet.

One `passport` plugin, two skills:

| Skill | Use it to | Starts when |
|---|---|---|
| [`passport-setup`](skills/passport-setup/SKILL.md) | Install the Passport CLI and run `passport login`, which starts a Passport Proxy and a Secret Vault (HashiCorp) in Docker on your machine; then check it with `passport proxy test` and call a demo API with a secret reference in place of its key; optionally, secure one of your own APIs the same way, and let your agent call the Passport API with a key kept in the vault | you say **`setup passport`** |
| [`passport-public-api`](skills/passport-public-api/SKILL.md) | Register APIs and manage credentials (Vault References, bindings, access requests) through the Passport public API | a task needs an API credential instead of a `.env` file |

`passport-public-api` assumes Passport is already set up; if it isn't, it points back to `passport-setup`.

## Install
Pick the line for your agent. Installing the plugin gets **both** skills. Then type **`setup passport`**,
or just describe an API-credential task to use `passport-public-api`.

| Agent | Install |
|---|---|
| Claude Code | `/plugin install passport --marketplace postmanlabs/passport-skills` |
| Codex | `codex plugin marketplace add postmanlabs/passport-skills`, then `codex plugin add passport@passport-skills` (or pick it in `/plugins`); start a new session |
| Cursor | Add it as a marketplace: **Customize → Browse Marketplace → Add Marketplace → Import from GitHub**, paste `https://github.com/postmanlabs/passport-skills`, then install **passport** (CLI: `agent plugin marketplace add https://github.com/postmanlabs/passport-skills`, then `/plugin`). Or clone it as a local plugin: `git clone https://github.com/postmanlabs/passport-skills ~/.cursor/plugins/local/passport`, then run **Developer: Reload Window** |
| Any agent with skills (Claude Code, Codex, Cursor, Copilot, Gemini CLI, …) | `npx skills add postmanlabs/passport-skills` |

If your Claude Code doesn't recognise `--marketplace`, use
`/plugin marketplace add postmanlabs/passport-skills` and then
`/plugin install passport@passport-skills`.

**Already have it installed?** Marketplace manifests are cached, so refresh before updating:
`/plugin marketplace update passport-skills`, then `/plugin update passport@passport-skills` (Codex:
`codex plugin marketplace update postmanlabs/passport-skills`; `npx skills add` re-run pulls the
latest). 0.4.0 replaces the old step-by-step guides and drops the AWS path. 0.5.0 ends setup with
your own curl call made with a secret reference, needs Passport CLI 0.9.6, and makes securing your Passport
API key an optional step (passport-public-api needs it). 0.5.1 renames two terms: a *Vault Reference*
says where a secret lives (the API's `secret-references`), and a *secret reference* is the `{{vault:…}}` value
in your call. A Proxy it starts names its CA `passport-proxy-<Proxy ID>`.
0.5.2 shows setup as three steps (get ready, get the Proxy live, make your first call), with
everything after them optional.
0.5.3 gets the Proxy live before asking for a Passport API key: the app's Proxy Configuration lines
carry the team, and the key is saved to register the sample API.
0.5.4 asks at the start: quick setup (the setup, then the agent's own call through the Proxy as
proof, ending on the app's setup page) or learn as you go (the full walkthrough).
0.5.5 waits for the whole team line when you paste the Proxy Configuration lines, so a slow paste no
longer cuts the team ID.
0.5.6 reads a Passport response from the public docs: when a request through Passport fails or
does something unexpected, both skills follow `references/read-response.md` before anything else.
0.6.0 is login-first and needs Passport CLI 0.9.15. Three steps, with no quick-or-guided choice: you
sign up (the link sends you back to your agent), run one command that installs the CLI and runs
`passport login` (which starts the Proxy and the Secret Vault with `passport proxy up`), and the skill
checks it with `passport proxy test`. Then it offers: add your own API, how Passport works, invite your
team, or let your agent call the Passport API. No Proxy Configuration lines or Passport API key to
paste; a key is asked for only by the optional extras. A setup from 0.5 keeps working; the skill can
move it to the CLI's Proxy.
0.6.1 sends you to the app's setup page for a short tour of what was created, once setup is done
and in *How Passport works*.
0.7.0 teaches passport-public-api to create and manage agents and service principals with a
Passport API key.
0.7.1 brings the principals guide up to date: agent lifespans, agents using their owner's own
secret, who may resume a suspension, a separate `PASSPORT_DIR` for an agent on a person's machine,
and every Access Request waiting for a person, an admin's own included.

**Coming from 0.3.x:**
- Set up on AWS? 0.4.0 can't remove it. Use the old guide's
  [cleanup step](https://github.com/postmanlabs/passport-skills/blob/c301a87/skills/passport-setup/guides/aws-single-instance.md#10-cleanup-only-when-the-user-explicitly-asks-approval-block-d).
- 0.4.0 makes a new local setup. It doesn't take over a Proxy you already run: if your team has a
  Proxy Configuration, setup stops and asks you to delete it in the app first.
- Finish passport-setup first. passport-public-api now calls the API through the Proxy.

### Or run it from a clone
```
git clone https://github.com/postmanlabs/passport-skills
cd passport-skills
# start your agent here and type:
setup passport
```
The agent reads `AGENTS.md`, which points it at the right skill. The stage-by-stage flow is in
[`references/stages.md`](skills/passport-setup/references/stages.md).

## Prerequisites
- macOS or Linux with Docker (Docker Desktop, OrbStack, Colima, or Docker Engine).
- `curl` and `jq`. The skill checks for them and the Passport CLI (0.9.15 or newer), and offers the
  install command for anything missing.
- A Passport account; `passport login` lets you sign up. To start a Proxy you need to be a team admin;
  a new signup is one.

## Safety
Secrets never go in the chat: you save them on your machine with a command in your own terminal that
doesn't show them. You run `passport login` and the installers yourself.
The skill never reads the CLI's `passportrc`, never approves its own access requests, shows its plan
before creating anything, and never deletes anything it didn't make.

## What the skills run and connect to
The plugin has no hooks, MCP servers or background processes of its own. Everything below is a step the
agent runs in your terminal once a skill is in use.

- **Installs, with your OK:** the Passport CLI with the official installer (you run it; it asks for your
  password), and `curl` or `jq` from your package manager if they're missing.
- **Docker, through the CLI:** `passport login` (or `passport proxy up`) pulls `hashicorp/vault` and the
  Passport Proxy image and runs containers `passport-vault` and `passport-proxy`, on `127.0.0.1` only.
  The CLI pins the images. The skill starts no container itself.
- **Files:** the CLI keeps the Proxy's settings and keys and the Secret Vault (HashiCorp) unseal key and
  root token in `~/.passport/proxy/`; the skill keeps its state in `~/.passport/onboarding/`. Both are
  readable only by you.
- **Passport services:** the Passport app and API for sign-in, the public API (the optional extras), and
  Proxy registration.
  The exact hosts are in `references/urls.env`.
- **Verification calls:** a demo API (`references/urls.env`) and the Passport public API itself, both
  sent through your Proxy.

## Layout
```
shared/                   concepts.md (glossary + invariants) and urls.env — the single source,
                          copied into each skill's references/ by tools/sync-shared.sh (CI checks it)
skills/                   two skills, each self-contained (installs copy a skill's own folder)
  passport-setup/
    SKILL.md              rules, the script's contract, the stage list
    references/           welcome, stages, troubleshooting, verification (+ the shared copies)
    scripts/              passport-onboard, the agent's helper (the user never runs it)
  passport-public-api/
    SKILL.md              the whole skill
    references/           principals.md (agents and service principals) + the shared copies
tools/                    sync-shared.sh
AGENTS.md                 entry point in a clone + rules for editing this repo
                          (CLAUDE.md, GEMINI.md, .cursor/, .github/ are one-line shims)
.claude-plugin/           Claude Code marketplace "passport-skills" + plugin "passport"
.cursor-plugin/           Cursor marketplace + plugin "passport"
.agents/plugins/, .codex-plugin/   Codex marketplace + plugin "passport"
assets/                   the Passport logo
```

## License
[Apache-2.0](LICENSE)
