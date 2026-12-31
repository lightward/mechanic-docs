---
description: Connect your AI coding tool to Mechanic's task library and documentation.
---

# 🤖 Mechanic MCP Server

Connect your AI assistant to Mechanic's task library and documentation. The Mechanic Model Context Protocol (MCP) server enables your AI assistant to search tasks, explore documentation, and fetch task code.

***

## How it works

Your AI assistant uses the MCP server to read and interact with Mechanic's resources:

1. Ask your AI assistant to help with Mechanic task development or automation questions.
2. The assistant searches Mechanic's task library and documentation based on your prompt.
3. The MCP server provides access to 350+ pre-built tasks and comprehensive Mechanic documentation, so your assistant can provide accurate code, solutions, and guidance based on current best practices.

***

## Requirements

Before you set up the Mechanic MCP server, make sure you have:

* **Node.js** installed on your system. We recommend version 22 or later.
* An **AI development tool** that supports MCP, such as Claude Desktop, Claude Code, Cursor, Codex CLI, or Gemini CLI.

***

## What you can ask your AI assistant

After you set up the MCP server, you can ask your AI assistant questions like:

* "Find tasks that auto-tag orders"
* "How do I subscribe to Shopify product creation events?"
* "Show me the code for the 'Auto-tag customers by order tier' task"
* "What tasks use the bulk operations API?"
* "How do I use the cache action in Mechanic?"
* "Find similar tasks to 'email customer when order is fulfilled'"
* "Write a task that sends an email when inventory gets low"

Your AI assistant will use the MCP server to search Mechanic's task library and documentation when providing responses.

***

## Available resources

The MCP server provides access to:

* **350+ pre-built automation tasks** from [tasks.mechanic.dev](https://tasks.mechanic.dev)
* **Public guides** from [learn.mechanic.dev](https://learn.mechanic.dev)
* Task subscriptions, options, and full Liquid code
* Documentation on Liquid templating, actions, events, and integrations

***

## Set up the server

Public search and local checks run without a shop token. For your own events, use a [temporary investigation](#investigate-an-event). The optional [automation summaries](#optional-automation-summaries) use different access.

### Step 1: Configure your AI development tool

Add configuration code that tells your AI tool how to connect to and use the Mechanic MCP server. This configuration enables your AI assistant to automatically access Mechanic's task library and documentation when you ask questions.

#### Claude Desktop and Claude Code

**For Claude Desktop:**

1. Open the app and access your configuration file through settings
2. Add the JSON configuration below to your MCP servers section
3. Save and restart Claude Desktop

**For Claude Code:**

1.  Run this command in your terminal:

    ```bash
    claude mcp add --scope user --transport stdio mechanic-mcp -- npx -y @lightward/mechanic-mcp@latest
    ```
2. Restart Claude Code to load the server

**Manual JSON configuration (both):**

{% tabs %}
{% tab title="Configuration" %}
```json
{
  "mcpServers": {
    "mechanic-mcp": {
      "command": "npx",
      "args": ["-y", "@lightward/mechanic-mcp@latest"]
    }
  }
}
```
{% endtab %}
{% endtabs %}

{% hint style="info" %}
For more information, read the [Claude Desktop MCP guide](https://modelcontextprotocol.io/quickstart/user).
{% endhint %}

#### Cursor

1. Open Cursor and go to **Cursor** > **Settings** > **Cursor Settings** > **Tools and integrations** > **New MCP server**.
2. Add this configuration to your MCP servers:

{% tabs %}
{% tab title="Configuration" %}
```json
{
  "mcpServers": {
    "mechanic-mcp": {
      "command": "npx",
      "args": ["-y", "@lightward/mechanic-mcp@latest"]
    }
  }
}
```
{% endtab %}
{% endtabs %}

{% hint style="info" %}
For more information, see the [Cursor MCP documentation](https://docs.cursor.com/context/model-context-protocol).
{% endhint %}

1. Save your configuration and restart Cursor.

#### Codex CLI

1. Add this configuration to your `~/.codex/config.toml` file:

{% tabs %}
{% tab title="Configuration" %}
```toml
[mcp_servers.mechanic-mcp]
command = "npx"
args = ["-y", "@lightward/mechanic-mcp@latest"]
```
{% endtab %}
{% endtabs %}

{% hint style="info" %}
Codex uses TOML format with `mcp_servers` (snake\_case) instead of JSON with `mcpServers` (camelCase).
{% endhint %}

1. Restart Codex to load the new MCP server configuration.

#### Gemini CLI

1. Add this configuration using the Gemini CLI:

{% tabs %}
{% tab title="Configuration" %}
```json
{
  "mcpServers": {
    "mechanic-mcp": {
      "command": "npx",
      "args": ["-y", "@lightward/mechanic-mcp@latest"]
    }
  }
}
```
{% endtab %}
{% endtabs %}

{% hint style="info" %}
By default, this adds the server to your project configuration. To make it available across all projects, add the `--scope user` flag. For more information, see the [Gemini CLI MCP documentation](https://google-gemini.github.io/gemini-cli/docs/tools/mcp-server.html).
{% endhint %}

1. Restart Gemini CLI to load the new MCP server configuration.

***

## Available tools

The Mechanic MCP server provides the following tools:

### `search_tasks`

Search across Mechanic's task library to find tasks matching your query. Returns task titles, descriptions, tags, subscriptions, and public URLs.

Best for discovering existing automation solutions before building custom tasks. Results include subscription event topics, task options, and tags for filtering.

**Parameters:**

* `query` (required): Search terms to match against task titles, descriptions, and content
* `limit` (optional): Maximum number of results to return (default: 10, max: 50)
* `offset` (optional): Number of results to skip for pagination (default: 0)
* `tags` (optional): Filter by task tags
* `subscriptions` (optional): Filter by event subscription topics
* `fuzzy` (optional): Enable fuzzy matching for typo tolerance
* `fuzzyMaxEdits` (optional): Maximum edit distance for fuzzy matching (max: 2)

***

### `search_docs`

Search across all Mechanic documentation to find relevant pages matching your query. Returns documentation titles, paths, and public URLs.

Best for learning about Mechanic concepts, Liquid templating, actions, and platform features. Returns quick results from across the entire documentation site.

**Parameters:**

* `query` (required): Search terms to match against documentation content
* `limit` (optional): Maximum number of results to return (default: 10, max: 50)
* `offset` (optional): Number of results to skip for pagination (default: 0)
* `fuzzy` (optional): Enable fuzzy matching for typo tolerance

***

### `get_task`

Retrieve complete task details including subscriptions, Liquid code, options, and JavaScript blocks. Use this to see the full implementation of a specific task.

**Parameters:**

* `id` (required): Task handle or ID (e.g., "auto-tag-customers-by-sales-channel" or "task:auto-tag-customers-by-sales-channel")

**Returns:**

* Task metadata (name, tags, URL)
* Event subscriptions and subscription template
* Complete Liquid code
* Task options with defaults
* Online store JavaScript (if present)
* Order status JavaScript (if present)

{% hint style="info" %}
When sharing task code, return only the relevant parts (subscriptions and Liquid code), not the full JSON export. Always include the public task URL.
{% endhint %}

***

### `get_doc`

Retrieve the full content of a documentation page. Provides complete documentation context without chunking.

**Parameters:**

* `id` (required): Documentation ID from search results (e.g., "doc:core/tasks/code/action-objects.md")

**Returns:**

* Full markdown content
* Documentation title and path
* Public documentation URL

{% hint style="info" %}
Documentation pages are also available as MCP resources through the `mechanic-docs://` URI scheme.
{% endhint %}

***

### `similar_tasks`

Find tasks related to a specific task by analyzing shared tags, event subscriptions, and title similarity. Useful for discovering alternative approaches or complementary automations.

**Parameters:**

* `handle` (required): Task handle or ID to find similar tasks for
* `limit` (optional): Maximum number of similar tasks to return (default: 10)

***

### `refresh_index`

Starting with MCP 0.3.0, the server checks for new public guides and library Tasks at startup and every five minutes while running. Ask your assistant to use `refresh_index` to check now. The result reports each source separately. If one is unavailable, you can keep using its last good copy while the other updates.

Search runs locally. Update requests go to Learn and GitHub for public content. They do not include your question, shop data or API token. Your AI client still receives the results it requests. This refresh does not change any Tasks installed in a shop.

To keep public content offline, set `MECHANIC_OFFLINE=1` in your MCP server environment. This stops public updates. It does not disable separately configured shop tools. Versions through 0.2.2 use only the bundled snapshot. Upgrade and restart once to get automatic updates.

***

## Writing guides and offline checks

In your local fish terminal, check `npm view @lightward/mechanic-mcp version`. These tools require MCP 0.2.0 or later. If your client still shows only the search and retrieval tools, check the published version and restart the server after updating.

* Ask for `get_task_writing_guide` with `{"section":"core"}` to plan subscriptions and Task previews.
* Ask for `get_form_writing_guide` with `{"family":"basic-form"}`. Pass the definition as a JSON string to `validate_form_definition` with synthetic `cases`. Check that an omitted required field produces the expected error.
* Ask for `get_function_writing_guide` with `{"family":"discount"}`. Include carts with expected results in the definition and pass it as a JSON string to `validate_function_definition`. Check each result separately.

These tools can run offline. Your chosen AI client still sees their arguments and results. Use fictional inputs. Review the draft in Mechanic before saving. Shop preview, save and activation tools for staging are unavailable in production.

## Investigate an event

When investigations are available for your shop, run a separate local server for that shop with MCP 0.5.0 or later. For an `npx` configuration, replace the example domain in the arguments below. Restart the server once after changing the configuration.

```json
{
  "command": "npx",
  "args": ["--yes", "--ignore-scripts", "@lightward/mechanic-mcp@0.5.0", "--review-shop", "example.myshopify.com"]
}
```

1. Paste the event link into the connected assistant and ask “Where did this stop? Which actions ran?” If your client supports prompts, try `investigate-mechanic-event`.
2. Review the request in Shopify. Choose which logs, code or tests to allow. Tell the assistant when you’ve approved. Keep the server running to collect the result. After a restart, request a new review.
3. For a fix, ask the assistant to compare the original script and proposed edit against the same recorded event. Testing a draft with current Shopify reads requires additional permission. Try `test-mechanic-draft` for an unpublished Task.
4. Review any script change separately in Shopify. Check the exact diff and whether the Task is enabled. The assistant can request a review and check your decision. Only your approval applies the edit.

For a new Task, use the [CLI’s direct publish or Shopify review](mechanic-cli.md#review-a-new-task-in-shopify) from your editor. The local MCP investigation can request a change to an existing Task script. It cannot use that investigation to create a Task.

The server holds the session in memory. Ask the assistant to end it when finished. Your AI client can retain what it receives. Keep shop tokens and raw event exports out of the chat.

## Optional automation summaries

MCP 0.2.0 or later can expose two read-only tools when explicitly configured. Public `search_tasks` searches the task library. To browse installed Tasks, use **Show my Tasks** inside Mechanic or the [CLI](mechanic-cli.md). MCP cannot list your shop’s Tasks.

The owner can turn **Automation access** on or off in **Settings → General → Ask Mechanic**. It starts off for each shop. Turning it off blocks new automatic lookups by exact name in Ask Mechanic, CLI and MCP. Staff can still explicitly share one Task from the [in-app Task list](../app/ask-mechanic.md) in a new chat. It cannot recall earlier results. Your AI client may keep what it receives. The setting does not restrict the token’s other API permissions.

Use macOS or Linux, or keep the token inside the Linux filesystem on WSL. Set the following only for the trusted process that needs them.

* `MECHANIC_AI_ACCESS` set to `production`
* `MECHANIC_SHOP_DOMAIN` set to the exact shop domain, such as `example.myshopify.com`
* `MECHANIC_API_TOKEN_FILE` set to the absolute path to a regular file outside your project containing only the token. The file must belong to the current user with no access for other users, for example mode `0600`. Use a direct path without a symlink.

Keep the token out of chat, project files and command arguments. Do not combine this setup with staging or endpoint overrides. Remove the settings and restart the process to disconnect it. A name must identify one saved automation. Summaries exclude code, configured values, submissions, event data and runs. See [what the owner controls](../app/ask-mechanic.md#asking-about-a-saved-automation).

Configure the environment in the MCP client’s private server settings. Restart it and check that both tools appear.

1. Ask the client to call `get_automation_access` with `{}` to check the setting. Only the shop owner can change it.
2. With permission, ask it to call `inspect_shop_automation` with `{"kind":"form","name":"Repair request"}`, substituting the exact name you want. The other kinds are `task` and `function`. A Form summary can tell you how many fields are required.
3. If the result is disabled or unavailable, check the owner setting, shop and exact name. Avoid guessing names. A client’s own confirmation prompt is separate from the shop owner’s permission.

## Usage best practices

When working with your AI assistant and the Mechanic MCP server:

* **Discover before building**: Search for existing tasks before creating custom solutions. The library contains 350+ battle-tested tasks.
* **Use GraphQL**: Prefer Shopify's GraphQL Admin API in task code. REST is deprecated in Mechanic.
* **Reference public URLs**: Always cite tasks using their public URLs (tasks.mechanic.dev) and docs using learn.mechanic.dev URLs.
* **Get full task details**: Use `get_task` to see complete implementations, including subscriptions, code, and options.
* **Find related work**: Use `similar_tasks` to discover alternative approaches or complementary automations.

***

## Related resources

* [Local task development with the Mechanic CLI](mechanic-cli.md) - Preview, diff, and publish local task files
* [Task library](../resources/task-library/) - Browse and contribute to Mechanic's task library
* [Writing tasks](../core/tasks/) - Learn how to write Mechanic tasks
* [Liquid templating](liquid/) - Mechanic's Liquid implementation
* [Actions](../core/actions/) - Available action types for tasks
* [Events and subscriptions](../core/events/) - Understanding Mechanic's event system
