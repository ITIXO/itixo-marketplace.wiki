# Installing and Using Plugins from Itixo Marketplace

This guide covers installation and usage for all supported platforms. Jump to your environment below:

- [Claude Code (CLI)](#claude-code-cli)
- [Claude Desktop](#claude-desktop)
- [Codex app (GUI)](#codex-app-gui)
- [Codex CLI](#codex-cli)
- [GitHub Copilot app (GUI)](#github-copilot-app-gui)
- [Copilot CLI](#copilot-cli)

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

### Use an Explicit Agent Model

Request an override in the same prompt that delegates the work. For example:

> Use `itixo-planner` with model `opus` and effort `high` to plan this task.

Claude accepts `opus`, `sonnet`, `haiku`, `fable`, or `inherit` for model and `low`, `medium`, `high`, `xhigh`, or `max` for effort. The override applies only to the matching invocation; omit either value to keep that field's generated default. Explicit Opus may exceed the caller model, but provider or organization restrictions can limit availability. The same natural-language request works with `itixo-claude` in Claude Desktop and Cowork.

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

Plugins are available in the **Code** tab and **Cowork**, not in the plain Chat tab.

### Add the Marketplace

1. Open **Settings** and go to the **Customize** section in the left sidebar, then select **Plugins**.
2. Click the **Add** dropdown in the top-right corner and choose **Add marketplace**.
3. Enter the marketplace repository: `ITIXO-Playground/itixo-marketplace`.

The marketplace appears as a chip at the top of the Plugins page, and its plugins become available to browse.

### Install the itixo-claude Plugin

1. On the same **Plugins** page, click **Browse**.
2. Find **Itixo claude** (from the `itixo-marketplace` marketplace) and install it.

### Verify Installation

The installed plugin appears in the plugin list on the **Plugins** page (author: Itixo). Its agents and skills will also appear in the `/` menu in the prompt box.

### Enable Auto-Updates (Recommended)

Third-party marketplaces have auto-update **disabled by default** (only official Anthropic marketplaces auto-update out of the box). After adding the marketplace, check the auto-update setting so `itixo-claude` picks up new versions automatically: open the `ITIXO-Playground/itixo-marketplace` marketplace chip at the top of the **Plugins** page and enable auto-update / automatic sync if the toggle is available there.

### Update or Remove the Plugin

**To update:** With auto-update enabled, updates apply automatically.

**To remove:** On the **Plugins** page, open the plugin's entry in the list and choose **Uninstall** (or **Disable** to keep it installed but turned off). If the plugin is enabled in a project's shared settings, you'll be asked whether to disable it locally or uninstall for everyone.

---

## Codex app (GUI)

Codex is the code-focused experience in the ChatGPT desktop app. Plugin setup is handled in the visual **Plugins** directory; terminal commands belong only in the [Codex CLI section](#codex-cli).

### Add the Marketplace

1. Open the ChatGPT desktop app and select **Codex**.
2. Open **Plugins**.
3. In the top-right corner of the Plugins page, find the split **Create** button. Click the small down arrow on the right side of the button—not the main **Create** action, which opens **Create plugin**.
4. In the dropdown menu, choose **Add marketplace**.
5. In **Source**, enter `ITIXO-Playground/itixo-marketplace`.
6. Leave **Git ref** and **Sparse paths** empty to use the repository defaults, then select **Add marketplace**.

The new source appears as **Itixo Marketplace** in the Plugins directory.

### Install the itixo-codex Plugin

1. In **Plugins**, select **Itixo Marketplace** as the source, or search for **itixo-codex**.
2. Open the **itixo-codex** plugin details.
3. Select the plus button or **Install plugin**.
4. Start a new Codex chat so the plugin's skills, prompts, tools, and rules are loaded.

### Install the Itixo Custom Agents

`itixo-codex` includes templates for the shared `itixo-*` custom agents, but Codex does not discover templates while they remain inside a plugin. After installing the plugin, invoke the `itixo-codex:install-agents` skill in a new Codex task.

The skill will ask you to choose:

1. **Scope:** choose **personal** to install into `~/.codex/agents/`, or **project** to install into `<project-root>/.codex/agents/`. Project installation requires the explicit project root.
2. **Cheap-role model and effort:** model and effort are separate choices. The recommended default is **Luna + high** for `itixo-investigator` and `itixo-docs-updater`; **Terra + low** is the fallback. Without overrides, implementation roles use Terra + medium and `itixo-planner` inherits.
3. **Optional per-agent overrides:** any of the seven `itixo-*` agents can receive its own model and/or effort. Repeat `--agent-model id=sol|terra|luna` and `--agent-effort id=none|low|medium|high|xhigh|max` as needed. Each per-agent field wins over the corresponding cheap-role choice; model and effort remain independent. An explicit planner Sol override can exceed the caller model.

The installer safely creates or updates only TOML files carrying its exact Itixo-managed marker. It refuses unmanaged conflicts and leaves unchanged managed files alone. Its summary lists supplied overrides in sorted `agent-models=` and `agent-efforts=` fields and omits each field when absent. After a successful install, start another new task or restart Codex so it discovers the custom agents. Provider or organization restrictions may constrain available overrides.

### Verify Installation

Open **Plugins** and check the **Installed** row. **itixo-codex** should be present and enabled. Open its details to review the installed version and bundled capabilities.

### Update or Remove the Plugin

To refresh Git marketplaces, open **Plugins → Manage** and use the marketplace **Upgrade** action. Open **itixo-codex** afterward and apply an available update if prompted.

To keep the plugin installed but inactive, open its details and choose **Disable plugin**. To remove it, choose **Uninstall plugin**. Workspace-managed plugins may be controlled by an administrator and may not offer these actions.

---

## Codex CLI

Codex CLI is the terminal-first Codex experience. It can manage Git or local marketplaces and install, list, enable, disable, or remove their plugins. The commands below use the marketplace and plugin names declared by this repository.

### Add the Marketplace

In your terminal, run:

```
codex plugin marketplace add ITIXO-Playground/itixo-marketplace
```

This adds the Git marketplace under its declared name, `itixo-marketplace`.

### Install the itixo-codex Plugin

Install the plugin from the registered marketplace:

```bash
codex plugin add itixo-codex@itixo-marketplace
```

Start a new Codex CLI session after installation so the plugin's bundled capabilities are loaded. You can also launch the interactive CLI, open its plugin browser, select the **itixo-marketplace** tab, and install **itixo-codex** there.

### Install the Itixo Custom Agents

In the new CLI session, invoke `itixo-codex:install-agents` before using `dirigent`. Choose **personal** scope for `~/.codex/agents/`, or **project** scope for `<project-root>/.codex/agents/` and provide the project root explicitly. The same tier defaults and optional repeatable per-agent model and effort overrides described above apply to CLI installation.

For example, this project install gives planner Sol + max and reviewer Luna + xhigh:

```bash
node "${PLUGIN_ROOT}/scripts/install-agents.js" \
  --scope project \
  --project-root "/absolute/project/root" \
  --agent-model itixo-planner=sol \
  --agent-effort itixo-planner=max \
  --agent-model itixo-reviewer=luna \
  --agent-effort itixo-reviewer=xhigh
```

The repeatable model flag accepts `sol`, `terra`, or `luna`; the repeatable effort flag accepts `none`, `low`, `medium`, `high`, `xhigh`, or `max`. The override portion of the summary is sorted by agent ID:

```text
agent-models=itixo-planner:sol,itixo-reviewer:luna agent-efforts=itixo-planner:max,itixo-reviewer:xhigh
```

Each per-agent field wins over the matching tier setting. Explicit planner Sol may exceed the caller model, but provider or organization restrictions can limit availability.

The installer updates only exact Itixo-managed TOML files, refuses unmanaged conflicts, and skips unchanged managed files. Start another Codex CLI session after installation so Codex discovers the agents.

### Verify Installation

List plugins from the Itixo marketplace:

```bash
codex plugin list --marketplace itixo-marketplace
```

Confirm that `itixo-codex@itixo-marketplace` reports `installed, enabled` and the expected version.

### Update or Remove the Plugin

Refresh the Git marketplace to pick up its latest plugin versions:

```bash
codex plugin marketplace upgrade itixo-marketplace
```

Remove the plugin without removing the marketplace:

```bash
codex plugin remove itixo-codex@itixo-marketplace
```

Remove the marketplace source when it is no longer needed:

```bash
codex plugin marketplace remove itixo-marketplace
```

The interactive CLI plugin browser can also install or uninstall plugins and toggle an installed plugin on or off.

---

## GitHub Copilot app (GUI)

GitHub Copilot app manages plugins from its visual **Settings → Plugins** screen. Terminal commands belong only in the [Copilot CLI section](#copilot-cli).

### Add the Marketplace

1. Open the GitHub Copilot app and go to **Settings → Plugins**.
2. Select **Add marketplace**.
3. Enter `ITIXO-Playground/itixo-marketplace`, then confirm the marketplace.

The marketplace appears in the Plugins settings and its plugins become available to install.

### Install the itixo-copilot Plugin

1. In **Settings → Plugins**, open **Itixo Marketplace**.
2. Find **itixo-copilot** and select **Install**.
3. Start a new Copilot session so the plugin's agents, skills, hooks, and rules are loaded.

Use the `dirigent` skill for multi-step orchestration. The Copilot plugin includes native `itixo-*` agents; no separate agent-template installer is required.

### Verify Installation

Open **Settings → Plugins** and check the installed plugins list. **itixo-copilot** should be present and enabled. Start a new session if its agents or skills are not available yet.

### Update or Remove the Plugin

In **Settings → Plugins**, open **itixo-copilot** and choose **Update** when a newer version is available. Choose **Disable** to keep it installed but inactive, or **Uninstall** to remove it.

---

## Copilot CLI

Copilot CLI is the terminal-first GitHub Copilot experience. It can register Git or local marketplaces and install, list, update, enable, disable, or uninstall their plugins.

### Add the Marketplace

In your terminal, run:

```bash
copilot plugin marketplace add ITIXO-Playground/itixo-marketplace
```

This registers the GitHub marketplace under its declared name, `itixo-marketplace`.

### Install the itixo-copilot Plugin

Install the plugin from the registered marketplace:

```bash
copilot plugin install itixo-copilot@itixo-marketplace
```

You can also start an interactive Copilot CLI session and run:

```
/plugin install itixo-copilot@itixo-marketplace
```

Use the `dirigent` skill for multi-step orchestration. The plugin's native `itixo-*` agents are available directly after installation; no separate agent-template installer is required.

### Verify Installation

List installed plugins:

```bash
copilot plugin list
```

Confirm that `itixo-copilot` from `itixo-marketplace` is installed and enabled. Start a new Copilot CLI session after installation so the plugin's bundled capabilities are loaded.

### Update or Remove the Plugin

Update the plugin to its latest marketplace version:

```bash
copilot plugin update itixo-copilot
```

Disable it without uninstalling:

```bash
copilot plugin disable itixo-copilot
```

Uninstall the plugin:

```bash
copilot plugin uninstall itixo-copilot
```

Remove the marketplace source when it is no longer needed:

```bash
copilot plugin marketplace remove itixo-marketplace
```

The interactive CLI plugin browser can also browse marketplaces, install or uninstall plugins, and toggle an installed plugin on or off.

---

## Troubleshooting

- **Plugin not appearing after install?** Refresh the Plugins directory, then start a new chat or CLI session. Restart the app or CLI if it still does not appear.
- **Marketplace not found?** Double-check the source: `ITIXO-Playground/itixo-marketplace`. Private-repository access and workspace policy can also restrict marketplace or plugin availability.
- **Version mismatch?** Upgrade the Git marketplace, then verify the installed plugin version. Update the ChatGPT desktop app or Codex CLI if marketplace controls are missing.

For detailed information about the plugins themselves, see the repository README at https://github.com/ITIXO-Playground/itixo-marketplace.
