# Awesome AGENTS.md [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of instruction files for AI coding agents: AGENTS.md, CLAUDE.md, Cursor rules, Copilot instructions and more, with real examples from public repos.

Examples link to files in real projects, grouped by stack.

## Contents

- [Specs and Official Docs](#specs-and-official-docs)
- [Real-World Examples](#real-world-examples)
- [Templates and Generators](#templates-and-generators)
- [Tools](#tools)
- [Guides and Articles](#guides-and-articles)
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

## Real-World Examples

Instruction files committed to public repositories. Each link points to the file on the default branch.

### C and C++

- [ClickHouse](https://github.com/ClickHouse/ClickHouse/blob/master/AGENTS.md) - `AGENTS.md` centered on fetching and reading CI reports and failed tests for a PR.
- [Electron](https://github.com/electron/electron/blob/main/CLAUDE.md) - `CLAUDE.md` with build tools setup, directory layout, and the patch-based development workflow.
- [Envoy](https://github.com/envoyproxy/envoy/blob/main/AGENTS.md) - `AGENTS.md` covering Docker-based builds, CI, and Bazel BUILD file conventions.
- [workerd](https://github.com/cloudflare/workerd/blob/main/AGENTS.md) - `AGENTS.md` for the Cloudflare Workers runtime with build commands, architecture, and listed anti-patterns.

### C# and .NET

- [ASP.NET Core](https://github.com/dotnet/aspnetcore/blob/main/.github/copilot-instructions.md) - Copilot instructions on task scope, public API changes, assembly boundaries, and running tests.
- [Entity Framework Core](https://github.com/dotnet/efcore/blob/main/.github/copilot-instructions.md) - Copilot instructions for code style, dependency management, and test conventions.
- [.NET MAUI](https://github.com/dotnet/maui/blob/main/.github/copilot-instructions.md) - Copilot instructions with environment setup, project structure, and code review guidance.
- [.NET Runtime](https://github.com/dotnet/runtime/blob/main/.github/copilot-instructions.md) - Copilot instructions on pull requests, AI-generated content disclosure, and building and testing.
- [Roslyn](https://github.com/dotnet/roslyn/blob/main/AGENTS.md) - `AGENTS.md` for the .NET compiler platform with a map of where things live and an orientation protocol.

### Dart and Flutter

- [Flutter Packages](https://github.com/flutter/packages/blob/main/AGENTS.md) - `AGENTS.md` with environment setup, repository tooling, and contribution principles.

### Elixir

- [Elixir](https://github.com/elixir-lang/elixir/blob/main/AGENTS.md) - `AGENTS.md` covering pull requests, building docs, licensing, and the project rules for AI tools.

### Go

- [Argo CD](https://github.com/argoproj/argo-cd/blob/master/AGENTS.md) - `AGENTS.md` with a PR authorization policy, required local checks, and code rules.
- [Caddy](https://github.com/caddyserver/caddy/blob/master/AGENTS.md) - `AGENTS.md` with code style, architecture notes, and quality gates that match CI.
- [CockroachDB](https://github.com/cockroachdb/cockroach/blob/master/CLAUDE.md) - `CLAUDE.md` with Bazel-based build and test commands and coding guidelines.
- [containerd](https://github.com/containerd/containerd/blob/main/AGENTS.md) - `AGENTS.md` on preparing changes, validation, subsystem context, and reporting security findings.
- [Crush](https://github.com/charmbracelet/crush/blob/main/AGENTS.md) - `AGENTS.md` with architecture, build and test commands, and testing with mock providers.
- [Gitea](https://github.com/go-gitea/gitea/blob/main/AGENTS.md) - Short bullet-list `AGENTS.md` on verification, commit trailers, comments, and locale files.
- [GitHub CLI](https://github.com/cli/cli/blob/trunk/AGENTS.md) - `AGENTS.md` listing invariants, files to read before changing code, and local validation steps.
- [GitHub MCP Server](https://github.com/github/github-mcp-server/blob/main/.github/copilot-instructions.md) - Copilot instructions with build, validation, and test steps.
- [Hugo](https://github.com/gohugoio/hugo/blob/master/AGENTS.md) - Short `AGENTS.md` on brevity, naming, avoiding global state, and integration-style tests.
- [k6](https://github.com/grafana/k6/blob/master/AGENTS.md) - `AGENTS.md` with the project overview and common build, test, and lint commands.
- [Kubernetes](https://github.com/kubernetes/kubernetes/blob/master/AGENTS.md) - `AGENTS.md` with communication preferences, constraints, commands, and style.
- [lazygit](https://github.com/jesseduffield/lazygit/blob/master/AGENTS.md) - `AGENTS.md` on commit structure, `fixup!` iteration, and surfacing decisions mid-implementation.
- [Prometheus](https://github.com/prometheus/prometheus/blob/main/AGENTS.md) - `AGENTS.md` covering PR titles, commits, release notes, tests, and performance work.
- [Temporal](https://github.com/temporalio/temporal/blob/main/AGENTS.md) - `AGENTS.md` with core mandates, project structure, commands, and error handling.
- [TiDB](https://github.com/pingcap/tidb/blob/master/AGENTS.md) - `AGENTS.md` with non-negotiables, a decision matrix, a pre-flight checklist, and a repository map.
- [Traefik](https://github.com/traefik/traefik/blob/master/AGENTS.md) - `AGENTS.md` with core vocabulary, where things live, and testing conventions.

### Java, Kotlin, and Scala

- [Apache Flink](https://github.com/apache/flink/blob/master/AGENTS.md) - `AGENTS.md` with architecture boundaries, common change patterns, and testing standards.
- [Apache Kafka](https://github.com/apache/kafka/blob/trunk/AGENTS.md) - `AGENTS.md` with repository layout and Gradle build commands.
- [Apache Spark](https://github.com/apache/spark/blob/master/AGENTS.md) - `AGENTS.md` with pre-flight checks, Scala and Python test base classes, and CI failure investigation.
- [Elasticsearch](https://github.com/elastic/elasticsearch/blob/main/AGENTS.md) - `AGENTS.md` with a toolchain snapshot, build and verification tasks, and a testing cheatsheet.
- [IntelliJ IDEA Community](https://github.com/JetBrains/intellij-community/blob/master/AGENTS.md) - `AGENTS.md` with project invariants, module-specific rules, and mandatory rules.
- [Now in Android](https://github.com/android/nowinandroid/blob/main/AGENTS.md) - `AGENTS.md` describing the app architecture, modules, and build and test commands.
- [Quarkus](https://github.com/quarkusio/quarkus/blob/main/AGENTS.md) - `AGENTS.md` with coding conventions, classloading rules, and build commands.

### JavaScript and TypeScript

- [Angular](https://github.com/angular/angular/blob/main/AGENTS.md) - `AGENTS.md` with environment, key docs, testing, and pull request notes.
- [Astro](https://github.com/withastro/astro/blob/main/AGENTS.md) - `AGENTS.md` with working principles, a style guide, and monorepo structure.
- [Bluesky Social App](https://github.com/bluesky-social/social-app/blob/main/AGENTS.md) - `AGENTS.md` for a React Native app with pnpm scripts, testing, and internationalization rules.
- [Cloudflare Agents](https://github.com/cloudflare/agents/blob/main/AGENTS.md) - `AGENTS.md` that also documents its nested `AGENTS.md` files per package.
- [Gemini CLI](https://github.com/google-gemini/gemini-cli/blob/main/GEMINI.md) - `GEMINI.md` with project overview, build, testing, and documentation conventions.
- [Grafana](https://github.com/grafana/grafana/blob/main/AGENTS.md) - `AGENTS.md` with principles, comment rules, human review gates, and backend and frontend commands.
- [Kibana](https://github.com/elastic/kibana/blob/main/AGENTS.md) - `AGENTS.md` with setup, testing, code style, i18n, and CI notes.
- [n8n](https://github.com/n8n-io/n8n/blob/master/AGENTS.md) - `AGENTS.md` with architecture overview, commands, technology stack, and development patterns.
- [Next.js](https://github.com/vercel/next.js/blob/canary/AGENTS.md) - `AGENTS.md` with codebase structure, build commands, and fast local development steps.
- [OpenCode](https://github.com/anomalyco/opencode/blob/dev/AGENTS.md) - `AGENTS.md` with branch names, commit and PR titles, style guide, and type checking.
- [Payload](https://github.com/payloadcms/payload/blob/main/CLAUDE.md) - `CLAUDE.md` with project structure, build commands, testing, and i18n.
- [Playwright](https://github.com/microsoft/playwright/blob/main/CLAUDE.md) - `CLAUDE.md` covering build, lint, tests, the DEPS system, and commit conventions.
- [pnpm](https://github.com/pnpm/pnpm/blob/main/AGENTS.md) - `AGENTS.md` with project philosophy, version policy, repository structure, and testing.
- [Prisma ORM](https://github.com/prisma/orm/blob/main/AGENTS.md) - `AGENTS.md` with golden rules, typesafety rules, and pointers to skills and rules.
- [React Router](https://github.com/remix-run/react-router/blob/main/AGENTS.md) - `AGENTS.md` with commands, modes, architecture, and future flags.
- [Sentry JavaScript SDK](https://github.com/getsentry/sentry-javascript/blob/develop/AGENTS.md) - `AGENTS.md` with package manager, git workflow, and pre-PR checks.
- [Storybook](https://github.com/storybookjs/storybook/blob/next/AGENTS.md) - `AGENTS.md` with sandbox notes, PR requirements, and testing expectations.
- [Supabase](https://github.com/supabase/supabase/blob/master/AGENTS.md) - `AGENTS.md` for the monorepo with structure, common commands, CI, and conventions.
- [tldraw](https://github.com/tldraw/tldraw/blob/main/AGENTS.md) - `AGENTS.md` with core rules, a validation workflow, and architecture notes.
- [Twenty](https://github.com/twentyhq/twenty/blob/main/CLAUDE.md) - `CLAUDE.md` with house rules, commands, and gotchas.
- [TypeScript](https://github.com/microsoft/TypeScript/blob/main/.github/copilot-instructions.md) - Copilot instructions on compiler tests, fixes, and a PR checklist.
- [Vercel AI SDK](https://github.com/vercel/ai/blob/main/AGENTS.md) - `AGENTS.md` with repository structure, core APIs, import patterns, and coding standards.
- [Vitest](https://github.com/vitest-dev/vitest/blob/main/AGENTS.md) - `AGENTS.md` with setup, correct and incorrect test filter usage, and project structure.
- [VS Code](https://github.com/microsoft/vscode/blob/main/.github/copilot-instructions.md) - Copilot instructions on validating TypeScript changes, coding guidelines, and recorded learnings.
- [WordPress Gutenberg](https://github.com/WordPress/gutenberg/blob/trunk/AGENTS.md) - `AGENTS.md` with dev environment tips, progressive discovery, and code quality rules.

### PHP

- [Appwrite](https://github.com/appwrite/appwrite/blob/main/AGENTS.md) - `AGENTS.md` with stack, layout, libraries, modules, and the HTTP action lifecycle.
- [Nextcloud Server](https://github.com/nextcloud/server/blob/master/AGENTS.md) - `AGENTS.md` with the contribution policy and repository-specific requirements.

### Python

- [Apache Airflow](https://github.com/apache/airflow/blob/main/AGENTS.md) - `AGENTS.md` with environment setup, architecture boundaries, and the security model.
- [Gradio](https://github.com/gradio-app/gradio/blob/main/AGENTS.md) - `AGENTS.md` with repository structure, PR rules, and an agentic contribution policy.
- [Home Assistant](https://github.com/home-assistant/core/blob/dev/AGENTS.md) - `AGENTS.md` shared by Copilot and Claude Code with commit, testing, and AI policy sections.
- [LangChain](https://github.com/langchain-ai/langchain/blob/master/AGENTS.md) - `AGENTS.md` with monorepo architecture and test and lint commands.
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk/blob/main/AGENTS.md) - `AGENTS.md` with branching model, package management, and type checking.
- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python/blob/main/AGENTS.md) - Long `AGENTS.md` with mandatory rules, code review rules, and an operation guide.
- [pandas](https://github.com/pandas-dev/pandas/blob/main/AGENTS.md) - `AGENTS.md` with persona, decision heuristics, and type hint and docstring guidance.
- [PostHog](https://github.com/PostHog/posthog/blob/master/AGENTS.md) - `AGENTS.md` with codebase structure, commands, security, and architecture guidelines.
- [Pydantic AI](https://github.com/pydantic/pydantic-ai/blob/main/AGENTS.md) - `AGENTS.md` on gathering context, readiness checks, and contribution requirements.
- [PyTorch](https://github.com/pytorch/pytorch/blob/main/CLAUDE.md) - `CLAUDE.md` with an AI policy, build, testing, and type stub notes.
- [Saleor](https://github.com/saleor/saleor/blob/main/CLAUDE.md) - `CLAUDE.md` with deployment model, multi-tenancy rules, and GraphQL conventions.
- [Sentry](https://github.com/getsentry/sentry/blob/master/AGENTS.md) - `AGENTS.md` with command execution guidance and feature flag notes.
- [Streamlit](https://github.com/streamlit/streamlit/blob/develop/AGENTS.md) - `AGENTS.md` with tech stack, folder structure, shell policy, and testing strategy.
- [Transformers](https://github.com/huggingface/transformers/blob/main/AGENTS.md) - `AGENTS.md` on commands, pre-PR checks, and the copy and modular model system.
- [vLLM](https://github.com/vllm-project/vllm/blob/main/AGENTS.md) - `AGENTS.md` with a contribution policy and a `uv`-based development workflow.
- [Zulip](https://github.com/zulip/zulip/blob/main/AGENTS.md) - `AGENTS.md` on philosophy, workflow, and commit discipline for AI contributions.

### Ruby

- [Discourse](https://github.com/discourse/discourse/blob/main/AGENTS.md) - `AGENTS.md` with development rules, testing, linting, and site settings.
- [Ruby on Rails](https://github.com/rails/rails/blob/main/AGENTS.md) - `AGENTS.md` with architecture overview, testing commands, and code conventions.

### Rust

- [Biome](https://github.com/biomejs/biome/blob/main/AGENTS.md) - `AGENTS.md` with an implementation gate, final review, and rules for user-facing changes.
- [Bun](https://github.com/oven-sh/bun/blob/main/CLAUDE.md) - `CLAUDE.md` on building, testing, code architecture, and what reviewers catch.
- [Codex](https://github.com/openai/codex/blob/main/AGENTS.md) - `AGENTS.md` for the Codex CLI with crate conventions, code review rules, and TUI style rules.
- [Deno](https://github.com/denoland/deno/blob/main/CLAUDE.md) - `CLAUDE.md` with git workflow, high-level overview, and quick start.
- [GitButler](https://github.com/gitbutlerapp/gitbutler/blob/master/AGENTS.md) - `AGENTS.md` with a repo map, working style, and scoped instructions.
- [goose](https://github.com/aaif-goose/goose/blob/main/AGENTS.md) - `AGENTS.md` with contribution workflow, setup, commands, and structure.
- [Nushell](https://github.com/nushell/nushell/blob/main/AGENTS.md) - `AGENTS.md` with testing, code style, and issue and PR guidelines.
- [Ruff](https://github.com/astral-sh/ruff/blob/main/AGENTS.md) - `AGENTS.md` with code review rules, writing guidance, and test commands.
- [rust-analyzer](https://github.com/rust-lang/rust-analyzer/blob/master/AGENTS.md) - `AGENTS.md` with AI policy, change workflow, key invariants, and generated code rules.
- [uv](https://github.com/astral-sh/uv/blob/main/AGENTS.md) - Rule list using ALWAYS, PREFER, and AVOID for tests, error handling, and builds.
- [Warp](https://github.com/warpdotdev/warp/blob/master/AGENTS.md) - `AGENTS.md` with development commands and architecture overview.
- [Zed](https://github.com/zed-industries/zed/blob/main/.rules) - `.rules` file with Rust coding guidelines and GPUI concepts.

### Zig

- [Ghostty](https://github.com/ghostty-org/ghostty/blob/main/AGENTS.md) - `AGENTS.md` with commands, directory structure, and issue and PR guidelines.

### Rules Directories

- [Cline](https://github.com/cline/cline/tree/main/.clinerules) - `.clinerules/` directory split by topic, such as network, storage, and protobuf development.
- [Temporal](https://github.com/temporalio/temporal/tree/main/.cursor/rules) - `.cursor/rules/` with a review rule in `.mdc` format.
- [tRPC](https://github.com/trpc/trpc/tree/main/.cursor/rules) - `.cursor/rules/` with separate `.mdc` files for coding guidelines, pnpm, and test patterns.

### Contribution Policies for Agents

- [CPython](https://github.com/python/cpython/blob/main/AGENTS.md) - `AGENTS.md` that points agents to the CPython AI tools policy before any change.
- [Node.js](https://github.com/nodejs/node/blob/main/AGENTS.md) - `AGENTS.md` listing allowed contributions, prohibited activities, and violations.
- [Nuxt](https://github.com/nuxt/nuxt/blob/main/AGENTS.md) - `AGENTS.md` that forbids AI-authored issues, comments, and PR descriptions and requires disclosure.
- [OpenTofu](https://github.com/opentofu/opentofu/blob/main/AGENTS.md) - `AGENTS.md` stating that the project does not accept LLM-generated contributions.
- [Windows Terminal](https://github.com/microsoft/terminal/blob/main/AGENTS.md) - `AGENTS.md` with an AI usage policy and instructions for agents.

## Templates and Generators

### Collections

- [agent-style](https://github.com/yzhao062/agent-style) - Set of 21 writing rules packaged for Claude Code, Codex, Copilot, Cursor, and Aider.
- [ai-prompts](https://github.com/instructa/ai-prompts) - Prompts and rule files for Cursor, Cline, Windsurf, and GitHub Copilot.
- [Aider conventions](https://github.com/Aider-AI/conventions) - Community convention files for use with Aider.
- [awesome-claude-md](https://github.com/josix/awesome-claude-md) - Collection of `CLAUDE.md` files from public projects with analyses and templates.
- [awesome-copilot](https://github.com/github/awesome-copilot) - Community instructions, agents, and skills for GitHub Copilot, including a folder of `.instructions.md` files.
- [awesome-cursor-rules-mdc](https://github.com/sanjeed5/awesome-cursor-rules-mdc) - Cursor rules in the `.mdc` format, organized by library and framework.
- [awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) - Large collection of `.cursorrules` files grouped by framework and language.
- [awesome-windsurfrules](https://github.com/SchneiderSam/awesome-windsurfrules) - Collection of `global_rules.md` and `.windsurfrules` files.
- [devin.cursorrules](https://github.com/grapeot/devin.cursorrules) - Rules and helper scripts that add planning and self-evolving notes to Cursor and Windsurf.
- [GitHub Docs: Custom instructions examples](https://docs.github.com/en/copilot/tutorials/customization-library/custom-instructions) - Example Copilot instruction files for common languages and tasks.
- [junie-guidelines](https://github.com/JetBrains/junie-guidelines) - Guideline files for JetBrains Junie, organized by technology.
- [my-claude-code-setup](https://github.com/centminmod/my-claude-code-setup) - Starter `CLAUDE.md` templates plus a memory bank layout for Claude Code.

### Generators

- [agentrc](https://github.com/microsoft/agentrc) - Analyzes a codebase and generates agent instruction files from the code.
- [agentseed](https://github.com/avinshe/agentseed) - CLI that writes an `AGENTS.md` from detected languages, frameworks, and commands without an API key.
- [GenerateAgents.md](https://github.com/originalankur/GenerateAgents.md) - Generates `AGENTS.md` files for local or GitHub repositories using DSPy.

## Tools

### Sync and Conversion

- [ai-rules](https://github.com/block/ai-rules) - Manages rules, commands, and skills across multiple coding agents from one place.
- [ai-rulez](https://github.com/Goldziher/ai-rulez) - Generates native config files for Claude, Cursor, Copilot, Windsurf, Gemini, Codex, and other tools from one source.
- [APM](https://github.com/microsoft/apm) - Agent package manager that installs instructions, skills, and prompts and compiles them into per-tool files such as `.github/copilot-instructions.md`.
- [dotagent](https://github.com/johnlindquist/dotagent) - Parses and converts between agent configuration formats.
- [rulebook-ai](https://github.com/botingw/rulebook-ai) - Manages rule templates for Copilot, Cursor, Roo Code, Cline, Windsurf, Claude Code, Gemini CLI, and others.
- [Ruler](https://github.com/intellectronica/ruler) - Keeps rules in one `.ruler/` directory and writes them to each agent's expected file.
- [rulesync](https://github.com/dyoshikawa/rulesync) - CLI that generates rule and config files for many coding agents from shared sources.
- [vibe-rules](https://github.com/FutureExcited/vibe-rules) - Saves, loads, and distributes rules across editors and packages.

### Linters

- [agnix](https://github.com/agent-sh/agnix) - Linter and language server that validates `CLAUDE.md`, `AGENTS.md`, `SKILL.md`, hooks, and MCP config, with autofixes.
- [cclint](https://github.com/carlrannaberg/cclint) - Linter for Claude Code project files, including `CLAUDE.md` and `AGENTS.md`.

## Guides and Articles

### Official

- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) - Anthropic guidance on writing and tuning `CLAUDE.md` alongside other Claude Code workflows.
- [Copilot coding agent now supports AGENTS.md](https://github.blog/changelog/2025-08-28-copilot-coding-agent-now-supports-agents-md-custom-instructions/) - GitHub changelog entry on `AGENTS.md` support in the Copilot coding agent.
- [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) - Anthropic engineering post on what to put in an agent's context and why.
- [Globs in AGENTS.md](https://ampcode.com/news/globs-in-AGENTS.md) - Amp post on including other files from `AGENTS.md` only when matching files are read.
- [How to write a great agents.md](https://github.blog/ai-and-ml/github-copilot/how-to-write-a-great-agents-md-lessons-from-over-2500-repositories/) - GitHub analysis of over 2,500 repositories and the patterns that worked.
- [Using CLAUDE.md files](https://claude.com/blog/using-claude-md-files) - Anthropic post on structuring `CLAUDE.md` for a codebase.
- [Using custom instructions for Copilot code review](https://docs.github.com/en/copilot/tutorials/use-custom-instructions) - GitHub tutorial on writing instructions that shape Copilot code review.

### Community

- [A Complete Guide to AGENTS.md](https://www.aihero.dev/a-complete-guide-to-agents-md) - Guide on keeping `AGENTS.md` focused and using progressive disclosure.
- [AGENTS.md vs CLAUDE.md](https://rigfit-harness.vercel.app/agents-md-vs-claude-md/) - Which instruction file Claude Code, Codex, OpenCode, goose, Aider and Gemini CLI read, in what order, and how to keep one source of truth, with links to each tool's docs.
- [Context Engineering for Coding Agents](https://martinfowler.com/articles/exploring-gen-ai/context-engineering-coding-agents.html) - Overview on martinfowler.com of the context options coding agents offer, including rules files.
- [Improve your AI code output with AGENTS.md](https://www.builder.io/blog/agents-md) - Builder.io article with tips on dos and don'ts, file-scoped commands, and examples.
- [Writing a good CLAUDE.md](https://www.humanlayer.dev/blog/writing-a-good-claude-md) - HumanLayer post on keeping `CLAUDE.md` short, universal, and pointer-based.

### Research

- [Agent READMEs: An Empirical Study of Context Files for Agentic Coding](https://arxiv.org/abs/2511.12884) - Study of 2,303 agent context files from 1,925 repositories covering structure, maintenance, and content.
- [Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?](https://arxiv.org/abs/2602.11988) - Benchmark study measuring whether context files improve agent task success.
- [On the Impact of AGENTS.md Files on the Efficiency of AI Coding Agents](https://arxiv.org/abs/2601.20404) - Study of how `AGENTS.md` files affect agent runtime and token use.
- [On the Use of Agentic Coding Manifests: An Empirical Study of Claude Code](https://arxiv.org/abs/2509.14744) - Analysis of 253 `CLAUDE.md` files from 242 repositories and their common structure and content.

## Contributing

Contributions are welcome. Open a pull request with a link to the source for any change.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

---

Maintained by [Ali Hesari](https://alihesari.com). Follow on [GitHub](https://github.com/alihesari) and [X](https://x.com/alihesari) for updates.
