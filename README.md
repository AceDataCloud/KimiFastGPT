# Ace Data Cloud Kimi K3 for FastGPT

![Kimi K3](logo.png)

Add a Kimi K3 text completion to a FastGPT workflow with its own Ace Data Cloud application key. The tool sends one prompt to `/kimi/chat/completions` with a 2048-token response cap. [API contract](https://docs.acedata.cloud/openapi/kimi.json)

## Quick start

1. Install the plugin and configure an application key with access to the Kimi endpoint. [Applications](https://platform.acedata.cloud/console/applications)
2. Add **Ace Data Cloud Kimi K3** to a workflow. Enter one prompt of up to 8000 characters or connect text from an earlier node, then enable **Confirm billable request**.
3. Run the node once and use **Answer text** downstream. Separate outputs report the requested model, API model, finish reason, token counts, and trace ID. A `length` finish reason indicates that the completion reached its response limit.

Each invocation is stateless. After a timeout, check the original application request before retrying. [Privacy](PRIVACY.md)

## Development

Use Node.js 22+ and pnpm 10. Run `pnpm install --frozen-lockfile`, `pnpm test`, `pnpm run type-check`, `pnpm run build`, `pnpm run check`, and `pnpm run pack`. The tests use fixtures. [Apache 2.0 license](LICENSE) · [Kimi product artwork](https://cdn.acedata.cloud/57ebgy.png)
