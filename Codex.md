## Add the marketplace

### Codex app (GUI)

1. Open the ChatGPT desktop app and select **Codex**.
2. Open **Plugins**.
3. In the top-right corner of the Plugins page, find the split **Create** button. Click the small down arrow on the right side of the button—not the main **Create** action, which opens **Create plugin**.
4. In the dropdown menu, choose **Add marketplace**.
5. In **Source**, enter `ITIXO/itixo-marketplace`.
6. Leave **Git ref** and **Sparse paths** empty to use the repository defaults, then select **Add marketplace**.

The new source appears as **itixo** in the Plugins directory.

### Codex CLI

In your terminal, run:

```
codex plugin marketplace add ITIXO/itixo-marketplace
```

This adds the Git marketplace under its declared name, `itixo`.

## Install the plugin

Installing a plugin loads its skills, prompts, tools, and rules into your Codex environment. Plugins come from a marketplace you've registered, and you install them by name from that marketplace. Start a new Codex chat or CLI session after installing so the plugin's bundled capabilities are loaded. In the Codex app, installation is a click through the Plugins directory; in Codex CLI, installation is a terminal command (or the interactive CLI's plugin browser). See [Itixo plugin](#itixo-plugin) below for the exact command and path for this plugin.

### Verify installation

**Codex app (GUI):** Open **Plugins** and check the **Installed** row. **itixo** should be present and enabled. Open its details to review the installed version and bundled capabilities.

**Codex CLI:** List plugins from the itixo marketplace:

```bash
codex plugin list --marketplace itixo
```

Confirm that `itixo@itixo` reports `installed, enabled` and the expected version.

### Update or remove

**Codex app (GUI):** To refresh Git marketplaces, open **Plugins → Manage** and use the marketplace **Upgrade** action. Open **itixo** afterward and apply an available update if prompted. To keep the plugin installed but inactive, open its details and choose **Disable plugin**. To remove it, choose **Uninstall plugin**. Workspace-managed plugins may be controlled by an administrator and may not offer these actions.

**Codex CLI:** Refresh the Git marketplace to pick up its latest plugin versions:

```bash
codex plugin marketplace upgrade itixo
```

Remove the plugin without removing the marketplace:

```bash
codex plugin remove itixo@itixo
```

Remove the marketplace source when it is no longer needed:

```bash
codex plugin marketplace remove itixo
```

The interactive CLI plugin browser can also install or uninstall plugins and toggle an installed plugin on or off.

## Troubleshooting

- **Plugin not appearing after install?** Refresh the Plugins directory, then start a new chat or CLI session. Restart the app or CLI if it still does not appear.
- **Marketplace not found?** Double-check the source: `ITIXO/itixo-marketplace`. Private-repository access and workspace policy can also restrict marketplace or plugin availability.
- **Version mismatch?** Upgrade the Git marketplace, then verify the installed plugin version. Update the ChatGPT desktop app or Codex CLI if marketplace controls are missing.

For detailed information about the plugins themselves, see the repository README at https://github.com/ITIXO/itixo-marketplace.

## Itixo plugin

**Codex CLI:** install the plugin from the registered marketplace:

```bash
codex plugin add itixo@itixo
```

Start a new Codex CLI session after installation so the plugin's bundled capabilities are loaded. You can also launch the interactive CLI, open its plugin browser, select the **itixo** tab, and install **itixo** there.

**Codex app (GUI):** in **Plugins**, select **itixo** as the source, or search for **itixo**. Open the **itixo** plugin details, then select the plus button or **Install plugin**. Start a new Codex chat so the plugin's skills, prompts, tools, and rules are loaded.

### Install the itixo custom agents (required)

`itixo` includes templates for the shared `itixo-*` custom agents, but Codex does not discover templates while they remain inside a plugin. Codex agents do not work until this step is done. After installing the plugin, invoke the `itixo:install-agents` skill in a new Codex task (CLI or app).

The skill will ask you to choose:

1. **Scope:** choose **personal** to install into `~/.codex/agents/`, or **project** to install into `<project-root>/.codex/agents/`. Project installation requires the explicit project root.
2. **Cheap-role model and effort:** model and effort are separate choices. The recommended default is **Luna + high** for `itixo-investigator` and `itixo-docs-updater`; **Terra + low** is the fallback. Override with `--cheap-model` and `--cheap-effort`. Without overrides, implementation/mid roles use Terra + medium and `itixo-planner` inherits.
3. **Optional per-agent overrides:** any of the eight `itixo-*` agents can receive its own model and/or effort. Repeat `--agent-model id=sol|terra|luna` and `--agent-effort id=none|low|medium|high|xhigh|max` as needed. Each per-agent field wins over the corresponding tier choice; model and effort remain independent. An explicit planner Sol override can exceed the caller model, subject to provider or organization restrictions.

The installer safely creates or updates only TOML files carrying its exact Itixo-managed marker. It refuses unmanaged conflicts and leaves unchanged managed files alone. Its summary lists supplied overrides in sorted `agent-models=` and `agent-efforts=` fields and omits each field when absent. After a successful install, start another new task or restart Codex so it discovers the custom agents.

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

The override portion of the summary is sorted by agent ID:

```text
agent-models=itixo-planner:sol,itixo-reviewer:luna agent-efforts=itixo-planner:max,itixo-reviewer:xhigh
```

### What it offers

The itixo plugin brings Dirigent orchestration to Codex: the eight canonical `itixo-*` agent roles (`itixo-planner`, `itixo-builder`, `itixo-github-issues`, `itixo-tester`, `itixo-reviewer`, `itixo-investigator`, `itixo-docs-updater`, `itixo-security-reviewer`), delegation rules, prompts, and skills.

### How to invoke it

Use the `dirigent` skill for multi-step orchestration, or delegate directly to an `itixo-*` agent ID. The installed TOMLs own each agent's instructions, model, and effort, so per-invocation overrides are not passed the way Claude does it — choose overrides at install time via the `itixo:install-agents` flags above.
