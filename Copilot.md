## Add the marketplace

### GitHub Copilot app (GUI)

1. Open the GitHub Copilot app and go to **Settings → Plugins**.
2. Select **Add marketplace**.
3. Enter `ITIXO/itixo-marketplace`, then confirm the marketplace.

The marketplace appears in the Plugins settings and its plugins become available to install.

### Copilot CLI

In your terminal, run:

```bash
copilot plugin marketplace add ITIXO/itixo-marketplace
```

This registers the GitHub marketplace under its declared name, `itixo`.

## Install the plugin

Installing a plugin loads its agents, skills, hooks, and rules into your Copilot environment. Plugins come from a marketplace you've registered, and you install them by name from that marketplace. Start a new Copilot session after installing so the plugin's bundled capabilities load. In the Copilot app, installation is a click through the **Settings → Plugins** screen. In Copilot CLI, installation is a command run in your terminal (or typed in an interactive session). See [Itixo plugin](#itixo-plugin) below for the exact command and path for this plugin.

### Verify installation

**GitHub Copilot app:** Open **Settings → Plugins** and check the installed plugins list. **itixo** should be present and enabled. Start a new session if its agents or skills are not available yet.

**Copilot CLI:** List installed plugins:

```bash
copilot plugin list
```

Confirm that `itixo` from `itixo` is installed and enabled. Start a new Copilot CLI session after installation so the plugin's bundled capabilities are loaded.

### Update or remove

**GitHub Copilot app**

In **Settings → Plugins**, open **itixo** and choose **Update** when a newer version is available. Choose **Disable** to keep it installed but inactive, or **Uninstall** to remove it.

**Copilot CLI**

Update the plugin to its latest marketplace version:

```bash
copilot plugin update itixo
```

Disable it without uninstalling:

```bash
copilot plugin disable itixo
```

Uninstall the plugin:

```bash
copilot plugin uninstall itixo
```

Remove the marketplace source when it is no longer needed:

```bash
copilot plugin marketplace remove itixo
```

The interactive CLI plugin browser can also browse marketplaces, install or uninstall plugins, and toggle an installed plugin on or off.

## Troubleshooting

- **Plugin not appearing after install?** Refresh the Plugins directory, then start a new session. Restart the app or CLI if it still does not appear.
- **Marketplace not found?** Double-check the source: `ITIXO/itixo-marketplace`. Private-repository access and workspace policy can also restrict marketplace or plugin availability.
- **Version mismatch?** Upgrade the marketplace, then verify the installed plugin version.

For detailed information about the plugins themselves, see the repository README at https://github.com/ITIXO/itixo-marketplace.

## Itixo plugin

**Copilot CLI:** install the plugin from the registered marketplace:

```bash
copilot plugin install itixo@itixo
```

You can also start an interactive Copilot CLI session and run:

```
/plugin install itixo@itixo
```

**GitHub Copilot app:** go to **Settings → Plugins**, open **itixo**, find the plugin, and select **Install**. Start a new Copilot session so the plugin's agents, skills, hooks, and rules are loaded.

The itixo plugin brings Dirigent orchestration to Copilot: the eight canonical `itixo-*` agent roles, delegation rules, skills, and hooks. Use the `dirigent` skill for multi-step orchestration, or delegate directly to an `itixo-*` agent ID.

The plugin's native `itixo-*` agents are available directly after installation, with no separate agent-template installer required, unlike Codex. Copilot has no effort field, so agents carry a model default only.
