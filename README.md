# Awesome AGENTS.md [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of instruction files for AI coding agents: AGENTS.md, CLAUDE.md, Cursor rules, Copilot instructions and more, with real examples from public repos.

Examples link to files in real projects, grouped by stack.

## Contents

- [Specs and Official Docs](#specs-and-official-docs)
<!-- toc-end -->

## Specs and Official Docs

### Specifications

- [AGENTS.md](https://agents.md/) - Home of the open AGENTS.md format, with the file layout, examples, and a list of tools that read it.
- [agentsmd/agents.md](https://github.com/agentsmd/agents.md) - Source repository for the AGENTS.md site and format.
- [Agentic AI Foundation](https://aaif.io/) - Linux Foundation project that stewards AGENTS.md alongside other agent standards.
- [Linux Foundation: Formation of the Agentic AI Foundation](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation) - Announcement that moved AGENTS.md under neutral governance.

### Tool Documentation

- [Aider: Specifying coding conventions](https://aider.chat/docs/usage/conventions.html) - How to load a `CONVENTIONS.md` file into Aider with `--read` or `.aider.conf.yml`.
- [Amazon Q Developer: Project rules](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/context-project-rules.html) - Markdown rules in `.amazonq/rules/` that Amazon Q chat applies to a project.
- [Amp: AGENTS.md](https://ampcode.com/agent.md) - How Amp reads root and nested `AGENTS.md` files, including glob-scoped `@` mentions.
- [Augment: Rules and Guidelines](https://docs.augmentcode.com/setup-augment/guidelines) - Workspace rules in `.augment/rules/` and user guidelines for Augment Agent and Chat.
- [Claude Code: How Claude remembers your project](https://code.claude.com/docs/en/memory) - `CLAUDE.md` locations, load order, `@` imports, and `.claude/rules/`.
- [Cline: Rules](https://docs.cline.bot/customization/cline-rules) - The `.clinerules/` directory, global rules, and toggling individual rule files.
- [Codex: Custom instructions with AGENTS.md](https://developers.openai.com/codex/guides/agents-md) - Codex discovery order for global and nested `AGENTS.md`, `AGENTS.override.md`, and size limits.
- [Continue: Rules](https://docs.continue.dev/customize/deep-dives/rules) - Rule files in `.continue/rules/` with frontmatter for globs and activation.
- [Cursor: Rules](https://cursor.com/docs/rules) - Project rules in `.cursor/rules/*.mdc`, activation types, user rules, and `AGENTS.md` support.
- [Devin: AGENTS.md](https://docs.devin.ai/onboard-devin/agents-md) - How Devin picks up `AGENTS.md` files in a repository.
- [Devin Desktop (formerly Windsurf): Memories and Rules](https://docs.devin.ai/desktop/cascade/memories) - Global rules, `.devin/rules/`, the legacy `.windsurf/rules/` and `.windsurfrules` locations, and directory-scoped `AGENTS.md`.
- [Factory: AGENTS.md](https://docs.factory.ai/harness/agents-md) - How Factory Droids locate and apply `AGENTS.md` files.
- [Gemini CLI: Provide context with GEMINI.md files](https://geminicli.com/docs/cli/gemini-md/) - Hierarchical `GEMINI.md` loading, imports, and the `contextFileName` setting for using `AGENTS.md` instead.
- [GitHub Copilot: Adding repository custom instructions](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions) - `.github/copilot-instructions.md`, path-specific `.instructions.md` files, and agent instruction files.
- [GitHub Copilot: About customizing responses](https://docs.github.com/en/copilot/concepts/prompting/response-customization) - Overview of personal, repository, and organization instructions and their precedence.
- [Goose: Providing hints](https://goose-docs.ai/docs/guides/context-engineering/using-goosehints/) - Global and project `.goosehints` files and support for other context file names.
- [Google Antigravity: Rules and Workflows](https://antigravity.google/docs/rules-workflows) - Workspace rules in `.agents/rules/` and global rules in `~/.gemini/GEMINI.md`.
- [Jules](https://jules.google/docs/) - Jules documentation, including how it reads `AGENTS.md` from the repository.
- [Junie: Guidelines and memory](https://junie.jetbrains.com/docs/guidelines-and-memory.html) - `AGENTS.md`, `.junie/rules/`, and the legacy `.junie/guidelines.md` format for JetBrains Junie.
- [Kilo Code: Custom Rules](https://kilo.ai/docs/customize/custom-rules) - Project and global rule files for Kilo Code, including mode-specific rules.
- [Kiro: Steering](https://kiro.dev/docs/steering/) - Steering files in `.kiro/steering/` with inclusion modes and `AGENTS.md` support.
- [OpenCode: Rules](https://opencode.ai/docs/rules/) - `AGENTS.md` handling in OpenCode, the `/init` command, and `CLAUDE.md` fallback.
- [Roo Code: Custom Instructions](https://roocodeinc.github.io/Roo-Code/features/custom-instructions/) - Workspace rules in `.roo/rules/`, mode-specific rules, and `AGENTS.md` loading.
- [Tabnine: Agent Guidelines](https://docs.tabnine.com/main/getting-started/tabnine-agent/guidelines) - Guideline files that steer the Tabnine agent.
- [TRAE: Rules](https://docs.trae.ai/ide/rules) - User and project rules for the TRAE IDE.
- [VS Code: Use custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions) - How VS Code applies `copilot-instructions.md`, `*.instructions.md`, and `AGENTS.md` to chat and agent mode.
- [Warp: Rules for agents](https://docs.warp.dev/agents/capabilities/rules/) - Global and project rules in Warp, including `AGENTS.md` and `WARP.md`.
- [Zed: Agent Instructions](https://zed.dev/docs/ai/instructions) - Which instruction files Zed reads (`.rules`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, and others) and in what order.

## Contributing

Contributions are welcome. Open a pull request with a link to the source for any change.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

---

Maintained by [Ali Hesari](https://alihesari.com). Follow on [GitHub](https://github.com/alihesari) and [X](https://x.com/alihesari) for updates.
