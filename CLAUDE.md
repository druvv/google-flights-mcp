# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A Google Flights MCP (Model Context Protocol) server built with FastMCP and the `fast-flights` library. Exposes two tools: `search_flights` (one-way/round-trip) and `search_multi_city`.

## Development Commands

```bash
# Install dependencies
uv sync

# Run the server (stdio transport)
uv run python server.py

# Test with MCP Inspector
uv run fastmcp dev server.py
```

## Dependencies

- **fastmcp**: MCP server framework
- **fast-flights[local]**: Google Flights scraper with local fetch mode (uses bundled browser)

Python 3.12, managed via uv.

## Claude Desktop Integration

Configured in `~/Library/Application Support/Claude/claude_desktop_config.json` as a stdio server using `uv run --directory <project-path> python server.py`. Auto-bridges into Cowork via the Desktop SDK layer.
