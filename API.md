# SignOffLink reference

Run `node cli.mjs signofflink < examples/signofflink.json` from this checkout. Send a UTF-8 JSON object to stdin. Exit code 0 indicates a valid result, 1 indicates invalid data and 2 indicates a usage error. Maximum 512 KiB per string and 2 MiB per request line.

| Tool | Required fields | Result |
|---|---|---|
| `signofflink` | `snapshot` | Latest review state, version number, stage count and number of replies on this version |

**SignOffLink.** Pass the complete saved JSON as a string. A successful result reports waiting, changes or approved for the latest version. Up to three stages and 30 versions are supported. Internal hashes can detect inconsistent revisions and replies. Anyone able to rewrite the file could recompute them. Results cannot establish identity, prevent deletion or serve as legal proof of consent.

Wrap a local browser export for the CLI.

```sh
node -e "process.stdout.write(JSON.stringify({snapshot:require('node:fs').readFileSync(0,'utf8')}))" < review.json | node cli.mjs signofflink
```

## Stdio MCP

Configure the client to start the server using an absolute path. For clients using an mcpServers object, adapt this example.

```json
{
  "mcpServers": {
    "signofflink": {
      "command": "node",
      "args": ["/absolute/path/to/server.mjs"]
    }
  }
}
```

For Codex TOML configuration, use the equivalent entry.

```toml
[mcp_servers.signofflink]
command = "node"
args = ["/absolute/path/to/server.mjs"]
```

The client sends newline-delimited JSON-RPC 2.0 over stdio. Initialize, send notifications/initialized, then use tools/list and tools/call. The server supports ping and a read-only tool subset for 2025-11-25, 2025-06-18, 2025-03-26 and 2024-11-05. Send one message per line. Tool names and arguments match the CLI. Results use text content with serialized JSON and include structuredContent for 2025-06-18 and later. Check isError before consuming a result.

Inputs stay in memory. Use only authorized, non-sensitive test data with agents and keep credentials out of requests.
