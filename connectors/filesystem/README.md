# Filesystem

Reads, writes, moves and searches files.

**What it can reach:** Is given the folder you pick, and can read and change the files in it, hidden files such as .env included. Your whole home folder, Library, folders outside your home or an external drive, and folders where keys and passwords live can't be picked.

**Version:** @modelcontextprotocol/server-filesystem 2.4.1 (npm, run with Node's npx), pinned. It is downloaded the first time it starts (with its own dependencies), so the first start can take a minute.

**Made by:** Anthropic's MCP reference servers. Source: https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem

Gauntlith's check reads this folder's two files, not the package that is downloaded when the server first starts. Trust rests on the pinned version and on who publishes it.
