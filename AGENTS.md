# Notes for coding agents

Read [hackathon-overview.md](hackathon-overview.md), [hackathon-rules.md](hackathon-rules.md), and [using-sponsor-tools.md](using-sponsor-tools.md), then the chosen app README in `apps/channel`, `apps/web`, or `apps/mobile`. Build the team's own workflow; the incident app is infrastructure reference code.

CopilotKit powers the Slack and web templates. The mobile starting point in `apps/mobile` has its own install and environment; follow its README for setup and checks.

Read `.agents/skills/build-channels-agent/SKILL.md` before touching anything in
`apps/channel/`. It carries the verified API surface; the most common
failure mode in this codebase is inventing a plausible-looking Channels API.

Hard-won rules that are easy to get wrong here:

- **`@ag-ui/client` must stay deduped.** The root `package.json` pins it via
  `overrides` to the exact version `@copilotkit/runtime` declares. Two copies
  produce two `AbstractAgent` types and every `createChannel({ agent })` fails
  on a private `_debug` property. If you bump `@copilotkit/runtime`, re-check
  `npm ls @ag-ui/client` and update the override.
- **`@copilotkit/channels` and `@copilotkit/runtime` are a tested pair.** Bump
  together, keep them exact.
- **Files containing JSX must be `.tsx`**, and the tsconfig must set
  `jsxImportSource: "@copilotkit/channels"`. This is not React.
- **`maxSteps` defaults to 1** on `BuiltInAgent`. Any agent with tools needs more,
  or it calls one tool and stops before seeing the result.
- **Do not add `identifyUser` to `CopilotRuntime`.** It belongs on
  `createChannel`, and must be absent on a Channels-only runtime.
- **Handlers return `void`.** `thread.post()` returns a `MessageRef`, so a
  concise arrow body fails under `strict`. Use a block body and `await`.
- **Never invent a component or prop.** The vocabulary is fixed — see
  `references/ui-components.md` in the skill.
- Run `npm run typecheck` before claiming anything works.

## Writing and GitHub documentation

Apply these rules to all Korean and English explanations, research, technical documentation, reports, and project pages.

- Lead with the conclusion or recommended action. Use short, direct sentences, active voice, familiar words, and consistent terms. Define necessary technical terms. Keep one main idea per sentence.
- Separate facts, assumptions, uncertainties, and recommendations. Explain cause and effect. Use clear steps, tables, or diagrams when they help. Remove repetition and filler without dropping important qualifications.
- For public founder communication, use CLAIM → PROOF → DIFFERENTIATION → ACTION. Keep claims within verified evidence.
- Start substantial README files with a concise project description, the main action (install, try, use, contribute, or browse), and useful problem-oriented navigation. Add short descriptions when helpful. Verify anchors.
- Add generous vertical space between major sections and independent content blocks. Use GitHub-compatible Markdown and `<br />` where needed. Keep bullets and checklists compact; do not add decorative blank lines between items.
- Separate explanations, tables, diagrams, and code. Avoid dense text, redundant headings, oversized tables, and excessive badges. Put essentials first and advanced details later or in collapsible sections. Preserve evidence, limitations, attribution, licenses, safety warnings, and working commands.
- Before publication, review current project rules and scope. Verify factual claims, links, anchors, image references, and commands against project evidence. Check actual GitHub-rendered desktop and mobile views when possible. State unverified checks explicitly.
- Keep documentation-only changes small. Follow normal review, release, and security gates. Preserve project identity and record verification results separately from source review. Do not expand claims or publish private context.
