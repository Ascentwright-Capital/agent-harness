# Security and customer data

These rules apply to every Ascentwright-Capital repository that stores, moves or shows data about a
customer, a customer's family or a team member, written by a person or by an AI agent. They add to
[standards.md](standards.md). A repository can make them stricter in its own `AGENTS.md`; it cannot
loosen them.

"Customer data" means anything that identifies or describes a person who uses one of our products:
names, phone numbers, addresses, plates, payment tokens, children's records, logs, messages and
locations. Indonesia's personal data protection law (UU 27/2022) calls a child's data and health
data "specific personal data"; treat them as the most sensitive data we hold.

## Hard rules

Breaking one is a bug, even if every check passes.

1. **Every production database is backed up automatically, every day, encrypted, and a restore has
   been tested.** No product goes live, and no real customer is added, before the first restore
   test passes. Details under "Backups and versions".
2. **Customer data is never deleted or overwritten without a way back.** Deletes a customer asks
   for are the exception, and they follow the product's retention rule (below).
3. **Customer data stays in production.** Never copy it to staging, a laptop, a spreadsheet, a chat,
   an AI prompt, a test fixture or a pull request. Staging and tests use made-up seed data.
4. **No team member reads customer data by default.** Access to a customer's records happens only to
   fix a fault that customer reported, with their permission, and every access is recorded (who,
   when, which records, why). Build it that way: no admin screen or query that shows customer
   records without leaving that record.
5. **No customer data to an outside service unless the product's `AGENTS.md` allows that service by
   name**, under a data-processing contract. AI providers get the minimum: identifiers replaced
   first, health fields never, and only on a business or API plan that does not train on our data.
6. **Secrets live only in the platform** (Railway variables, Cloudflare secrets, the server's
   `.env`, the password manager). Never in a repository, a log, a chat, an issue or an AI prompt.
   A secret that leaked is rotated the same day, even if the leak was "only internal".
7. **Encrypted in transit and at rest.** HTTPS everywhere, TLS to every database, and encryption at
   rest switched on for every database, bucket and backup.

## Backups and versions

The goal: whatever goes wrong (a bad deploy, a wrong migration, a deleted row, a hacked account, a
provider outage), we can bring every customer's data back to how it was, and we know how long that
takes.

- **Daily automatic backups** of every production database, kept for at least 30 days, encrypted.
  Where the plan offers point-in-time recovery, turn it on.
- **A second copy outside the main account.** At least once a week, an encrypted copy of each
  production database goes to storage in a different account (and, where practical, a different
  provider) that the app's own credentials cannot delete. Same region rules as the product.
- **Backups follow the retention rule.** When a customer's data must be deleted, it also leaves the
  backups within the period the privacy notice states (30 days unless the product says otherwise).
  Backups expire on schedule; no "keep forever" backups of customer data.
- **Test the restore.** Before launch, then once a month, restore the latest backup into a separate,
  private environment, check that the row counts and a few known records match, delete the copy,
  and log the result (date, backup used, time taken, who) in the product's Linear project. A backup
  that has never been restored does not count as a backup.
- **Before every migration** on a production database, take a fresh backup or confirm point-in-time
  recovery covers the moment. Migrations are additive first (add, move, then remove in a later
  release), as in each repository's own standards.
- **Versions of what people write.** Records a customer or the team writes and may want back
  (logs, notes, plans, content records) are never edited in place without history. Keep earlier
  versions (a history table, an `updated_at` plus previous-value audit row, or soft delete with a
  purge date), so a mistake can be undone without a full restore.
- **Code and configuration are versioned in Git**, and every deploy is a tagged or merged commit, so
  any release can be rolled back. Infrastructure settings live in the repository
  (`railway.json`, `wrangler.toml`, `compose.yaml`); secrets do not.

## Secure coding

Apply these on every change. The "Security review" step of
[`workflows/feature.md`](workflows/feature.md) checks them.

- **Input.** Validate every input at the boundary with a schema (Zod, Pydantic). The server decides
  prices, permissions and IDs; never trust them from the client.
- **Queries.** Parameterised queries or the ORM only. No SQL, shell command or file path built from
  user input.
- **Auth and access.** Every route checks who the caller is and that they may touch that household's
  or account's data, on the server. Test the "other family's ID" case for every route that takes an
  ID. Sessions and tokens expire; tokens are checked with a public key where the design allows.
- **Least privilege.** Each service, job and agent gets only the credentials it needs. No agent holds
  production database credentials. Analysts and dashboards read a minimised analytics copy, never
  production.
- **Logs.** Log IDs, never personal data, health data, tokens or full request bodies. Error messages
  shown to users never include stack traces or internal details.
- **Dependencies.** Add one only with a reason in the pull request. Keep Dependabot on, and fix a
  high or critical advisory within 7 days. Lock files are committed.
- **Web.** Follow Modern Web Guidance's `security` guide for browser code ("Web code" in
  [standards.md](standards.md)): content security policy, safe handling of HTML from any source,
  secure cookies, no secrets in client code.
- **AI features.** Treat model output as untrusted input: validate it before it is stored, shown or
  acted on. A model never decides money, safety, a release or a message to a customer on its own.
  Prompts and fixed answers that customers see are versioned in the repository and tested.
- **Uploads and files.** Check type and size on the server, store outside the web root, and serve
  through signed, expiring links.

## When something goes wrong

If you see or suspect that customer data was exposed, changed, lost or accessed without permission:

1. Tell the product owner and Arthur at once, through the channel the product's `AGENTS.md` names.
   Do not wait to be sure.
2. Contain it: revoke keys, stop the feature, rotate secrets.
3. Write down the time it was found. Under UU 27/2022 affected people and the regulator must be told
   in writing within 3 x 24 hours of that time; the product's incident plan says how.
4. Keep the evidence. Do not delete logs or data related to the incident.

## Rules for AI agents

- Before a change that touches authentication, payments, customer data, a database schema,
  backups, production infrastructure or DNS, stop and ask the reviewer named in the repository's
  `AGENTS.md`. Say what you plan and why.
- Never ask for, paste, print or store a secret or a customer's real data in a session, a prompt, a
  commit or a pull request. If you meet one, stop, do not repeat it, and tell the person.
- Run the security review (the `differential-review` and `insecure-defaults` skills, or the
  checklist above) on every change in the areas above, and report what it found under "How it was
  tested".
