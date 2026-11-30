# Welcome (show this before any action)

Show the text below to the user as written, in one message, before running
anything except `passport-onboard status`. Fill `<PASSPORT_DEMO_API_HOST>`
from `references/urls.env`, `<version>` from `status`'s `data.skillVersion`,
and `<update command>` for the agent you run in:

| Agent | Update command |
|---|---|
| Claude Code | `/plugin marketplace update passport-skills`, then `/plugin update passport@passport-skills` |
| Codex | `codex plugin marketplace update postmanlabs/passport-skills`, then start a new session |
| Anything else | `npx skills add postmanlabs/passport-skills` |

Then ask the setup-type question (`stages.md`, Choose your setup).

---

Passport lets you and your AI agents call APIs without ever holding the real
key. Your request carries a pointer like `{{vault:3f2a…}}`. The Passport Proxy
swaps it for the real key on the way out, and only for APIs you've been granted.

**First, see how you call an API today.** Open a new terminal tab, keep it
open, and run this sample call. The key is right there in the command, and so
in your shell history:

```bash
curl -s -H 'x-demo-api-key: sdfdsfdsfsdfdfsdfds' https://<PASSPORT_DEMO_API_HOST>/
```

It answers `{"status":"authenticated",…}`. It's a public sample key, so it's
safe to run. At the end, you run the same call with a pointer in place of the
key.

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

🟦 Your machine holds only pointers. 🟩 Your network is the only place the
real key is used: the Proxy fetches it from the Secret Vault. 🟨 Passport
Cloud holds the rules, never a secret. Here, the Proxy and the Secret Vault
(HashiCorp Vault) run in Docker on this machine. In production, the Proxy
runs in your own cluster.

The steps:

- **Choose your setup**, then **check prerequisites**: the tools it needs.
- **Sign in to the app**: sign up, or sign in to the Passport app.
- **Start the Secret Vault** and **deploy the Proxy**: I start both in Docker.
  You save a setup key and the Proxy's ID from the app.
- **Register the sample API**: I tell Passport about the call above and its
  key.
- **Sign in and call it with a pointer**: you sign in to the Passport CLI in
  your tab, then run the same call with a pointer.

After that, you can explore in the app, secure one of your own APIs, or
protect your Passport API key the same way. You can stop after any step and
pick up later by saying "set up passport" again.

*passport-setup <version>. To update: <update command>.*
