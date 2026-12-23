## **DevKit CLI — Proposed Roadmap**

**Current state**

- PR #1 — Bootstrap foundation: merged.
- PR #2 — Local verification runner: merged.
- PR #3 — Beginner-friendly handbook: merged.
- PR #4 — Technical Debt Resolver direction: open, awaiting your review.

Links: [Repository](https://github.com/tsumikageno/devkit-cli?utm_source=chatgpt.com) · [PR #4](https://github.com/tsumikageno/devkit-cli/pull/4?utm_source=chatgpt.com)

Currently, `devkit verify` is the implemented command. The other workflow commands remain planned.

Here's how I'd organize the next stages.

## **Phase 1 — Complete the developer workflow**

**Goal: Make everyday development less repetitive.**

| Command         | Purpose                                    |
| --------------- | ------------------------------------------ |
| `devkit init`   | Set up project configuration               |
| `devkit verify` | Run local checks                           |
| `devkit start`  | Sync base branch and create feature branch |
| `devkit commit` | Suggest and confirm commit messages        |
| `devkit pr`     | Push branch and create PR                  |
| `devkit sync`   | Safely update local base branch            |

Important details:

- Detect existing scripts rather than inventing new ones.
- Don't overwrite existing configurations.
- Keep GitHub CLI optional where possible.
- Explain what each command does before consequential actions.

**Milestone:** A beginner can manage a responsible local-to-PR workflow without depending on a hosted development platform.

## **Phase 2 — Project Understanding**

**Goal: Help developers understand what they've built.**

This is where our Technical Debt Resolver begins.

| Capability            | What it does                                             |
| --------------------- | -------------------------------------------------------- |
| Project inventory     | Identify framework, scripts, folders and configuration   |
| Configuration tracing | Explain aliases, entry points and settings               |
| Dependency tracing    | Connect installed packages to actual usage               |
| Structure analysis    | Understand file responsibilities and relationships       |
| Data-source discovery | Identify local JSON, TS, APIs, databases and CMS sources |

We should start read-only.

No automatic refactoring. No deleting packages because an AI thinks they're unused.

**Milestone:** Developers can understand an unfamiliar project before changing it.

## **Phase 3 — Technical Debt Assistant**

**Goal: Turn project understanding into practical recommendations.**

This is the feature we've been discussing.

The output should include:

- Evidence-based findings.
- Plain-language explanations.
- Confidence levels.
- Practical severity and priority.
- Suggested improvements.
- Risks and dependencies.
- Verification instructions.

And the most important behavior:

Sometimes DevKit recommends doing nothing.

A large file isn't automatically bad. Similar functions aren't automatically reusable. An unfamiliar architecture isn't automatically defective.

**Milestone:** Developers know what deserves attention and why.

## **Phase 4 — AI Task Brief Generator**

**Goal: Help users delegate work intelligently.**

This is my favorite new addition from today's brainstorming.

Possible commands:

```bash
devkit brief
devkit brief --issue
devkit brief --refactor
devkit brief --bug
devkit brief --feature
```

The generated Markdown brief could contain:

1. Project context.
2. Relevant files and dependencies.
3. The actual objective.
4. Existing behavior to preserve.
5. Implementation constraints.
6. Suggested implementation steps.
7. Verification commands.
8. Expected reporting format.

The developer can take that document to Claude, ChatGPT, Codex, or another AI assistant.

No API key. No subscription. No provider lock-in.

**Milestone:** Better AI-assisted work without making AI mandatory.

## **Phase 5 — Guided Remediation**

**Goal: Help developers safely implement improvements.**

Eventually:

- Review proposed changes.
- Show diffs before applying.
- Preserve uncommitted work.
- Apply small approved changes.
- Run configured verification.
- Explain failures and remaining risks.

This phase comes after we have reliable project understanding.

We shouldn't automate changes before we understand what we're changing.

## **Phase 6 — Handbook and Community**

**Goal: Make DevKit approachable beyond the CLI.**

Expand the Markdown handbook with practical tutorials:

- Your first project configuration.
- Understanding TypeScript errors.
- Working with local data instead of prematurely adding a database.
- Markdown and MDX for content-driven websites.
- Understanding reusable utilities.
- Refactoring without creating more problems.
- Working with AI-generated code responsibly.
- Git fundamentals without assuming prior experience.

Later, GitHub Actions can validate documentation and publish a static handbook website.

Markdown remains the source of truth.

## **Our priorities**

I wouldn't implement everything immediately. Here's the order I'd commit to:

| Priority | Work                           | Status              |
| -------- | ------------------------------ | ------------------- |
| 1        | Review PR #4                   | Awaiting you        |
| 2        | Implement `devkit init`        | Next implementation |
| 3        | Complete Git workflow commands | Planned             |
| 4        | Read-only project inventory    | Planned             |
| 5        | Technical Debt Assistant       | Planned             |
| 6        | AI Task Brief Generator        | Planned             |
| 7        | Guided Remediation             | Future              |
| 8        | Handbook website automation    | Later               |

One adjustment: we can bring the Task Brief Generator forward if we discover a simple, useful implementation that doesn't require the full resolver. It shouldn't be blocked by an ambitious analysis engine.

## **Five principles that govern every phase**

1. **Local-first:** Core functionality works without paid services.
2. **AI-optional:** AI can assist, but isn't required.
3. **Beginner-friendly:** Explain instead of scolding.
4. **Safe by default:** Inspect before changing.
5. **Independence:** Teach people to understand their projects, not become dependent on another tool.
