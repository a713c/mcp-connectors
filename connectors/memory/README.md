# Memory

Remembers facts between chats.

**What it can reach:** One file on your Mac (in Gauntlith's folder under Application Support), as plain text. Built to use no network.

**Version:** @modelcontextprotocol/server-memory 2.2.2 (npm, run with Node's npx), pinned. It is downloaded the first time it starts (with its own dependencies), so the first start can take a minute.

**Made by:** Anthropic's MCP reference servers. Source: https://github.com/modelcontextprotocol/servers/tree/main/src/memory

**Note:** What a chat says can be kept here and come back in later chats, including text from a web page the AI read.

Gauntlith's check reads this folder's two files, not the package that is downloaded when the server first starts. Trust rests on the pinned version and on who publishes it.
