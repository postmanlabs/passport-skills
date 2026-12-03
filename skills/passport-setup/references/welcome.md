# Welcome (show this before any action)

Three messages, each as written. Before the first, run nothing except
`passport-onboard status`. Fill `<PASSPORT_DEMO_API_HOST>` and
`<PASSPORT_DOCS_URL>` from `references/urls.env`, `<version>` from
`status`'s `data.skillVersion`, and `<update command>` for the agent you run
in:

| Agent | Update command |
|---|---|
| Claude Code | `/plugin marketplace update passport-skills`, then `/plugin update passport@passport-skills` |
| Codex | `codex plugin marketplace update postmanlabs/passport-skills`, then start a new session |
| Anything else | `npx skills add postmanlabs/passport-skills` |

## Message 1: the choice

No progress line: nothing has started yet. Show it, then wait for the reply.
It's *choices as a list*, never the menu tool, so the user sees all of it.

- 1 (quick): `passport-onboard mode quick`, then `doctor`, and follow
  **Quick setup** in `stages.md`. Messages 2 and 3 are not shown.
- 2 (learn): `passport-onboard mode guided`, then show Message 2.
- 3 (a team): say it's coming soon, then show the list again with **"4. Stop
  for now"**.

---

*passport-setup <version>. To update: <update command>.*

Passport lets you and your AI agents call APIs without the real key in your
hands. A Passport Proxy and a Secret Vault (HashiCorp) run in Docker on this
machine. The Proxy adds the real key on the way to the API.

**How do you want to set it up?**

1. **Quick setup.** I set up the Proxy, the Secret Vault and the Passport
   CLI, then I make one call through the Proxy to prove it works. You do only
   what needs you: you sign in, and you save the Proxy's settings and a
   Passport API key from the Passport app.
2. **Set up and learn how it works.** The same setup, step by step. I show
   what each part does, and you make the call yourself.
3. **A team (coming soon).** Hosted in the cloud and shared by the whole team.

To do it by hand instead: <PASSPORT_DOCS_URL>.

---

## Message 2: the call (learn as you go)

Start it with the progress line. Show it, then stop and wait for the reply:
no menu, nothing else. On any reply (what it printed, "done", or "skip"), run
`passport-onboard mark welcome` and `doctor`, then send Message 3 and the
prerequisites (`stages.md`, Check prerequisites) as one message. If it
printed `"status":"rejected"`, see `troubleshooting.md`, "The user's call",
first line.

---

**The goal of this setup: you call an API without its key in the command.**

**Open a new terminal tab, keep it open, and run this.** It's how you call an
API today: the key is right in the command, and so in your shell history.

```bash
curl -s -H 'x-demo-api-key: sdfdsfdsfsdfdfsdfds' https://<PASSPORT_DEMO_API_HOST>/
```

It answers `{"status":"authenticated",…}`. It's a public sample key, so it's
safe to run. By the end of this setup, you run the same call with a secret
reference, `{{vault:…}}`, where the key is now: the key itself is never in
your command or your shell history.

**Tell me what it printed, or say skip.**

---

## Message 3: how it works, and the plan (learn as you go)

The first part of the prerequisites message, before the `doctor` table.

---

**Here's how Passport makes that call work without the key in it, and then
the plan.**

```text
┌─ 🟦 YOUR MACHINE ────────────────────────┐
│   You or your agent                      │
│       │  request with {{vault:<id>}}     │
│       ▼                                  │
│   Passport CLI + its daemon              │
└───────┼──────────────────────────────────┘
        │  sent with your client certificate
┌───────┼─ 🟩 YOUR NETWORK (VPC) ──────────┐     ┌─ 🟨 PASSPORT CLOUD ──────┐
│       ▼                                  │     │                          │
│   Passport Proxy ◀─────────── rules ─────┼─────┤ who may use which secret │
│       │      ▲                           │     │ on which API             │
│       │      │  real key                 │     │                          │
│       │   Secret Vault                   │     │ never sees a secret      │
└───────┼──────────────────────────────────┘     └──────────────────────────┘
        │  request with the real key
        ▼
    Target API
```

🟦 Your machine holds only secret references. 🟩 Your network is the only place the
real key is used: the Proxy fetches it from the Secret Vault. 🟨 Passport
Cloud holds the rules, never a secret. Here, the Proxy and the Secret Vault
(HashiCorp Vault) run in Docker on this machine. In production, the Proxy
runs in your own cluster.

Three steps:

1. **Get ready**: check the tools this setup needs, and sign in to the
   Passport app.
2. **Get the Proxy live**: I start the Secret Vault and the Proxy in Docker.
   You save the Proxy's ID from the app.
3. **Make your first call**: you save a Passport API key so I can register
   the sample API, then you sign in to the Passport CLI in your tab and run
   the same call with a secret reference.

After that, everything is optional: explore the app, protect your Passport
API key the same way, or secure one of your own APIs. You can stop after any step and
pick up later by saying "set up passport" again.
