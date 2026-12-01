# Banner & Booth developer tools

Search the Banner & Booth trade show display catalog, plan a booth around your budget and show date, and check print artwork from your terminal or agent.

## Claude Code plugin

Run these in Claude Code after the repository is available on GitHub.

```text
/plugin marketplace add bannerandbooth/bannerandbooth
/plugin install bannerbooth@bannerandbooth
```

Then run `/reload-plugins` and use `/bannerbooth:trade-show-booth-planner` or `/bannerbooth:print-artwork-preflight`. The plugin includes the Banner & Booth MCP connection and an ordering skill. Confirm live order details and total with the buyer before creating an order, uploading artwork or approving a proof.

## CLI

Requires Node.js 18 or later. Run the hosted release with npm's `npx` launcher.

```sh
npx -y https://mcp.bannerandbooth.com/cli/bannerbooth-1.1.1.tgz search "retractable" --limit 3 --json
```

The source is in [`cli/`](cli/). Run `node cli/bannerbooth.mjs --help` from a checkout to see all commands. [`examples/`](examples/) includes read-only CLI and HTTP examples.

## MCP and Agent Skills

- Streamable HTTP endpoint `https://mcp.bannerandbooth.com/mcp`
- Read-only endpoint `https://mcp.bannerandbooth.com/mcp/readonly`
- [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.bannerandbooth%2Fmcp/versions/latest) and [server manifest](server.json)
- [API and MCP documentation](https://docs.bannerandbooth.com)

Install the three skills on their own with `npx skills add bannerandbooth/bannerandbooth` once the repository is public.

Use [support@bannerandbooth.com](mailto:support@bannerandbooth.com) for questions about the API or a product.
