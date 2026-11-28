# MCP connectors

Ready, version-pinned setup entries for well-known MCP servers, written by A713C for the Gauntlith launcher. Each folder holds one `.mcp.json` and a short README.

| Connector | What it does | What it can reach |
|---|---|---|
| [Time](connectors/time) | Gives the current time and converts between time zones. | Built to need nothing: its tools don't use your files or the network. |
| [Sequential Thinking](connectors/sequential-thinking) | Helps the AI work through a problem step by step. | Built to need nothing: its tools don't use your files or the network. |
| [Fetch](connectors/fetch) | Reads a web page and gives the AI its text. | Any web address from your Mac, including localhost and your home network. |
| [Context7](connectors/context7) | Looks up current documentation for code libraries. | Your question leaves your Mac for Upstash: the library name and the question are sent to Upstash's Context7 service. |
| [Memory](connectors/memory) | Remembers facts between chats. | One file on your Mac (in Gauntlith's folder under Application Support), as plain text. |
| [Filesystem](connectors/filesystem) | Reads, writes, moves and searches files. | Is given the folder you pick, and can read and change the files in it, hidden files such as .env included. |
| [Git](connectors/git) | Reads history and diffs, and makes commits, branches and checkouts in one repository. | Is given the repository you pick, and can read it and change it (commit, reset, checkout). |
| [DeepWiki](connectors/deepwiki) | Answers questions about public GitHub projects. | Runs on another company's server: what you ask is sent to mcp.deepwiki.com. |

Node (for `npx`) or uv (for `uvx`) must be installed for the ones that run on your Mac. DeepWiki runs on another company's server instead; Gauntlith reaches it through its own bridge on your Mac.

This is what each server is built to do. Gauntlith can't limit it once it starts.

Gauntlith's check reads this folder's two files, not the package that is downloaded when the server first starts. Trust rests on the pinned version and on who publishes it.
