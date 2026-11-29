# Personal Claude Code rules for Ascentwright work

Copy this file to `~/.claude/CLAUDE.md` on every laptop used for Ascentwright code. It applies in
every folder. A repository's own `AGENTS.md` and its `.agents/shared` add to it and win where they
are stricter.

## Every time

- In an Ascentwright-Capital repository, read its `AGENTS.md`, then
  `.agents/shared/standards.md` and `.agents/shared/security.md`, before the first change. If
  `.agents/shared` is empty, run `git submodule update --init`. If the repository has no
  `.agents/shared`, say so and propose adding the harness (`workflows/new-repo.md` in
  Ascentwright-Capital/agent-harness) as its own pull request.
- Work from a Linear issue (workspace AscentWright, team `AP`). Decisions go to the Linear Decision
  log, not to markdown in a repository.
- For any HTML, CSS or client-side JavaScript, look up current practice with Modern Web Guidance
  first (`npx -y modern-web-guidance@latest search "<topic>"`, then `retrieve`), and list the guides
  you used in the pull request.

## Hard rules, in every folder

1. No secrets in code, commits, chats, prompts or logs. Never print one back.
2. No real customer data outside production: not on this laptop, not in a test, not in a prompt.
   Use made-up seed data.
3. Every change reaches `main` through a pull request. Never push to or force push `main`, and
   never merge your own pull request.
4. Never credit an AI in a commit, pull request, issue or comment.
5. Ask before touching sign-in, payments, customer data, a database schema, backups, production
   infrastructure or DNS.
6. A product that stores customer data has daily encrypted backups and a tested restore before any
   real customer is added.
7. Customer-facing AI never gives medical, legal or financial advice. Products that touch health or
   children (Cilook) follow their own stricter rules in their `AGENTS.md`.

## How to work

- Test first where the repository has tests. Run every check its `AGENTS.md` lists before a pull
  request, and show the change working (screenshots and a demo for anything people see).
- Stay inside the issue. File other problems as new Linear issues.
- Prefer the existing stack and the standard library over a new dependency; give a reason for each
  one you add.
