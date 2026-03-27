# google-flights-mcp

An MCP server that wraps the [fast-flights](https://github.com/AWeirdDev/flights) library to search Google Flights directly from Claude. Uses local fetch mode, so all web requests happen on your machine.

I'm using this to plan my 2026 sabbatical and will be improving it as I go.

## Tools

- **search_flights** - one-way or round-trip flights between two airports
- **search_multi_city** - multi-city itineraries with multiple stops

## Installation

### Claude Code

```bash
git clone https://github.com/dhruvbansal/google-flights-mcp.git
cd google-flights-mcp
uv sync
```

Then add the server to Claude Code:

```bash
claude mcp add google-flights -- uv run --directory /path/to/google-flights-mcp python server.py
```

### Claude Desktop / Cowork

Clone and install as above, then add to your `claude_desktop_config.json` (on macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "google-flights": {
      "command": "uv",
      "args": ["run", "--directory", "/path/to/google-flights-mcp", "python", "server.py"]
    }
  }
}
```

Restart Claude Desktop. The server automatically bridges into Cowork via the Desktop SDK layer.

### MCP Inspector

```bash
uv run fastmcp dev server.py
```

## Contributing

PRs welcome! If you have ideas for new features, better output formatting, or additional search parameters, feel free to open a pull request.

## License

[MIT](LICENSE)
