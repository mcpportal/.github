<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mcpportal/.github/main/media/banner-dark.png">
  <img src="https://raw.githubusercontent.com/mcpportal/.github/main/media/banner-light.png" width="100%" alt="Switch agents. Not context.">
</picture>

**Your tools, memory, skills and projects, connected across the AI agents you use.** Set them up once in MCP Portal, then switch between Claude Code, Codex, Cursor and other MCP clients without starting over.

### Install

| | |
| :--- | :--- |
| **Homebrew** · macOS, Linux | `brew install mcpportal/tap/mcpportal` |
| **winget** · Windows | `winget install --id MCPPortal.CLI` |
| **curl** · macOS, Linux | `curl -fsSL https://mcpportal.link/install.sh \| sh` |
| **npm** · any system with Node.js | `npm install -g @mcpportal/cli` |

### Connect an agent

```sh
mcpportal connect
```

1. Choose your agent from the list.
2. Your browser opens. You sign in and choose a workspace.
3. The terminal shows the exact change to the agent's settings and waits for your answer.
4. Portal answers a test call, and the agent is ready to use.

Your other servers stay as they are. The sign-in is kept in the system keychain, never in the agent's settings. If you already know the agent, name it: `mcpportal connect cursor`.

### What your agents share

| | |
| :--- | :--- |
| **Tools** | Add an MCP server by its address or run one from a GitHub repository. |
| **Memory** | Save a fact once for the agents allowed to see it. Check where it came from, edit it or export it. |
| **Skills** | Write instructions once, look inside a skill before you install it and choose when agents may use it. |
| **Projects** | Keep the tools, memory and skills of one project together. |

You decide what each agent may do: allow a call, ask you first or deny it. The activity history shows who called which tool and when, without the contents of the call. You can disconnect one agent and leave the others working.

MCP Portal is commercial software, and its source code is not public. The names of other products belong to their owners. MCP Portal is not affiliated with them.
