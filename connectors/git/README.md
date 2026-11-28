# Git

Reads history and diffs, and makes commits, branches and checkouts in one repository.

**What it can reach:** Is given the repository you pick, and can read it and change it (commit, reset, checkout).

**Version:** mcp-server-git 2026.11.27 (PyPI, run with uv's uvx), pinned. It is downloaded the first time it starts (with its own dependencies; uv may also download a Python of its own if the Mac's is too old), so the first start can take a minute.

**Made by:** Anthropic's MCP reference servers. Source: https://github.com/modelcontextprotocol/servers/tree/main/src/git

Gauntlith's check reads this folder's two files, not the package that is downloaded when the server first starts. Trust rests on the pinned version and on who publishes it.
