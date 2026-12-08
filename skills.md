# Skill stack

The skills every Ascentwright repository can load in Claude Code. This repository is a Claude Code
plugin marketplace named `ascentwright`: [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json)
lists each skill set as a plugin and pins it to one reviewed commit of its upstream repository.
Nothing from upstream is copied here. Skills we write ourselves live in
[`plugins/ascentwright/`](plugins/ascentwright/), the `ascentwright` plugin.

[standards.md](standards.md) and the repository's `AGENTS.md` win over any skill. Where a skill says
to proceed without asking, the "Ask Ken" rule still applies. Where a skill opens, merges or
force pushes a pull request, the hard rules still apply.

## Core plugins

The settings template turns these on in every repository.

| Plugin | From | Use it for |
|---|---|---|
| `pstack` | Lauren Tan's pstack, [Claude Code port](https://github.com/michael-denyer/pstack-claude) | Planning and review: `/pstack:architect`, `/pstack:how`, `/pstack:why`, `/pstack:interrogate`, `/pstack:tdd`, `/pstack:unslop`. |
| `ascentwright` | This repository, [`plugins/ascentwright/`](plugins/ascentwright/) | `/ascentwright:be-ambitious`: make a task deeper, not bigger, and rewrite its prompt. |
| `mattpocock-skills` | [mattpocock/skills](https://github.com/mattpocock/skills) | Issue to code: `/mattpocock-skills:grill-me`, `to-spec`, `to-tickets`, `tdd`, `diagnosing-bugs`, `code-review`. |
| `emilkowalski-skills` | [emilkowalski/skills](https://github.com/emilkowalski/skills) | Interface work: `/emilkowalski-skills:emil-design-eng`, `animate`, `review-animations`, `break-ui`. |
| `modern-web-guidance` | [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) | Any HTML, CSS or client-side JavaScript: looks up current web platform practice before code is written (required, see "Web code" in [standards.md](standards.md)). Also `/modern-web-guidance:chrome-extensions` for Manifest V3 extensions. |

`modern-web-guidance` calls `npx -y modern-web-guidance@latest`, so it needs Node 22 and network
access to the npm registry. The settings template allowlists that one command. The skill text is
pinned like every plugin here; the guides come from the latest npm release, published by the Chrome
team.

`pstack` runs a hook at session start. It tells the agent to route larger tasks through
`/pstack:poteto-mode`.

## Opt-in plugins

Listed in the marketplace and off by default. Turn one on in the repository that needs it.

| Plugin | From | Use it for |
|---|---|---|
| `superpowers` | [obra/superpowers](https://github.com/obra/superpowers) | Brainstorming, written plans, systematic debugging. Runs its own hook at session start, so do not pair it with `pstack` without a reason. |
| `impeccable` | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Frontend design polish, audit and critique. Runs hooks after edits. |
| `frontend-design`, `webapp-testing`, `skill-creator` | [anthropics/skills](https://github.com/anthropics/skills) | Building an interface, testing a web app with Playwright, writing a skill. |
| `web-design-guidelines`, `react-best-practices` | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | Reviewing UI code; React and Next.js performance. |
| `differential-review`, `insecure-defaults`, `supply-chain-risk-auditor` | [trailofbits/skills](https://github.com/trailofbits/skills) | Security review of a change, of configuration, and of dependencies. |
| `agent-skills` | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | Spec, plan and build in files that survive a long session: `/spec`, `/plan`, `/build`, plus review, test and launch checklists. Overlaps `pstack` and `mattpocock-skills`; pick one planning flow per repository. |
| `security-scan` | [Anthropic's Claude Security plugin](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-security) | A full security scan of a repository or a branch, with verified findings and patch files: `/security-scan:claude-security`. A scan costs many tokens and asks first. Runs hooks that guard its own agents. |
| `stripe-best-practices` | [stripe/ai](https://github.com/stripe/ai/tree/main/skills/stripe-best-practices) | Payments, webhooks, Connect, billing and tax done Stripe's way. Payments still need Ken's yes. |
| `supabase` | [supabase/agent-skills](https://github.com/supabase/agent-skills) | Supabase Auth, row level security, migrations and Postgres performance. Adds Supabase's docs-only MCP server, which reads no project data. |
| `expo` | [expo/skills](https://github.com/expo/skills) | React Native apps with Expo: setup, UI, EAS builds and updates, App Store rules. Name the skill in the prompt. |
| `playwright-cli` | [microsoft/playwright-cli](https://github.com/microsoft/playwright-cli) | Click through an app in a real browser from the shell and write re-runnable tests. Needs `npm install -g @playwright/cli`. |
| `scroll-craft` | [nateherkai/scroll-craft](https://github.com/nateherkai/scroll-craft) | Scroll-driven websites with a screenshot checker. Build from your own images; its image generation needs a paid kie.ai key that stays out of every repository. |
| `humanizer` | [blader/humanizer](https://github.com/blader/humanizer) | Rewrite copy that reads as AI-written, keeping what it says. |
| `google-workspace-cli` | [googleworkspace/cli](https://github.com/googleworkspace/cli) | Gmail, Drive, Calendar, Docs, Sheets and Slides from the shell (95 skills). Needs the `gws` binary and each person's own Google Cloud OAuth sign-in. |
| `openseo` | [every-app/open-seo](https://github.com/every-app/open-seo) | Keyword, competitor, backlink and site audits over real search data. Connects to OpenSEO's hosted MCP server, which needs a paid OpenSEO account. |

To turn one on, add `"<plugin>@ascentwright": true` under `enabledPlugins` in the repository's
`.claude/settings.json`, then run the install script.

## Install

Each person runs this once per clone, from the repository root, and again after a pull request that
bumps `.agents/shared`:

```sh
sh .agents/shared/scripts/install-skills.sh
```

It registers `.agents/shared` as the marketplace and installs every plugin the repository enables.
Skills appear in the next Claude Code session as `/<plugin>:<skill>`. In agent-harness itself, run
`sh scripts/install-skills.sh`: the marketplace is the repository root.

A Claude Code cloud session does not load plugins that a repository's settings turn on. Two ways to
give cloud sessions the stack:

- **The cloud environment's setup script.** It runs before Claude starts, so a plugin it installs is
  loaded. For an environment whose sessions include agent-harness:

  ```sh
  if [ -f agent-harness/.claude-plugin/marketplace.json ] && command -v claude >/dev/null; then
    claude plugin marketplace add ./agent-harness || claude plugin marketplace update ascentwright || true
    claude plugin install pstack@ascentwright --scope user || true
    claude plugin install ascentwright@ascentwright --scope user || true
    claude plugin install modern-web-guidance@ascentwright --scope user || true
  fi
  ```

  It reads the marketplace from the session's checkout of agent-harness, so each plugin stays at the
  `sha` pinned here.
- **The organization's managed settings.** An owner of the Claude organization adds the same
  `extraKnownMarketplaces` and `enabledPlugins` keys, with the marketplace source
  `{ "source": "github", "repo": "Ascentwright-Capital/agent-harness", "ref": "<full commit id>" }`.

Set `ref` to the full 40-character id of a reviewed commit on `main`, never a branch name. Without
`ref`, every cloud session follows whatever is on `main` at that moment and skips the review each
repository gives a submodule bump. Move `ref` forward the same way: read the harness diff, then
update the managed settings.

## Change the stack

A plugin can run hooks and scripts on every machine that installs it, so every change is a pull
request here.

- **Bump a pin.** Read the upstream diff between the old and the new commit, then change `sha`.
- **Add our own skill.** Put it in `plugins/ascentwright/skills/<name>/SKILL.md` and add it to the
  table above. It reaches a repository with the next `.agents/shared` bump.
- **Add a plugin.** Add an entry with a full 40-character `sha`. Make it `"defaultEnabled": false`
  unless every repository needs it, and add it to the table above.
- **Check it.** Run `claude plugin validate .`, then install the changed plugin from a local copy of
  the marketplace and confirm `claude plugin details <plugin>` lists its skills.

Not included: [garrytan/gstack](https://github.com/garrytan/gstack), which ships its own installer
and browser binary and is not a plugin.
