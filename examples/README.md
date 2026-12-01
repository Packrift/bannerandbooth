# Read-only examples

Run these commands from the repository root.

```sh
node cli/bannerbooth.mjs search retractable --limit 3 --json
node cli/bannerbooth.mjs plan --size 10x10 --budget 1500 --json
```

The same catalog search over HTTP:

```sh
curl --fail --silent --show-error 'https://api.bannerandbooth.com/v1/products?q=retractable&limit=3'
```

Inspect your own artwork locally with `node cli/bannerbooth.mjs inspect ./artwork.pdf --json`. For a template-specific check, find the product's SKU via catalog search, then use `node cli/bannerbooth.mjs preflight ./artwork.pdf --sku YOUR_SKU --json`. The preflight command sends artwork measurements to the API and keeps the file on your device.
