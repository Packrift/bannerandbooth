# Banner & Booth developer tools

Search the Banner & Booth trade show display catalog, plan a booth around your budget and show date, and check print artwork from your terminal or agent.

## Claude Code plugin

Run these in Claude Code.

```text
/plugin marketplace add bannerandbooth/bannerandbooth
/plugin install bannerbooth@bannerandbooth
```

Then run `/reload-plugins` and use `/bannerbooth:trade-show-booth-planner` or `/bannerbooth:print-artwork-preflight`. The plugin includes the Banner & Booth MCP connection and an ordering skill. Confirm live order details and total with the buyer before creating an order, uploading artwork or approving a proof.

## CLI

Requires Node.js 18 or later.

```sh
npx bannerbooth search "retractable" --limit 3 --json
```

Find the release on [npm](https://www.npmjs.com/package/bannerbooth) or use the [hosted tarball](https://mcp.bannerandbooth.com/cli/bannerbooth-1.1.1.tgz) with `npx`. The source is in [`cli/`](cli/). Run `npx bannerbooth --help` for all commands. [`examples/`](examples/) includes read-only CLI and HTTP examples.

## MCP and Agent Skills

- Streamable HTTP endpoint `https://mcp.bannerandbooth.com/mcp`
- Read-only endpoint `https://mcp.bannerandbooth.com/mcp/readonly`
- [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.bannerandbooth%2Fmcp/versions/latest) and [server manifest](server.json)
- [API and MCP documentation](https://docs.bannerandbooth.com)

Install the three skills on their own with `npx skills add bannerandbooth/bannerandbooth`.

Use [support@bannerandbooth.com](mailto:support@bannerandbooth.com) for questions about the API or a product.
