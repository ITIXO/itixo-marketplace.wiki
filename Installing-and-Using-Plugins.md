# Installing and Using Plugins from Itixo Marketplace

This guide covers installation and usage for all supported platforms. Jump to your environment below:

- [Claude Code (CLI)](#claude-code-cli)
- [Claude Desktop](#claude-desktop)
- [Codex](#codex)
- [Codex CLI](#codex-cli)

---

## Claude Code (CLI)

### Add the Marketplace

In your Claude Code terminal, run:

```
/plugin marketplace add ITIXO-Playground/itixo-marketplace
```

Claude Code will fetch the marketplace manifest and register it locally.

### Install the itixo-claude Plugin

Once the marketplace is registered, install the plugin:

```
/plugin install itixo-claude@itixo-marketplace
```

Claude Code will download and configure the plugin, adding its agents, skills, and orchestration rules to your environment.

### Verify Installation

To check that `itixo-claude` is active, type `/` in your chat to see a list of available agents and skills from the plugin. You can also check your Claude plugin settings screen to confirm `itixo-claude` is listed. *(The exact verification command is not confirmed in this repo — consult Claude's `/help` or documentation for the full plugin status command.)*

### Update or Remove the Plugin

**To update:** Run the install command again. Claude Code will pull the latest version from the marketplace.

```
/plugin install itixo-claude@itixo-marketplace
```

**To remove:** Use your Claude plugin or marketplace settings UI to uninstall `itixo-claude`. For the exact uninstall command syntax, check `/help` or consult Claude's documentation. *(The exact uninstall command is not confirmed in this repo.)*

---

## Claude Desktop

Claude Desktop shares the same plugin system as Claude Code, so the same slash commands work when typed in the chat.

### Add the Marketplace

In Claude Desktop, type into the chat:

```
/plugin marketplace add ITIXO-Playground/itixo-marketplace
```

Press Enter to execute the command. Claude Desktop will register the marketplace.

### Install the itixo-claude Plugin

In the chat, run:

```
/plugin install itixo-claude@itixo-marketplace
```

Claude Desktop will download and activate the plugin.

### Verify Installation

Type `/` in the chat to see available agents and skills from the plugin. You can also check your Claude Desktop plugin settings screen to confirm `itixo-claude` is listed. *(The exact verification command is not confirmed in this repo — consult Claude Desktop's settings or documentation for the full plugin status check.)*

### Configure Auto-Updates (Recommended)

To ensure you receive plugin updates automatically, we recommend checking that auto-updates are enabled:

1. Open Claude Desktop settings (typically in the top menu or sidebar).
2. Look for **Extensions**, **Plugins**, or **Marketplace** settings.
3. Confirm that automatic updates for plugins and marketplaces are enabled.

This is a good practice to stay current with new features and improvements. *(Exact location of these settings may vary depending on your Claude Desktop version — verify in your Claude Desktop settings if you have difficulty locating them.)*

### Update or Remove the Plugin

**To update:** If auto-updates are disabled, you can manually run:

```
/plugin install itixo-claude@itixo-marketplace
```

**To remove:** Use your Claude Desktop plugin or marketplace settings UI to uninstall `itixo-claude`. For the exact uninstall command syntax, check your Claude Desktop documentation. *(The exact uninstall command is not confirmed in this repo.)*

---

## Codex

### Add the Marketplace

In Codex, use the command:

```
codex plugin marketplace add ITIXO-Playground/itixo-marketplace
```

Run this from your Codex terminal or chat. Codex will register the marketplace (reading from `.agents/plugins/marketplace.json` in the repository, or falling back to the legacy `.claude-plugin/marketplace.json` if present).

### Install the itixo-codex Plugin

Once the marketplace is registered, install the plugin via the Codex browser UI:

1. Open the `/plugins` browser view in your Codex interface.
2. Search for or browse to **itixo-codex**.
3. Click **Install**.

Codex will activate the plugin and load its agents, prompts, and orchestration rules.

### Verify Installation

In the `/plugins` browser view, you should see `itixo-codex` listed with a status of **Installed** and its version (e.g., 0.1.4).

Test a feature from the plugin (e.g., invoke one of its agents) to confirm it's working.

### Update or Remove the Plugin

*(Exact update/uninstall UI is not confirmed in this repo — only the install-via-`/plugins`-browser flow is documented.)* Check the `/plugins` browser for update or uninstall controls next to `itixo-codex`; if none appear, consult Codex documentation.

---

## Codex CLI

Codex CLI is the terminal entry point to Codex and supports the same plugin marketplace commands.

### Add the Marketplace

In your terminal, run:

```
codex plugin marketplace add ITIXO-Playground/itixo-marketplace
```

This registers the marketplace for use with Codex CLI.

### Install the itixo-codex Plugin

*(The exact syntax for installing plugins via Codex CLI is not confirmed in this repo. The only verified Codex command is `codex plugin marketplace add`.)*

To install the plugin via Codex CLI, check the available subcommands:

```
codex plugin --help
```

or

```
codex --help
```

Look for `install` or similar subcommands and follow the guidance there. Alternatively, you can install the plugin via the Codex app's `/plugins` browser UI as described in the [Codex section](#codex) above.

### Verify Installation

*(The exact syntax for listing plugins via Codex CLI is not confirmed in this repo.)*

Check the available subcommands to list installed plugins:

```
codex plugin --help
```

or

```
codex --help
```

Look for `list` or `status` subcommands and follow the guidance there to verify `itixo-codex` is installed.

### Update or Remove the Plugin

*(The exact syntax for updating and uninstalling plugins via Codex CLI is not confirmed in this repo.)*

For update and remove operations, consult the available subcommands:

```
codex plugin --help
```

or

```
codex --help
```

Look for `update`, `upgrade`, `uninstall`, or similar subcommands. Alternatively, you can manage plugin updates and removal via the Codex app's `/plugins` browser UI as described in the [Codex section](#codex) above.

### Config and Plugin State

*(The exact location of Codex CLI configuration files (e.g., ~/.codex/config.toml) and whether Codex CLI and the Codex app share plugin state are not documented in the itixo-marketplace repository — verify these details against your Codex CLI documentation to ensure you're editing the correct config file.)*

---

## Troubleshooting

- **Plugin not appearing after install?** Try restarting Claude Code, Claude Desktop, or Codex.
- **Marketplace not found?** Double-check the repository URL: `ITIXO-Playground/itixo-marketplace`.
- **Version mismatch?** Ensure you're using a compatible Claude or Codex version (check your platform's settings or `--version` flag).

For detailed information about the plugins themselves, see the repository README at https://github.com/ITIXO-Playground/itixo-marketplace.
