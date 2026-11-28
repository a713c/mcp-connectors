# MCP connectors

Ready, version-pinned setup entries for well-known MCP servers, written by A713C for the Gauntlith launcher. Each folder holds one `.mcp.json` and a short README.

| Connector | What it does | What it can reach |
|---|---|---|
| [Time](connectors/time) | Gives the current time and converts between time zones. | Nothing: no files, no network. |
| [Sequential Thinking](connectors/sequential-thinking) | Helps the AI work through a problem step by step. | Nothing: no files, no network. |
| [Fetch](connectors/fetch) | Reads a web page and gives the AI its text. | Any web address from your Mac, including localhost and your home network. |
| [Context7](connectors/context7) | Looks up current documentation for code libraries. | Your question leaves your Mac for Upstash: the library name and the question are sent to Upstash's Context7 service. |
| [Memory](connectors/memory) | Remembers facts between chats. | One file on your Mac (in Gauntlith's folder under Application Support), as plain text. |
| [Filesystem](connectors/filesystem) | Reads, writes, moves and searches files. | Only the folder you pick when you install it (your whole home folder, Library and other broad folders are refused). |
| [Git](connectors/git) | Reads history and diffs, and makes commits, branches and checkouts in one repository. | Only the repository you pick when you install it. |

Node (for `npx`) or uv (for `uvx`) must be installed. Every server runs on your own Mac.

Gauntlith's check reads this folder's two files, not the package that is downloaded when the server first starts. Trust rests on the pinned version and on who publishes it.
