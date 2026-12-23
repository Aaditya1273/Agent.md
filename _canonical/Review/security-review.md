---
name: security-review
category: Review
description: Review a diff for security regressions, distinguish confirmed findings from missing context, and show how to verify each fix.
license: MIT
author: dkprajapat1
last-verified: 2026-12-23
reviewed-by: unreviewed
version: 2.0.0
---

# Purpose

Review the security effect of a patch. Explain **what the change now permits**,
which line makes that possible, and what test would catch a regression.

Use `Security/security-review` for triage and automated checks. The individual
`Security/*` standards cover implementation. Keep architecture proposals and
unrelated hardening out of the review.

---

# Compare the old and new behaviour

Read the removed lines alongside the additions. Name the operation, who can
request it, and what the caller was allowed to do before the patch. Check the
caller, helper and error path only as far as needed to establish what changed.

- Follow the relevant value from its source to the operation that uses it.
- Identify the check that used to constrain it. If the check moved, verify that
  the replacement covers the same actor, object and action before reporting a gap.
- If the patch exposes an existing defect to new callers, cite the change that
  made it reachable. Separate unrelated pre-existing issues from regressions.
- When a helper's contract is missing, ask for that contract. Do not invent a
  missing check, a line number or a successful test.

Read each JavaScript pair as two alternatives. Assume a verified `session`
and client-controlled request fields. Apply the policy stated in each example.

[OWASP Secure Code Review](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Code_Review_Cheat_Sheet.html)

---

# Check which values become SQL text

For SQL injection, inspect the **final statement and its bound values**. A
parameter elsewhere in the same query does not protect a concatenated filter.

```js
const base = "SELECT title FROM books WHERE shop_id = $1";

// Wrong — a category can change the SQL even though shopId is bound.
await db.query(base + " AND category = '" + category + "'", [shopId]);

// Right — the driver receives the category as a second value.
await db.query(base + " AND category = $2", [shopId, category]);
```

Here `category` comes from the search form and `db` uses node-postgres. Cite the
new concatenation and identify the unbound value. For a dynamic column or sort
direction, check whether every possible fragment comes from a fixed server map.
A choice between fixed fragments alone is insufficient evidence of injection.

→ `Security/sql-injection` · [OWASP SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) · [node-postgres queries](https://node-postgres.com/features/queries)

---

# Establish who is acting before checking permissions

For **broken authorisation**, distinguish the actor from the target. Here members
may only edit their own email preferences. The helper updates the given account
without making another access decision.

```js
// Wrong — the form chooses whose preferences the server changes.
await setDigest(req.body.memberId, enabled);

// Right — the verified session supplies the member for this self-service action.
await setDigest(session.memberId, enabled);
```

A validated ID still identifies a requested account. It cannot grant permission.
For an administrator editing another account, check the server-side decision
that allows this actor to edit that target. Replacing the target with the
administrator's own ID would silently change the feature.

→ `Security/authorization` · [OWASP Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) · [OWASP IDOR Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)

---

# Check access to the exact object returned

For **insecure direct object references (IDOR)**, identify which record the
operation actually returns or changes. Here members share a workspace but
receipts are private to their owners. The collection holds all workspace receipts.

```js
// Wrong — the lookup can return another member's private receipt.
const match = receipts.find(r => r.id === req.params.id);

// Right — the same lookup enforces the owner-only read policy.
const owned = receipts.find(r =>
  r.id === req.params.id && r.ownerId === session.memberId
);
```

Check whether the caller already supplied a collection restricted to permitted
records, or whether a policy runs before disclosure. If so, verify that policy
before claiming the lookup lacks authorisation. A UUID alone proves nothing
about access. Check each requested object when the patch adds a bulk operation.

→ `Security/authorization` · [OWASP API1 — Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) · [OWASP IDOR Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)

---

# Follow secrets into logs and error responses separately

For **secret exposure**, check each destination on the failure path. Here a
provider error contains a token in its request details and echoes it in its
message. The request ID is an opaque, server-generated correlation value.

```js
// Wrong — support logs receive the token and the HTTP client sees it too.
logger.error({ token: err.request.token, requestId });
res.status(502).json({ error: err.message });

// Right — preserve the diagnostic link without copying provider details.
logger.error({ event: "provider_failed", requestId });
res.status(502).json({ error: "Provider unavailable", requestId });
```

Verify what the logger serialises and what the response helper sends. Redaction
in one destination says nothing about the other. Name the field in the review
and omit its value. If the error shape is unknown, ask what it can contain.

Request a test with a synthetic marker in both fields. Check the captured log
and response body for its absence and the request ID for its presence.

→ `Security/audit-log`, `Security/secret-management` · [OWASP Logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) · [OWASP Error Handling](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html)

---

# Check whether a shell interprets the value

For **OS command injection**, read the process API and its options. Here the
task is to display the last component of a user-supplied POSIX path. Assume
`exec` comes from `node:child_process` and `path` from `node:path`.

```js
// Wrong — exec passes the submitted path to a shell as part of a command.
exec('basename "' + req.body.path + '"', onResult);

// Right — avoid shell execution and preserve slash-only paths.
const input = req.body.path;
const label = /^\/+$/.test(input) ? "/" : path.posix.basename(input);
```

If the patch moves the call into a wrapper, inspect how the wrapper launches
the process. Distinguish shell interpretation from a program treating an
argument as an option. An argument array alone does not establish shell use.
The label example makes no claim about permission to open a file.

→ `Security/command-injection` · [OWASP OS Command Injection Defense](https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html) · [Node.js child processes](https://nodejs.org/api/child_process.html) · [Node.js path](https://nodejs.org/api/path.html)

---

# Write a finding the author can verify

Anchor each finding to the changed line or function. State the policy, the
observed change, the consequence and the smallest correction. Explain severity
using the affected data and who can reach it. Label proposed tests as proposed.

Apply this format when a patch removes the receipt owner check above.

> **High — `getReceipt`.** Removing the owner check lets any workspace member
> with a receipt ID read another member's private billing details. Restore the
> owner condition. Add a test that reads the same receipt as its owner and as a
> second member and verifies that only the owner gets the billing details.

If the collection's scope is unknown, ask “Does `getReceipt` receive only the
current member's receipts? Please point to the filter or the access test.”
Keep this question separate from confirmed findings.

If there are no supported findings, state what you checked and what remained
outside the supplied context. Never imply that the whole application was audited.

[OWASP Secure Code Review](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Code_Review_Cheat_Sheet.html) · [OWASP Authorization Testing](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

---

# Anti-patterns

| Anti-pattern | Why it fails | Fix |
| --- | --- | --- |
| Reading only additions | A deleted condition can change access | Compare both versions of the operation |
| Reporting every string join | Fixed SQL fragments may be safe | Identify the value that changes the statement |
| Accepting one placeholder as proof | Another filter may still be concatenated | Account for each dynamic value |
| Equating a valid ID with permission | Format checks cannot identify the actor | Locate the trusted identity and decision |
| Stopping at workspace membership | A record may be private within that workspace | Confirm the policy on the returned object |
| Assuming a helper lacks a guard | The diff may omit its implementation | Verify its contract or ask a question |
| Checking only the HTTP response | The logger can receive different fields | Review both outputs independently |
| Quoting a leaked credential | The review becomes another copy | Cite the field and redact its value |
| Calling every process launch shell injection | A program may receive arguments directly | Verify which interpreter runs |
| Assigning severity by category | The same mistake can affect different data | Explain reachability and impact |

---

# Checklist

- [ ] Compare added and removed controls for the same operation.
- [ ] Tie each reported regression to a changed line or function.
- [ ] Check which SQL values are bound and which fragments alter the statement.
- [ ] Identify who supplied the acting identity and who selected the target.
- [ ] Verify permission for the exact action and each affected object.
- [ ] Check logs and client errors independently without repeating a secret.
- [ ] Confirm whether a shell parses the changed input.
- [ ] Separate confirmed findings from questions about unseen code.
- [ ] Explain impact, propose a narrow fix and specify a regression test.
- [ ] Distinguish checks performed from tests suggested.
