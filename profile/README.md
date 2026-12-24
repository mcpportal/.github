<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mcpportal/.github/main/media/banner-dark.png">
  <img src="https://raw.githubusercontent.com/mcpportal/.github/main/media/banner-light.png" width="100%" alt="Switch agents. Not context.">
</picture>

**MCP Portal is a shared workspace for your AI agents.** We are building it so that you set up tools, memory, skills and projects once, then use them from Claude Code, Codex, Cursor and other MCP clients.

> [!NOTE]
> MCP Portal is in development, and the hosted server is not open yet. The command line client is public. Today it signs an agent in, adds the connection and checks it with a test tool.

### Connect an agent

```sh
npx -y @mcpportal/cli connect codex --gateway https://your-portal.example/mcp
```

1. Your browser opens. You sign in and choose a workspace.
2. The terminal shows the exact change to the agent's settings and waits for your answer.
3. The command saves a copy of the old file and calls a test tool through the new connection.

Your other servers stay as they are. The sign-in is kept in the system keychain, never in the agent's settings. To revoke only this connection, run `npx -y @mcpportal/cli logout --profile codex`.

Run `npx -y @mcpportal/cli connect` to see every supported client.

The client runs on macOS, Linux and Windows. [See the package on npm](https://www.npmjs.com/package/@mcpportal/cli).

The names of other products belong to their owners. MCP Portal is not affiliated with them.
