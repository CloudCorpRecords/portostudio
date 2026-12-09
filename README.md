# portostudio

Porto photo studio catalogue: published packages, prices and free-slot availability. portostudio is a local forwarding client for the hosted MCP service at mcp.filipesantosfotografia.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`list_services`** — Returns Filipe Santos Fotografia's public catalog with prices: studio portrait and family packages, studio rental, add-ons, corporate photo/video and extras, wedding collections and price range, baptism packages, photobooth / 360 videobooth / AI caricature mirror packages, studio events, other se...
- **`get_studio_slots`** — Lists free start times at Estúdio 266 for a bookable package between two dates (max 21 days). Required: `package`, `from_date`, `to_date`.
- **`check_event_date`** — Checks whether the studio can still take an event on a given date (weddings, baptisms, corporate events and other on-location work; the studio has two teams). Required: `date`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/portostudio mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "portostudio": {
      "command": "npx",
      "args": ["-y", "@reneturcios/portostudio", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/portostudio
docker run --rm ghcr.io/cloudcorprecords/portostudio list_services '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
portostudio list_services '{}'
portostudio get_studio_slots '{"package":"base","from_date":"test from date","to_date":"test to date"}'
portostudio --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `PORTOSTUDIO_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://mcp.filipesantosfotografia.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so portostudio sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `portostudio error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 3 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
