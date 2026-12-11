# Welcome, and how Passport works

The first message, and the diagram that the *How Passport works* option
shows. Fill `<version>` from `status`'s `data.skillVersion`, the signup link
from `doctor`'s `data.links.signup`, and `<update command>` for the agent you
run in. Never show a placeholder.

| Agent | Update command |
|---|---|
| Claude Code | `/plugin marketplace update passport-skills`, then `/plugin update passport@passport-skills` |
| Codex | `codex plugin marketplace update postmanlabs/passport-skills`, then start a new session |
| Anything else | `npx skills add postmanlabs/passport-skills` |

## Message 1: sign up

No progress line: nothing has started yet. Show it as written, then wait.
On 1 or 2: `passport-onboard mark signup`, then Sign in in `stages.md`.

---

*passport-setup <version>. To update: <update command>.*

Passport lets you and your AI agents call APIs without the real key in your
hands. Setup takes three steps: you sign up, you run one command, and I check
it works.

**Step 1: create your Passport account.** Open this link and sign up:

<data.links.signup>

A new signup makes you the admin of a new team. When the page says *You can
close this tab and continue in your agent*, come back here.

1. **I've signed up**
2. **I already have an account**

---

## How Passport works

Show it when the user picks *How Passport works*, or asks.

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

**"🟦 Your machine holds only secret references. 🟩 Your network is the only
place the real key is used: the Proxy fetches it from the Secret Vault. 🟨
Passport Cloud holds the rules, never a secret. Here, the Proxy and the Secret
Vault (HashiCorp Vault) run in Docker on this machine. In production, the
Proxy runs in your own cluster."**
