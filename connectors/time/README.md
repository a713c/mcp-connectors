# Time

Gives the current time and converts between time zones.

**What it can reach:** Built to need nothing: its tools don't use your files or the network.

**Version:** mcp-server-time 2026.11.27 (PyPI, run with uv's uvx), pinned. It is downloaded the first time it starts (with its own dependencies; uv may also download a Python of its own if the Mac's is too old), so the first start can take a minute.

**Made by:** Anthropic's MCP reference servers. Source: https://github.com/modelcontextprotocol/servers/tree/main/src/time

Gauntlith's check reads this folder's two files, not the package that is downloaded when the server first starts. Trust rests on the pinned version and on who publishes it.
