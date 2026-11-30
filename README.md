# Arm Plugin Marketplace POC

A proof of concept for **building, distributing, updating, and governing OpenAI/Codex plugins through a private GitHub-backed marketplace**.

> **Scope:** This repository is an experimental plugin marketplace maintained under `AHEAD-AI-Labs`. The tests described here were run using **Codex CLI and a personal account**. Publication into an AHEAD/Arm-managed ChatGPT Enterprise workspace, organization-wide RBAC, and backend runtime revocation have **not** been validated.

## Objective

Validate the plugin-based integration approach selected for Arm's AI ecosystem:

1. Package a skill and an existing MCP connection as a reusable plugin.
2. Register that plugin in a GitHub-backed marketplace.
3. Discover and install the plugin in Codex from a separate consumer project.
4. Publish a version update and validate the installed version.
5. Observe what happens when the MCP declaration or marketplace listing is removed.
6. Distinguish **catalogue distribution**, **local installation/cache**, **plugin activation**, and **backend access enforcement**.

The POC relates to plugin publishing/discovery (D2, D8, R2, R3), versioning (K-034, K-044), and withdrawal/runtime revocation (K-035, K-045).

## Architecture

```text
Developer working copy
  ~/arm-plugin-marketplace-poc
          |
          | git push
          v
Private GitHub repository
  AHEAD-AI-Labs/arm-plugin-marketplace-poc
          |
          | codex plugin marketplace add / upgrade
          v
Codex marketplace snapshot
  ~/.codex/.tmp/marketplaces/arm-poc-marketplace/
          |
          | install / update plugin
          v
Installed versioned plugin cache
  ~/.codex/plugins/cache/arm-poc-marketplace/arm-docs-poc/<version>/
          |
          | Codex loads permitted capabilities
          v
Codex CLI session
          |
          | MCP call (when bundled MCP is configured and enabled)
          v
OpenAI documentation MCP (public service)
  https://developers.openai.com/mcp
```

The **MCP server is hosted by OpenAI**. This repository packages its connection configuration; it does **not** deploy an MCP server or a standalone agent.

## Repository layout

```text
arm-plugin-marketplace-poc/
├── .agents/
│   └── plugins/
│       └── marketplace.json       # Marketplace catalogue and plugin source
├── plugins/
│   └── arm-docs-poc/
│       ├── plugin.json           # Plugin metadata and release version
│       ├── mcp.json              # Bundled MCP server connection(s)
│       └── skills/
│           └── arm-docs/
│               └── SKILL.md      # Guidance for documentation research
└── README.md
```

> **Current-source caveat:** During the withdrawal experiment, `arm-docs-poc` was deliberately removed from `.agents/plugins/marketplace.json`. If you are looking at that test commit, the marketplace will not advertise the plugin. Restore its entry before repeating normal installation tests. Likewise, v0.3.0 was deliberately published with an empty `mcpServers` object. Use an MCP-enabled release (such as the original v0.2.0, or a separately restored release) to reproduce the MCP test.

## Prerequisites

- macOS or another supported Codex CLI environment.
- Codex CLI with plugin marketplace support (`codex --version`).
- Git and GitHub CLI (`gh`) if using the commands below.
- Read access to the **private** [`AHEAD-AI-Labs/arm-plugin-marketplace-poc`](https://github.com/AHEAD-AI-Labs/arm-plugin-marketplace-poc) repository.
- Corporate GitHub SAML SSO authorization where required.
- Network access to `https://developers.openai.com/mcp` for the MCP search test.
- Applicable Codex MCP allowlist policy must permit this server for a live MCP invocation.

## Quick start: Consume the marketplace from Codex

Create a separate consumer directory so the test does not accidentally use plugin files in the development checkout:

```bash
mkdir -p ~/arm-plugin-consumer-test
cd ~/arm-plugin-consumer-test

codex plugin marketplace add AHEAD-AI-Labs/arm-plugin-marketplace-poc --ref main
codex plugin marketplace list
codex
```

Inside Codex:

```text
/plugins
```

Find **Arm Plugin POC Marketplace** and `arm-docs-poc`. If it is shown as **Available**, select it and install. If it is already marked **Installed**, it may have been installed or enabled previously; registration of the marketplace is not proof of a first-time installation.

Check MCP connections with:

```text
/mcp
/mcp verbose
```

For an MCP-enabled plugin release, try:

> Use the arm-docs skill to search official OpenAI documentation about Codex MCP configuration. Show the actual MCP tool call and the server that returned the result.

**Important test limitation:** In the original experiment, `openaiDeveloperDocs` was also configured independently in Codex. A successful call to that server therefore **does not prove exclusive provenance from this plugin**. A future clean test should use a unique plugin-only MCP server.

## Create or edit the plugin locally

The project was initially scaffolded with:

```bash
mkdir -p ~/arm-plugin-marketplace-poc/plugins/arm-docs-poc/skills/arm-docs
mkdir -p ~/arm-plugin-marketplace-poc/.agents/plugins
cd ~/arm-plugin-marketplace-poc
code .
```

### `plugin.json`

Illustrative original manifest (v0.1.0):

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/plugin.schema.json",
  "name": "arm-docs-poc",
  "version": "0.1.0",
  "description": "Arm proof of concept for governed plugin publishing and documentation search."
}
```

### `mcp.json`

Illustrative **MCP-enabled** configuration:

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/mcp.schema.json",
  "mcpServers": {
    "openaiDeveloperDocs": {
      "type": "streamable-http",
      "url": "https://developers.openai.com/mcp",
      "extensions": {
        "com.openai": {
          "auth": { "type": "none" }
        }
      }
    }
  }
}
```

For the v0.3.0 **no-MCP** test, this was changed to:

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/mcp.schema.json",
  "mcpServers": {}
}
```

### `skills/arm-docs/SKILL.md`

Original purpose: guide Codex to consult official OpenAI documentation, include links, and distinguish documented behavior from assumptions. During version tests, the following synthetic markers were added:

| Release | Test marker | Meaning |
| --- | --- | --- |
| v0.2.0 | `ARM_PLUGIN_POC_V020` | Updated skill package installed |
| v0.3.0 | `ARM_PLUGIN_POC_V030_NO_MCP` | Updated skill package installed with no bundled MCP |

### `.agents/plugins/marketplace.json`

Illustrative entry for an **advertised** plugin:

```json
{
  "name": "arm-poc-marketplace",
  "interface": { "displayName": "Arm Plugin POC Marketplace" },
  "plugins": [
    {
      "name": "arm-docs-poc",
      "source": { "source": "local", "path": "./plugins/arm-docs-poc" },
      "policy": { "installation": "AVAILABLE", "authentication": "ON_INSTALL" },
      "category": "Productivity"
    }
  ]
}
```

`AVAILABLE` makes the plugin eligible for discovery/installation; it does not by itself mandate automatic installation. The manifest is shown for restoration/reference: check the current Git revision before assuming this entry is present.

Validate JSON syntax before committing:

```bash
python3 -m json.tool plugins/arm-docs-poc/plugin.json
python3 -m json.tool plugins/arm-docs-poc/mcp.json
python3 -m json.tool .agents/plugins/marketplace.json
```

## Publish changes to GitHub

From the development checkout:

```bash
cd ~/arm-plugin-marketplace-poc
git status
git add plugins/arm-docs-poc .agents/plugins/marketplace.json README.md
git commit -m "Update Arm plugin marketplace POC"
git push origin main
```

The private repository was initially created using GitHub CLI:

```bash
gh auth login
gh auth setup-git
gh repo create AHEAD-AI-Labs/arm-plugin-marketplace-poc --private
```

Those initialization commands are **not** needed again for an existing repository. Repository creation requires appropriate organization permissions and corporate SAML SSO authorization.

## Update the marketplace and installed plugin

To refresh only this marketplace:

```bash
codex plugin marketplace upgrade arm-poc-marketplace
```

To refresh all configured Git marketplaces:

```bash
codex plugin marketplace upgrade
```

These commands select **marketplaces**, not an individual plugin. After source refresh, check `/plugins` for whether an installed plugin has actually updated or needs an additional install/update action.

To check where the cached release is stored:

```bash
ls -la ~/.codex/plugins/cache/arm-poc-marketplace/arm-docs-poc/
```

For example, v0.2.0 was validated from:

```text
~/.codex/plugins/cache/arm-poc-marketplace/arm-docs-poc/0.2.0/skills/arm-docs/SKILL.md
```

Do **not** delete cached files merely to simulate administrative revocation; that would test local filesystem manipulation rather than the supported plugin lifecycle.

## POC results and evidence

| Test | Observed result | Qualification |
| --- | --- | --- |
| Private GitHub repository created and populated | **Passed** | Repository under `AHEAD-AI-Labs` |
| GitHub marketplace registered in Codex | **Passed** | `arm-poc-marketplace` resolved to a local Git marketplace snapshot |
| `arm-docs-poc` discovered/installed | **Passed** | Plugin had also been installed in an earlier local marketplace test; not a clean first-time installation test |
| Plugin updated v0.1.0 → v0.2.0 | **Passed** | Installed skill cache returned `ARM_PLUGIN_POC_V020` |
| OpenAI Docs MCP tool invoked | **Passed (call)** | The same MCP also existed as a standalone Codex connection; plugin-exclusive provenance unproven |
| GitHub updated v0.2.0 → v0.3.0 without marketplace refresh | **Old installed v0.2.0 persisted** | Demonstrates no immediate propagation in the tested local setup |
| Explicit marketplace refresh / update | **v0.3.0 observed** | Installed skill returned `ARM_PLUGIN_POC_V030_NO_MCP` |
| v0.3.0 removed bundled MCP | **Passed (package content)** | Installed `mcp.json` showed `"mcpServers": {}` |
| Standalone OpenAI Docs MCP remained connected | **Observed** | Expected; independent connection not revoked by plugin change |
| Plugin disabled locally | **Disabled status observed** | No plugin-exclusive tool-call denial was validated |
| Plugin withdrawn from GitHub marketplace without refresh | **Cached skill files remained accessible**, including in a new session | Access to files did **not** prove that the skill remained loaded or executable; it was absent from the session's available-skills list |
| Enterprise workspace import / RBAC | **Not tested** | Requires eligible managed workspace and administrative permissions |
| Guaranteed runtime revocation / in-flight cancellation | **Not tested** | Requires backend and workspace-specific enforcement tests |

### Key finding: cache is not authorization

Codex's tested flow had multiple independent layers:

1. **GitHub source** — what the publisher advertises.
2. **Marketplace snapshot** — what the client has fetched.
3. **Installed plugin cache** — previously installed versioned files.
4. **Session capability registry** — which skills/tools Codex currently recognizes.
5. **MCP backend** — which calls the actual service authorizes.

Removing a marketplace entry or changing a packaged MCP declaration is **not an immediate guarantee of runtime revocation**. In a withdrawal check, Codex could read a cached `SKILL.md` while reporting that the `arm-docs` skill was *not* in its available-skills list. These findings should not be described as proof that a withdrawn plugin could still execute.

For sensitive enterprise capabilities, revoke authorization at the MCP/platform backend as well as adjusting workspace/plugin policy.

## Follow-on validation

- **Clean plugin-only MCP provenance:** Use a unique MCP server not independently configured in Codex; test install, call, disable and deny.
- **Marketplace withdrawal after refresh:** Remove `arm-docs-poc` from the marketplace source, refresh, and observe catalogue visibility, installed state and callable capability separately.
- **Version rollback:** Publish and verify a controlled restoration release; measure existing-task behavior.
- **Workspace distribution:** Have an authorized AHEAD/Arm managed-workspace administrator import the GitHub marketplace, configure roles, and test another user's access.
- **Runtime security:** Test targeted MCP tool suspension, active-session behavior, backend authorization and audit correlation.

## Safety and governance notes

- Do not commit credentials, access tokens, client secrets, private keys, confidential Arm data or export-controlled content.
- A privately hosted GitHub marketplace is not automatically an organization-managed ChatGPT workspace publication.
- Local Codex CLI and ChatGPT web may use different registration/connection paths for MCP-backed plugins.
- A user's ability to read plugin files from disk does not demonstrate permission to execute a plugin.
- Keep source publication, user entitlement, and backend execution authorization as separate control planes.

## References

- [OpenAI plugin packaging](https://developers.openai.com/plugins/build/plugins)
- [GitHub marketplace import and sync](https://help.openai.com/en/articles/20001504-importing-and-syncing-plugin-marketplaces-from-github)
- [Custom MCP connections in ChatGPT](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)
- [OpenAI documentation MCP endpoint](https://developers.openai.com/mcp)

---

**POC status:** GitHub-backed plugin packaging, distribution, version update, local caching behavior and MCP call were demonstrated. Workspace-wide publishing, plugin-exclusive MCP enforcement, and enterprise runtime revocation remain open.
