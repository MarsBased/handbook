# AI Augmented Development

At MarsBased, all developers use [Claude Code](https://claude.ai/download) as our primary AI coding tool. AI writes most of our code, but engineers stay in control of the decisions and own the result.

This guide covers how we work with AI coding agents and how we set up our environment for consistent results.

## How we work with Claude Code

We use Claude Code, with the Fable model, from the start of a task to the end: exploring the codebase, writing the code and the tests, and fixing what comes up in review.

- **Plan when it helps.** For larger or less clear changes, ask Claude for a plan first (plan mode is useful here), review it, and agree on the approach before building. Small, well-defined tasks can go straight to implementation.
- **Ask Claude to check with you.** When there are several reasonable ways to do something, tell Claude to ask you rather than pick one silently.
- **Give it good inputs.** The output is only as good as what Claude starts from: an issue with clear acceptance criteria, a defined data model, existing code to follow and an up-to-date `CLAUDE.md`. Time spent here saves more time in review.
- **Review the result.** Check that the output does what the requirements ask, fits the rest of the system, and is something you can explain and stand behind. Read the changed files, run it and QA it yourself. Reviewing a large AI-generated change can take days, and that's expected.

## CLAUDE.md and rules

Claude Code starts every session with a fresh context window. `CLAUDE.md` files give it persistent instructions so you don't re-explain the same things every time.

We maintain a project-level `CLAUDE.md` in every repository with:

- Build and test commands.
- Project conventions and architecture decisions.
- Common workflows and gotchas.

When a project spans several repositories (for example, an API and a front end), run Claude Code from a parent folder that holds them all. Put shared rules in a `CLAUDE.md` at the root of that folder and keep repository-specific details in each repository's own `CLAUDE.md`. This gives Claude the context of the whole system. A single repository or a monorepo doesn't need this.

For more granular control, we use `.claude/rules/` files scoped to specific file types or directories (e.g., testing conventions that only load when working on test files).

Keep instructions concise, specific, and verifiable. "Use 2-space indentation" works better than "format code nicely."

## Context management

The context window is finite. How you manage it directly affects output quality. Key practices:

- **Start fresh for new tasks** — Use `/clear` when switching to an unrelated task.
- **Rewind over correction** — If Claude goes down a wrong path, use `/rewind` to go back instead of asking it to fix its own mistakes. Then re-prompt with what you learned.
- **Compact when needed** — Use `/compact` when a session feels bloated with stale debugging context.
- **Delegate noisy work to subagents** — When a task generates lots of intermediate output you won't need again (large searches, verification), let a subagent handle it so your main context stays clean.

## Skills and subagents

**Skills** are reusable, project-specific workflows packaged as prompts. They load on demand when you invoke them (e.g., `/review`, `/commit`) rather than occupying context at all times. We use skills for repetitive workflows like code reviews, commit message generation, and PR creation.

**Subagents** are independent Claude Code instances that run in isolation with their own context window. A useful mental model: treat a subagent the way you would treat someone you're delegating work to. When you identify a task you would hand off to a colleague — self-contained, well-defined, with a clear deliverable — that's a good candidate for a subagent. You scope the work, hand it over, and get back a result without being involved in the intermediate steps.

A concrete example is the `pr-code-reviewer` agent. When a PR is ready for review, open a terminal, start Claude, and share the GitHub PR URL. The agent fetches the diff, evaluates it against a defined checklist — security, naming, test coverage, SOLID principles, commit conventions — and returns a structured review draft. Code review becomes something you delegate rather than something you do yourself.

We don't default to subagents. We only reach for them when there is a clear reason:

1. **Parallelization** — When multiple independent tasks can run simultaneously (e.g., researching two unrelated parts of the codebase at once).
2. **Specific isolated tasks** — When a well-defined task would generate large amounts of intermediate output that would pollute the main session (e.g., broad codebase searches, running verification suites).

Only the final result of a subagent returns to your main context, keeping it clean. If the task doesn't clearly benefit from parallelization or isolation, work directly in your main session.

## Sandboxing

By default, any shell command Claude Code runs has the same access you do: your whole filesystem, your whole network. We enable sandbox mode on all machines to contain that.

The sandbox is an OS-level isolation layer for Bash commands and their child processes — Seatbelt on macOS, bubblewrap on Linux and WSL2. It is enforced by the operating system, not by the model, so it holds regardless of what Claude decides to run or whether a command does more than its name suggests.

It has two layers:

- **Network** — Traffic from sandboxed commands goes through a proxy that enforces a domain allowlist. No domains are pre-approved: the first time a command needs to reach a new domain, Claude Code asks for approval, and approving allows that host for the rest of the session.
- **Filesystem** — Commands can only write to the working directory and the session temp directory. No writing to `~/.zshrc`, `/bin`, or anything outside the project.

### Enabling it

Enable it globally in your user settings at `~/.claude/settings.json`:

```json
{
  "sandbox": {
    "enabled": true,
    "filesystem": {
      "denyRead": [
        "~/.aws",
        "~/.ssh",
        "~/.gnupg",
        "~/.netrc",
        "~/.git-credentials",
        "~/.config/gh",
        "~/.config/gcloud",
        "~/.docker/config.json",
        "~/.kube/config",
        "~/.npmrc",
        "~/.pypirc",
        "~/.cargo/credentials.toml",
        "~/.azure",
        "~/.terraformrc",
        "~/.terraform.d"
      ]
    },
    "credentials": {
      "envVars": [
        { "name": "GITHUB_TOKEN", "mode": "deny" },
        { "name": "GH_TOKEN", "mode": "deny" },
        { "name": "AWS_ACCESS_KEY_ID", "mode": "deny" },
        { "name": "AWS_SECRET_ACCESS_KEY", "mode": "deny" },
        { "name": "AWS_SESSION_TOKEN", "mode": "deny" },
        { "name": "NPM_TOKEN", "mode": "deny" },
        { "name": "ANTHROPIC_API_KEY", "mode": "deny" },
        { "name": "OPENAI_API_KEY", "mode": "deny" },
        { "name": "RENDER_API_KEY", "mode": "deny" },
        { "name": "DATABASE_URL", "mode": "deny" },
        { "name": "RAILS_MASTER_KEY", "mode": "deny" },
        { "name": "SECRET_KEY", "mode": "deny" }
      ]
    }
  }
}
```

The two blocks cover the two ways a secret leaks into a shell command. `denyRead` blocks sandboxed commands from reading credential files and directories on disk. `credentials.envVars` unsets those variables before each sandboxed command runs, so a token exported in your shell is not inherited by whatever Claude executes. Deny entries merge across every settings scope and only ever narrow access, so a project can add to this list but never remove from it.

A denied variable is gone entirely for sandboxed commands, which will break a tool that genuinely needs it. If that happens, drop that single entry rather than removing the block.

You can also run `/sandbox` inside a session, which opens a panel to configure it per project and tells you whether any dependency is missing. Choose Auto-allow mode: sandboxed commands run without prompting because the sandbox boundary is what contains them, and anything that can't be sandboxed falls back to the regular permission flow.

On Linux and WSL2, install the dependencies first with `sudo apt-get install bubblewrap socat` and restart Claude Code. Native Windows is not supported — run Claude Code inside WSL2.

Pre-approve the domains you always need with `sandbox.network.allowedDomains` to avoid repeated prompts, and grant extra write paths with `sandbox.filesystem.allowWrite` when a tool genuinely needs them. Keep both lists narrow: a broad allowed domain is a data exfiltration path, since the proxy does not inspect TLS traffic by default.

### What it does not cover

The sandbox applies to Bash commands only. Claude Code's built-in tools — Read, Edit, Write, WebFetch — along with MCP servers and hooks run in-process and are governed by the permission system instead.

Within the sandbox, only writes are restricted by default: commands can read the entire machine unless you say otherwise, and there is no built-in credential deny list. That is why the `denyRead` and `credentials` entries above are part of the baseline config rather than an optional extra.

## Hooks

Hooks are shell scripts that Claude Code runs automatically at specific points during a session — before reading a file, after writing one, when a tool is called, and so on. They run outside of Claude's context and cannot be overridden by prompts, which makes them the right place to enforce hard rules.

We use hooks for two main purposes:

- **Security** — to prevent Claude from reading files that contain secrets or credentials, regardless of what the task is or what it is asked to do.
- **Static analysis and formatting** — to run tools like ESLint (with [ESLint Stylistic](https://eslint.style/) for formatting) or RuboCop automatically after Claude modifies a file, so the codebase stays consistent without Claude having to remember to do it. For example, we run `eslint --fix` on every TypeScript file Claude edits.

### Pre-read hook

Our `pre-read` hook runs before Claude reads any file. It blocks access to:

- **Credential files** — any file whose name starts with `.env` (`.env`, `.env.local`, `.env.production`, etc.) and `.netrc`.
- **Sensitive directories** — `.ssh`, `.aws`, `.gnupg`, `.kube`, and `.docker`.

If Claude tries to read a blocked path, the hook exits with a non-zero code and returns a `BLOCKED:` message. Claude Code surfaces this as an error and does not proceed with the read.

The hook lives at `.claude/hooks/pre-read.sh` in the project repository and is wired up in `.claude/settings.json` under the `hooks` key.

## Resources

- [Session management and the 1M context window](https://claude.com/blog/using-claude-code-session-management-and-1m-context) — Anthropic's guide to managing Claude Code sessions: when to clear, rewind, compact, or delegate to subagents.
- [How Claude remembers your project](https://code.claude.com/docs/en/memory) — Official documentation on CLAUDE.md files, `.claude/rules/`, auto memory, and how to write effective persistent instructions.
- [Configure the sandboxed Bash tool](https://code.claude.com/docs/en/sandboxing) — Official documentation on the Bash sandbox: filesystem and network isolation, settings reference, and managed deployment options.
- [Claude Code in Action](https://anthropic.skilljar.com/claude-code-in-action) — Anthropic's hands-on training course covering Claude Code architecture, tool usage, context management, MCP servers, and GitHub integration through video lessons and projects.
