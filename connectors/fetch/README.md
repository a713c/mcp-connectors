# Fetch

Reads a web page and gives the AI its text.

**What it can reach:** Any web address from your Mac, including localhost and your home network. The AI chooses the address, so it can put what it knows into it.

**Version:** mcp-server-fetch 2026.11.27 (PyPI, run with uv's uvx), pinned. It is downloaded the first time it starts (with its own dependencies; uv may also download a Python of its own if the Mac's is too old), so the first start can take a minute.

**Made by:** Anthropic's MCP reference servers. Source: https://github.com/modelcontextprotocol/servers/tree/main/src/fetch

**Note:** Installed together with Filesystem, a web page the AI reads could ask it to send your files somewhere: only use both when you trust what it reads.

Gauntlith's check reads this folder's two files, not the package that is downloaded when the server first starts. Trust rests on the pinned version and on who publishes it.
