# Getting Started with Azure DevOps MCP Server (On-Premises)

This guide covers setting up the Azure DevOps MCP Server for use with Azure DevOps Server 2022.2 (on-premises) across different MCP clients.

- [Prerequisites](#prerequisites)
- [Authentication](#authentication)
- [Getting started with Visual Studio Code & GitHub Copilot](#visual-studio-code--github-copilot)
- [Getting started with Visual Studio 2022 & GitHub Copilot](#visual-studio-2022--github-copilot)
- [Getting started with GitHub Copilot CLI](#using-mcp-server-with-github-copilot-cli)
- [Getting started with Claude Code](#using-mcp-server-with-claude-code)
- [Getting started with Claude Desktop](#using-mcp-server-with-claude-desktop)
- [Getting started with Cursor](#using-mcp-server-with-cursor)
- [Getting started with Opencode](#using-mcp-server-with-opencode)
- [Getting started with Kilocode](#using-mcp-server-with-kilocode)
- [Install from Source (Dev Mode)](#install-from-source-dev-mode)
- [Optimizing Your Experience](#optimizing-your-experience)

## Prerequisites

Before you begin, make sure you have:

1. An Azure DevOps Server 2022.2 instance with a project collection (e.g. `https://tfs.company.com/DefaultCollection`)
2. A Personal Access Token (PAT) with appropriate scopes for your collection
3. [Node.js](https://nodejs.org/en/download) 20+

### For Visual Studio Code

1. Install [VS Code](https://code.visualstudio.com/download) or [VS Code Insiders](https://code.visualstudio.com/insiders)
2. Install [Node.js](https://nodejs.org/en/download) 20+
3. Open VS Code in an empty folder

### For Visual Studio 2022

1. Install [VS Studio 2022 version 17.14](https://learn.microsoft.com/en-us/visualstudio/releases/2022/release-history) or later
2. Open a project in Visual Studio

## Authentication

The Azure DevOps MCP Server authenticates to your on-premises Azure DevOps Server using a **Personal Access Token (PAT)**.

### Creating a PAT

1. Navigate to your Azure DevOps Server instance (e.g. `https://tfs.company.com/DefaultCollection`)
2. Click your profile icon in the top right and select **Security**
3. Under **Personal access tokens**, click **New Token**
4. Give the token a name, select the appropriate scopes, and click **Create**
5. Copy the token value -- you will not be able to see it again

### Configuration

Authentication is configured via two environment variables:

- `ADO_SERVER_URL` -- The full URL to your project collection (e.g. `https://tfs.company.com/DefaultCollection`)
- `ADO_PAT` -- Your Personal Access Token

These are passed to the MCP server through the `env` block in your MCP client configuration, as shown in the sections below.

## Installation Options

### Visual Studio Code & GitHub Copilot

#### Install from Public Feed (Recommended)

In your project, add a `.vscode/mcp.json` file with the following content:

```json
{
  "servers": {
    "ado": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@azure-devops/mcp"],
      "env": {
        "ADO_SERVER_URL": "https://tfs.company.com/DefaultCollection",
        "ADO_PAT": "your-personal-access-token-here"
      }
    }
  }
}
```

Replace `ADO_SERVER_URL` with the URL of your Azure DevOps Server collection and `ADO_PAT` with your Personal Access Token.

Save the file, then click 'Start'.

![start mcp server](../docs/media/start-mcp-server.gif)

In chat, switch to [Agent Mode](https://code.visualstudio.com/blogs/2025/02/24/introducing-copilot-agent-mode).

Click "Select Tools" and choose the available tools.

![configure mcp server tools](../docs/media/configure-mcp-server-tools.gif)

> We strongly recommend creating a `.github/copilot-instructions.md` in your project and copying the contents from this [copilot-instructions.md](../.github/copilot-instructions.md) file. This will enhance your experience using the Azure DevOps MCP Server with GitHub Copilot Chat.

##### Start using it

1. Open GitHub Copilot in VS Code and switch to Agent mode.
2. Start the Azure DevOps MCP Server.
3. The server appears in the tools list.
4. Try prompts like "List ADO projects".

### Visual Studio 2022 & GitHub Copilot

#### Install from Public Feed (Recommended)

Add a `.mcp.json` file to the solution folder with the following content:

```json
{
  "servers": {
    "ado": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@azure-devops/mcp"],
      "env": {
        "ADO_SERVER_URL": "https://tfs.company.com/DefaultCollection",
        "ADO_PAT": "your-personal-access-token-here"
      }
    }
  }
}
```

Replace `ADO_SERVER_URL` with the URL of your Azure DevOps Server collection and `ADO_PAT` with your Personal Access Token.

Save the file.

Open Copilot chat and switch to [Agent Mode](https://learn.microsoft.com/en-us/visualstudio/ide/copilot-agent-mode?view=vs-2022).

Click the "Tools" icon and choose the available tools.

![set tools to use in visual studio 2022](../docs/media/set-tools-from-vs.png)

> We strongly recommend creating a `.github/copilot-instructions.md` in your project and copying the contents from this [copilot-instructions.md](../.github/copilot-instructions.md) file. This will enhance your experience using the Azure DevOps MCP Server with GitHub Copilot Chat.

##### Start using it

> _Prerequisites:_ Visual Studio 2022 v17.14+, Agent mode enabled in Tools > Options > GitHub > Copilot > Copilot Chat.

1. Switch to Agent mode in the Copilot Chat window.
2. Select desired `ado` tools.
3. Try prompts like "List ADO projects".

For more details, see [Visual Studio MCP Servers documentation](https://learn.microsoft.com/en-us/visualstudio/ide/mcp-servers?view=vs-2022).

### Using MCP Server with GitHub Copilot CLI

Use the Copilot CLI to interactively add the MCP server:

```bash
/mcp add
```

Alternatively, create or edit the configuration file `~/.copilot/mcp-config.json` and add:

```json
{
  "mcpServers": {
    "ado": {
      "command": "npx",
      "args": ["-y", "@azure-devops/mcp"],
      "env": {
        "ADO_SERVER_URL": "https://tfs.company.com/DefaultCollection",
        "ADO_PAT": "your-personal-access-token-here"
      },
      "tools": ["*"]
    }
  }
}
```

Replace `ADO_SERVER_URL` and `ADO_PAT` with your collection URL and Personal Access Token.

For more information, see the [Copilot CLI documentation](https://docs.github.com/en/copilot/concepts/agents/about-copilot-cli).

### Using MCP Server with Claude Code

See https://docs.anthropic.com/en/docs/claude-code/mcp for general guidance on adding MCP servers to Claude Code.

For the Azure DevOps MCP Server, use the following command:

```bash
claude mcp add azure-devops \
  -e ADO_SERVER_URL=https://tfs.company.com/DefaultCollection \
  -e ADO_PAT=your-personal-access-token-here \
  -- npx -y @azure-devops/mcp
```

Replace the `ADO_SERVER_URL` and `ADO_PAT` values with your collection URL and Personal Access Token.

### Using MCP Server with Claude Desktop

Open Claude Desktop and navigate to **File > Settings > Developer**. Click **Edit Config**.

![Configuring MCP servers in Claude Desktop](../docs/media/claude-desktop-getting-started-1.png)

Open the configuration file in your preferred editor (e.g., VS Code) and add the following JSON:

```json
{
  "mcpServers": {
    "ado": {
      "command": "npx",
      "args": ["-y", "@azure-devops/mcp"],
      "env": {
        "ADO_SERVER_URL": "https://tfs.company.com/DefaultCollection",
        "ADO_PAT": "your-personal-access-token-here"
      }
    }
  }
}
```

Replace `ADO_SERVER_URL` with your Azure DevOps Server collection URL and `ADO_PAT` with your Personal Access Token. Save the file and perform a hard restart of the Claude app.

Start a new chat, then click the **Search and Tools** icon. The `ado` toolset should now be available.

![ADO tools in Claude Desktop](../docs/media/claude-desktop-getting-started-2.png)

You're ready to start using the Azure DevOps MCP Server in Claude Desktop. Try a simple request such as: `get list of ado projects`.

For additional guidance on Claude Desktop, see the [Quickstart](https://modelcontextprotocol.io/quickstart/user#installing-the-filesystem-server).

### Using MCP Server with Cursor

To integrate the Azure DevOps MCP Server with Cursor, create a `.cursor/mcp.json` file and add the following:

```json
{
  "mcpServers": {
    "ado": {
      "command": "npx",
      "args": ["-y", "@azure-devops/mcp"],
      "env": {
        "ADO_SERVER_URL": "https://tfs.company.com/DefaultCollection",
        "ADO_PAT": "your-personal-access-token-here"
      }
    }
  }
}
```

Replace `ADO_SERVER_URL` and `ADO_PAT` with your collection URL and Personal Access Token.

Save the file, and when Cursor detects the MCP Server, click **Enable**.

![enable mcp server from cursor](../docs/media/enable-mcp-server-from-cursor.png)

You can now use the Azure DevOps MCP Server tools directly in chat.

### Using MCP Server with Opencode

Add the Azure DevOps MCP server to your Opencode config file.

**Config file location:**

- macOS / Linux: `~/.config/opencode/opencode.json`

Add the `azure-devops` entry under the `mcp` key:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "azure-devops": {
      "type": "local",
      "command": ["npx", "-y", "@azure-devops/mcp"],
      "env": {
        "ADO_SERVER_URL": "https://tfs.company.com/DefaultCollection",
        "ADO_PAT": "your-personal-access-token-here"
      },
      "enabled": true
    }
  }
}
```

Replace `ADO_SERVER_URL` and `ADO_PAT` with your collection URL and Personal Access Token.

> **Tip:** Limit loaded tools using domain filtering by appending `-d` flags to the command:
>
> ```json
> "command": ["npx", "-y", "@azure-devops/mcp", "-d", "core", "work", "work-items"]
> ```
>
> Available domains: `core`, `work`, `work-items`, `repositories`, `wiki`, `pipelines`, `search`, `test-plans`

For more on Opencode MCP configuration, see the [Opencode MCP docs](https://opencode.ai/docs/mcp-servers/).

### Using MCP Server with Kilocode

Kilocode supports MCP servers at two levels -- **global** (all workspaces) or **project** (repo-specific).

#### Option A -- Global config

1. Open the Kilocode pane, click the settings icon, then **Agent Behaviour** then **MCP Servers**
2. Click **Edit Global MCP** to open `mcp_settings.json`
3. Add the `azure-devops` entry:

```json
{
  "mcpServers": {
    "azure-devops": {
      "command": "npx",
      "args": ["-y", "@azure-devops/mcp"],
      "env": {
        "ADO_SERVER_URL": "https://tfs.company.com/DefaultCollection",
        "ADO_PAT": "your-personal-access-token-here"
      }
    }
  }
}
```

#### Option B -- Project config

Create `.kilocode/mcp.json` in your project root with the same content as above. This file can be committed to version control to share the setup with your team.

> **Windows users:** Wrap the command for the Windows Command Prompt:
>
> ```json
> {
>   "mcpServers": {
>     "azure-devops": {
>       "command": "cmd",
>       "args": ["/c", "npx", "-y", "@azure-devops/mcp"],
>       "env": {
>         "ADO_SERVER_URL": "https://tfs.company.com/DefaultCollection",
>         "ADO_PAT": "your-personal-access-token-here"
>       }
>     }
>   }
> }
> ```

Replace `ADO_SERVER_URL` and `ADO_PAT` with your collection URL and Personal Access Token.

For more on Kilocode MCP configuration, see the [Kilocode MCP docs](https://kilo.ai/docs/automate/mcp/using-in-kilo-code).

## Install from Source (Dev Mode)

This installation method is recommended for advanced users and contributors who want immediate access to the latest updates from the main branch. It is ideal if you are developing new tools, enhancing existing features, or maintaining a custom fork.

> **Note:** For most users, installing from the public feed is simpler and preferred. Use the source installation only if you need the latest changes or are actively contributing to the project.

### Steps

Clone the repository.

Install dependencies:

```sh
npm install
```

Edit or add `.vscode/mcp.json`:

```json
{
  "servers": {
    "ado": {
      "type": "stdio",
      "command": "mcp-server-azuredevops",
      "args": [],
      "env": {
        "ADO_SERVER_URL": "https://tfs.company.com/DefaultCollection",
        "ADO_PAT": "your-personal-access-token-here"
      }
    }
  }
}
```

Start the Azure DevOps MCP Server.

![start mcp server](../docs/media/start-mcp-server.gif)

In chat, switch to [Agent Mode](https://code.visualstudio.com/blogs/2025/02/24/introducing-copilot-agent-mode).

Click "Select Tools" and choose the available tools.

![configure mcp server tools](../docs/media/configure-mcp-server-tools.gif)

> We strongly recommend creating a `.github/copilot-instructions.md` in your project and copying the contents from this [copilot-instructions.md](../.github/copilot-instructions.md) file. This will help you get the best experience using the Azure DevOps MCP Server in GitHub Copilot Chat.

## Optimizing Your Experience

### Domain Filtering

You can limit the tools loaded by the MCP server by passing `-d` flags with specific domains:

```json
{
  "servers": {
    "ado": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@azure-devops/mcp", "-d", "core", "work", "work-items"],
      "env": {
        "ADO_SERVER_URL": "https://tfs.company.com/DefaultCollection",
        "ADO_PAT": "your-personal-access-token-here"
      }
    }
  }
}
```

Available domains: `core`, `work`, `work-items`, `repositories`, `wiki`, `pipelines`, `search`, `test-plans`

Loading only the domains you need reduces startup time and keeps the tool list focused.
