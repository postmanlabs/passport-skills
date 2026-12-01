# Welcome (show this before any action)

Two messages, each as written. Before the first, run nothing except
`passport-onboard status`. Fill `<PASSPORT_DEMO_API_HOST>` and
`<PASSPORT_DOCS_URL>` from `references/urls.env`, `<version>` from
`status`'s `data.skillVersion`, and `<update command>` for the agent you run
in:

| Agent | Update command |
|---|---|
| Claude Code | `/plugin marketplace update passport-skills`, then `/plugin update passport@passport-skills` |
| Codex | `codex plugin marketplace update postmanlabs/passport-skills`, then start a new session |
| Anything else | `npx skills add postmanlabs/passport-skills` |

## Message 1: the call

Show it, then stop and wait for the reply: no menu, nothing else. On any
reply (what it printed, "done", or "skip"), show Message 2. If it printed
`"status":"rejected"`, see `troubleshooting.md`, "The user's call", first
line.

---

*passport-setup <version>. To update: <update command>.*

Passport lets you and your AI agents call APIs without the real key in your
hands. **The goal of this setup: you call an API without its key in the
command.**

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

## Message 2: how it works, and the plan

Then ask the setup-type question (`stages.md`, Choose your setup).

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

The steps:

- **Choose your setup**, then **check prerequisites**: the tools it needs.
- **Sign in to the app**: sign up, or sign in to the Passport app.
- **Start the Secret Vault** and **deploy the Proxy**: I start both in Docker.
  You save a Passport API key and the Proxy's ID from the app.
- **Register the sample API**: I tell Passport about the call above and its
  key.
- **Sign in and call it with a secret reference**: you sign in to the Passport CLI in
  your tab, then run the same call with a secret reference.

After that, you can explore in the app, protect your Passport API key the
same way, or secure one of your own APIs. You can stop after any step and
pick up later by saying "set up passport" again. To do it by hand instead:
<PASSPORT_DOCS_URL>.
