# bannerbooth

Zero-dependency Node.js 18+ CLI for [Banner & Booth](https://bannerandbooth.com) trade show displays.

```sh
npx bannerbooth search retractable --limit 3 --json
npx bannerbooth plan --size 10x10 --budget 1500 --json
npx bannerbooth inspect ./artwork.pdf --json
```

Use `npx bannerbooth --help` for the full command list and `npx bannerbooth schema` for machine-readable inputs. `preflight` inspects artwork locally and sends only its measurements for a template check. Use `order upload` when the buyer has approved uploading the file for an order.

The CLI can also bridge to Banner & Booth's MCP server over stdio. Use `npx -y bannerbooth mcp` as the command and arguments in your MCP client.

[Developer documentation](https://docs.bannerandbooth.com) · [Source code](https://github.com/bannerandbooth/bannerandbooth)
