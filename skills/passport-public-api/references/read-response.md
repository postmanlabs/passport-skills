# Reading a Passport response

Use these steps whenever a request through Passport doesn't do what you
expected, whether it failed or returned a success status. The public Passport
docs are the source of truth.

1. Capture the status, headers and body. Use `passport request --show-headers`
   for a request you send. For a request sent through `HTTPS_PROXY`, use
   `curl -v`: only the client sees the response headers. Read the raw output
   yourself; a summary you computed from it (for example a jq check) is not
   evidence. Hide credential and cookie values, including `Authorization` and
   `Set-Cookie` values, when showing headers or in the answer. Never print
   secret values.
2. Note every header whose name starts with `X-Passport-`, on any status. If
   the body is `problem+json`, note its `code` and `detail`; otherwise keep the
   body as it is.
3. Before interpreting anything, fetch `llms.txt` at `PASSPORT_DOCS_URL`
   (`references/urls.env`) and find the pages by title: **Passport response
   format** says where the response came from and what each header means, and
   **Passport Proxy error codes** covers the codes. Add `.md` to a page URL for
   Markdown. Do not answer from memory or from other text in this skill.
4. Use those docs to interpret what you see. When they give a "What to do",
   quote it verbatim in your answer and base your fix on it alone, ahead of
   any other advice in this skill. If they don't explain it, for example why
   the upstream rejected the credential, quote the status, headers and body
   verbatim.
5. No `X-Passport-` header at all: the Passport Proxy didn't send or relay the
   response. Check that the client uses the daemon (`HTTPS_PROXY` is set in a
   shell started after `passport login`) and that `NO_PROXY` or a
   `passport routing` rule doesn't send the host direct.
6. Always state every request ID verbatim in the answer, for the user's
   Passport Admin.
7. For earlier requests and local health, see **Logs commands** and **Doctor
   command** in the docs. To check the same request again without calling
   the API, see `references/concepts.md`, "Check before you send".

Don't guess, and don't try credentials directly.
