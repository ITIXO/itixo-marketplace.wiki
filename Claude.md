## Add the marketplace

### Claude Code (CLI)

In your Claude Code terminal, run:

```
/plugin marketplace add ITIXO/itixo-marketplace
```

Claude Code will fetch the marketplace manifest and register it locally.

### Claude Desktop

1. Open **Settings** and go to the **Customize** section in the left sidebar, then select **Plugins**.
2. Click the **Add** dropdown in the top-right corner and choose **Add marketplace**.
3. Enter the marketplace repository: `ITIXO/itixo-marketplace`.

The marketplace appears as a chip at the top of the Plugins page, and its plugins become available to browse.

Plugins are available in the **Code** tab and **Cowork**, not in the plain Chat tab.

## Install the plugin

Installing a plugin adds its agents, skills, and rules to your Claude environment. Plugins come from a marketplace you've registered, and you install them by name from that marketplace. In Claude Code (CLI), installation is a slash command typed in your terminal chat. In Claude Desktop, installation is a click through the Plugins page's Browse view. See [Itixo plugin](#itixo-plugin) below for the exact command and path for this plugin.

### Verify installation

**Claude Code (CLI):** Type `/` in your chat to see a list of available agents and skills from the plugin. You can also check your Claude plugin settings screen to confirm the plugin is listed. *(The exact verification command is not confirmed in this repo — consult Claude's `/help` or documentation for the full plugin status command.)*

**Claude Desktop:** The installed plugin appears in the plugin list on the **Plugins** page (author: Itixo). Its agents and skills will also appear in the `/` menu in the prompt box.

### Update or remove

**Claude Code (CLI)**

To update: run the install command again. Claude Code will pull the latest version from the marketplace.

To remove: use your Claude plugin or marketplace settings UI to uninstall the plugin. For the exact uninstall command syntax, check `/help` or consult Claude's documentation. *(The exact uninstall command is not confirmed in this repo.)*

**Claude Desktop**

Third-party marketplaces have auto-update **disabled by default** (only official Anthropic marketplaces auto-update out of the box). After adding the marketplace, open the **itixo** marketplace chip at the top of the **Plugins** page and enable auto-update / automatic sync if the toggle is available there, so the plugin picks up new versions automatically.

To update: with auto-update enabled, updates apply automatically.

To remove: on the **Plugins** page, open the plugin's entry in the list and choose **Uninstall** (or **Disable** to keep it installed but turned off). If the plugin is enabled in a project's shared settings, you'll be asked whether to disable it locally or uninstall for everyone.

## Troubleshooting

- **Plugin not appearing after install?** Refresh the Plugins directory, then start a new chat session. Restart the app if it still does not appear.
- **Marketplace not found?** Double-check the source: `ITIXO/itixo-marketplace`. Private-repository access and workspace policy can also restrict marketplace or plugin availability.
- **Version mismatch?** Upgrade the marketplace, then verify the installed plugin version.

For detailed information about the plugins themselves, see the repository README at https://github.com/ITIXO/itixo-marketplace.

## Itixo plugin

**Claude Code (CLI):** once the marketplace is registered, install the plugin:

```
/plugin install itixo@itixo
```

Claude Code will download and configure the plugin, adding its agents, skills, and orchestration rules to your environment.

**Claude Desktop:** on the **Plugins** page, click **Browse**. Find **itixo** (from the `itixo` marketplace) and install it.

The itixo plugin brings Dirigent orchestration to Claude: the eight canonical `itixo-*` agent roles, delegation rules, and skills. Use the `/dirigent` skill for multi-step orchestration, or delegate directly to an `itixo-*` agent ID.

### Use an explicit agent model

Request an override in the same prompt that delegates the work. For example:

> Use `itixo-planner` with model `opus` and effort `high` to plan this task.

Claude accepts `opus`, `sonnet`, `haiku`, `fable`, or `inherit` for model and `low`, `medium`, `high`, `xhigh`, or `max` for effort. The override applies only to the matching invocation; omit either value to keep that field's generated default. Explicit Opus may exceed the caller model, but provider or organization restrictions can limit availability. The same natural-language request works in Claude Desktop and Cowork.
