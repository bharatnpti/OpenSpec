# IDE and AI Tool Integration Guide

This guide explains *how* OpenSpec integrates with your favorite editors and AI coding assistants like Cursor, VS Code, and Windsurf.

## The Core Concept: File-Based Integration

Unlike traditional developer tools that require installing heavy extensions or plugins directly into your IDE, **OpenSpec uses a "file-based integration" approach.**

Almost all modern AI coding assistants (Cursor, GitHub Copilot, Windsurf, Cline, etc.) have built-in mechanisms to read custom instructions, prompts, or rules from the repository's file system. OpenSpec leverages these native capabilities.

When you run `openspec init` in your project, the OpenSpec CLI generates a set of highly optimized Markdown files containing instructions (Skills) and slash commands. The AI assistant in your IDE automatically discovers these files and makes them available to you in your AI chat.

### The Two Components of Integration

For most supported tools, OpenSpec generates two types of files:

1.  **Skills**: Markdown files that teach the AI *how* to execute OpenSpec workflows (e.g., how to read the dependency graph, how to write a proposal, how to format delta specs).
2.  **Commands**: Tool-specific prompt files that surface as slash commands (e.g., `/opsx:propose`, `/opsx:apply`) in your AI chat interface.

## How it Integrates with Cursor

Cursor has native support for project-level rules and commands. When you configure OpenSpec for Cursor (`openspec init --tools cursor`), it generates files specifically tailored for Cursor's engine.

### What gets generated:

1.  **Cursor Commands (`.cursor/commands/opsx-*.md`)**:
    OpenSpec creates files like `.cursor/commands/opsx-propose.md`. These files use a specific YAML frontmatter format that Cursor reads:
    ```markdown
    ---
    name: /opsx-propose
    id: opsx-propose
    category: OpenSpec
    description: Propose a new change and scaffold artifacts
    ---
    [Command Instructions...]
    ```
    Cursor automatically parses this directory and exposes `/opsx-propose` directly in your Cmd+K or Chat UI.

2.  **Cursor Skills (`.cursor/skills/openspec-*/SKILL.md`)**:
    These files contain the heavy lifting—the detailed state machine, rules for handling JSON responses from the OpenSpec CLI, and exact formatting instructions for your artifacts. The commands trigger these skills.

## How it Integrates with VS Code

VS Code itself does not have a single built-in AI. Instead, developers use AI extensions within VS Code (e.g., GitHub Copilot Chat, Cline, RooCode, CodeBuddy).

OpenSpec integrates with VS Code by targeting the specific AI extension you use.

### GitHub Copilot (VS Code)
If you use GitHub Copilot Chat in VS Code (`openspec init --tools github-copilot`), OpenSpec generates:
*   `.github/prompts/opsx-*.prompt.md`
VS Code's Copilot Chat extension natively reads the `.github/prompts/` directory. It registers these markdown files as custom slash commands, making `/opsx-propose` available in your Copilot chat panel.

### Cline / RooCode (VS Code)
If you use autonomous agent extensions like Cline or RooCode:
*   **Cline**: Generates `.clinerules/workflows/opsx-*.md` and `.cline/skills/`.
*   **RooCode**: Generates `.roo/commands/opsx-*.md` and `.roo/skills/`.
These extensions monitor these directories for custom workflow instructions. When you ask Cline or Roo to "run the propose workflow", it reads these specific instruction files to know exactly how to interact with the OpenSpec project structure.

## How it Integrates with Windsurf

Windsurf (by Codeium) supports custom rules and workflows. When configured for Windsurf (`openspec init --tools windsurf`), OpenSpec generates:

*   `.windsurf/workflows/opsx-*.md`
*   `.windsurf/skills/`

Windsurf's AI reads these files and adds the commands to its internal context, allowing you to seamlessly type OpenSpec commands in the Windsurf chat.

## The Architecture Behind the Scenes

The integration is not purely static text. It acts as a bridge to the OpenSpec CLI.

When you type `/opsx:continue` in your IDE:
1.  **The Trigger**: The IDE recognizes the slash command from the generated prompt file.
2.  **The System Prompt**: The IDE injects the OpenSpec `SKILL.md` instructions into the AI's system prompt.
3.  **The Execution**: The instructions tell the AI to run a CLI command, for example: `openspec instructions --change <name> --json`.
4.  **The Feedback Loop**: The AI runs the CLI tool in your terminal, parses the JSON response containing the schema graph and templates, and then creates or updates the specific markdown artifacts (`proposal.md`, `specs/`, etc.) in your repository.

```text
┌──────────────┐         ┌──────────────┐         ┌───────────────────┐
│              │  Reads  │              │  Runs   │                   │
│   Your IDE   │────────►│  Generated   │────────►│   OpenSpec CLI    │
│  (AI Agent)  │         │ Prompt Files │         │ (Artifact Engine) │
│              │         │              │         │                   │
└──────────────┘         └──────────────┘         └───────────────────┘
```

## Supported Tools Directory Mapping

Here is a quick reference of where OpenSpec places its integration files depending on the tool you select during `openspec init`:

| Tool | Where Commands live | Where Skills live |
| :--- | :--- | :--- |
| **Cursor** | `.cursor/commands/` | `.cursor/skills/` |
| **GitHub Copilot** | `.github/prompts/` | `.github/skills/` |
| **Windsurf** | `.windsurf/workflows/` | `.windsurf/skills/` |
| **Cline** | `.clinerules/workflows/` | `.cline/skills/` |
| **RooCode** | `.roo/commands/` | `.roo/skills/` |
| **Claude Code** | `.claude/commands/` | `.claude/skills/` |

*(See [Supported Tools](supported-tools.md) for the complete list of 25+ supported AI assistants).*

## Updating Integrations

Because the integration is file-based, keeping your IDE in sync with OpenSpec updates is simple.

When you update the `@fission-ai/openspec` npm package, or when you change your project's workflow profile (e.g., enabling expanded workflows), simply run:

```bash
openspec update
```

This command regenerates the Skill and Command files in your `.cursor/`, `.github/`, etc. directories, instantly teaching your IDE the latest OpenSpec capabilities.
