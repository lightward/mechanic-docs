---
description: Install Mechanic skills for writing tasks and Functions and working with the CLI.
---

# 🤖 Mechanic Agent Skills

Using Claude Code or Codex? [Build and test a wholesale order alert](../resources/tutorials/build-a-task-with-claude-code-or-codex.md) or [investigate a failed Task by event ID](../resources/tutorials/debug-a-task-with-claude-code-or-codex.md).

For Task work in Claude Code or Codex, start with `mechanic-task-writer` and `mechanic-cli`. There are also skills for Forms and Functions. For connected Task work, [sign in personally with the CLI](mechanic-cli.md#set-up-a-local-task-project). Installing skills does not grant access to a shop.

***

## What are Agent Skills?

Skills are instructions your assistant can use when a request matches. Installing a skill doesn’t install the CLI, connect a shop or authorize changes.

***

## What the skills provide

Use `mechanic-task-writer` for importable Task JSON, Liquid, GraphQL queries and subscriptions. It covers saved Preview Events with expected actions, deliberate stops and workflows that span more than one run.

The `mechanic-form-writer` skill helps your assistant build a Form and check example answers, validation errors and the handoff to a Task.

The `mechanic-function-writer` skill helps your assistant write an importable rule and test carts for discounts, validation, bundles, delivery, and payment options. Follow [Write a Function with your AI assistant](../resources/tutorials/write-a-function-with-ai.md) to try an offer.

The `mechanic-cli` skill teaches your assistant how to work safely in a local task repo:

* [Investigate a failed event](mechanic-cli.md#investigate-an-event) with temporary access and compare a fix before requesting a separate review
* Set up a local project and choose when to connect it
* Pull existing tasks or create a blank local task with `mechanic tasks new`
* Prefer local task slugs like `order-tagger` for task commands
* Bundle helper folders before previewing or publishing
* Preview, diff, dry-run, and publish one task intentionally
* Avoid accidental repo-wide publish or large remote status checks

***

## Requirements

* **Node.js 22.20 or higher** installed on your system for the skill installer. The Mechanic CLI itself requires Node.js 22 or higher.
* An **AI coding tool** that supports Agent Skills, such as Claude Code, Cursor, Codex CLI, or Gemini CLI.

***

## Install the skills

### Step 1: Run the install command

Open your terminal and run:

```bash
npx skills add lightward/mechanic-skills
```

This installs the available Mechanic skills. To install only one skill, use:

```bash
npx skills add lightward/mechanic-skills --skill mechanic-task-writer
```

```bash
npx skills add lightward/mechanic-skills --skill mechanic-cli
```

```fish
npx skills add lightward/mechanic-skills --skill mechanic-form-writer
```

```fish
npx skills add lightward/mechanic-skills --skill mechanic-function-writer
```

In an interactive terminal, the installer may ask where to install the skills:

1. **Select agents.** The CLI shows a list of AI tools. Tools in the "Universal" group (Cursor, Codex, Gemini CLI, etc.) are always included. If your tool is under "Additional agents" (like Claude Code), use the arrow keys to find it and press **space** to select it, then **enter** to confirm.
2. **Choose scope.** Select **Project** (installs to your current directory) or **Global** (available in all projects).
3. **Choose install method.** Select **Symlink** (recommended — single source, easy updates) or **Copy** (independent copy).

The CLI will then place the skill file in the correct directory for each selected tool.

### Step 2: Verify the install

Run the list command from the same project directory where you installed the skills. For a global installation, add `--global`.

In your local fish terminal:

```fish
npx skills list
```

Look for the names you installed. For example, installing only the task writer should list `mechanic-task-writer`. The output also identifies the installation directory and selected agents.

For a manual installation, copy the entire skill directory from the [Mechanic Skills repository](https://github.com/lightward/mechanic-skills) into the skills directory that your tool uses. Keep the `references/` folder with `SKILL.md`. It contains the examples and references used by the skill.

### Step 3: Restart your tool

Close and reopen your AI coding tool. Skills are loaded when a session starts, so you need to restart for the new skill to take effect.

***

## Using the skills

Try this in a private workspace with fictional data.

> Write a Task that emails the warehouse once for a paid wholesale order. Skip retail orders. Save Preview Events with expected actions. Show the recipient and number of emails for each case. Don’t publish.

If your tool doesn’t select the skill, try `/mechanic-task-writer` or `/mechanic-cli` in Claude Code, or `$mechanic-task-writer` or `$mechanic-cli` in Codex.

For a single event, start with [Task previews](../core/tasks/previews/). Use `expected_actions` to check the proposed actions and `{}` for a deliberate stop. If a later event depends on an earlier one, ask the assistant to test the sequence. For example, replay the same input to check whether the Task proposes a second email. A simulation uses supplied responses. It can’t establish what Shopify accepted or what was delivered.

***

After testing, ask for one of these next steps in Claude Code or Codex.

* “Show me the [publish plan](mechanic-cli.md#check-the-publish-plan) for this Task and wait for my approval.” With write access, you can then publish directly from the CLI.
* “Give me a [Shopify review link](mechanic-cli.md#review-a-new-task-in-shopify) for this new Task and stop.” This requires a personal connection. Review in Shopify and choose **Save disabled** or **Decline**.

A new Task starts disabled either way. Installing a skill grants no shop access.

## Troubleshooting

**The command ran but nothing happened.** Check that Node.js 22.20+ is installed (`node --version`). The `npx skills add` command needs Node to run.

**I don't see my tool in the agent list.** Look under "Additional agents" — not all tools are in the universal group. Use the arrow keys to scroll down, then press **space** to select your tool.

**The skill file isn't in the expected directory.** The CLI places files based on which agents you selected during the interactive prompts. Use `npx skills list` in the project to check its actual location, or follow the manual installation instructions above.

**My AI assistant doesn't seem to know Mechanic patterns.** Make sure you restarted your tool after installing. Skills are loaded at session start. Also verify the file exists in the correct directory using the verification step above.

**I want to update the skills.** Run the same install command again — it will overwrite the existing files with the latest version.

***

## Using with the MCP server

For the best results, use Agent Skills together with the [Mechanic MCP Server](mcp.md) and the [Mechanic CLI](mechanic-cli.md). The MCP server gives your AI assistant access to the task library and documentation at query time, Agent Skills provide the patterns and conventions for writing correct task code, and the CLI previews, diffs, and publishes local task files.

***

## Related resources

* [Local task development with the Mechanic CLI](mechanic-cli.md) — preview, diff, and publish local task files
* [Mechanic MCP Server](mcp.md) — connect your AI to the task library and docs
* [Using AI with Mechanic](../ai.md) — overview of all Mechanic AI tools
* [Task library](../resources/task-library/) — browse 350+ pre-built automation tasks
* [GitHub: mechanic-skills](https://github.com/lightward/mechanic-skills) — source repository
* [skills.sh](https://skills.sh) — Agent Skills directory
