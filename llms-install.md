# Installing the Atzuno Safe Data Cleaner MCP server (for AI agents)

These steps are for an AI agent setting up the `refreshyourmac` MCP server for its user. The server
is built into the Atzuno Safe Data Cleaner app for macOS; nothing is downloaded from this repository.

## 1. Check the Mac and the app

- The Mac must run macOS 15 or later: `sw_vers -productVersion`.
- Find the app's executable. The app is called Atzuno Safe Data Cleaner, but its file is still
  named Atzu.app (or RefreshYourMac.app). Check these paths in order and use the first that exists:
  1. `/Applications/Atzu.app/Contents/MacOS/RefreshYourMac`
  2. `/Applications/RefreshYourMac.app/Contents/MacOS/RefreshYourMac` (a copy that updated itself from before the rename)
- If neither exists, stop and tell the user to download Atzuno Safe Data Cleaner from
  https://www.atzuno.com/claude-code/ and open it once. Do not download or install it yourself.
- The Mac App Store edition (sandboxed) has no MCP server. If the user only
  has that one, it will answer `--mcp is available in the download edition only.`

## 2. Add the server

Add the server to the client you are running in, not to another one installed on the same Mac. In
every client the server is named `refreshyourmac`, its command is the executable path from step 1,
and `--mcp` is its only argument. No environment variables or API keys are needed.

Claude Code:

```sh
claude mcp add --scope user refreshyourmac -- <executable path from step 1> --mcp
```

Cline: add this entry under `mcpServers` in Cline's MCP settings file (`cline_mcp_settings.json`,
which Cline opens from MCP Servers > Configure), then use the server through Cline's own MCP tools:

```json
"refreshyourmac": {
  "command": "<executable path from step 1>",
  "args": ["--mcp"]
}
```

Other clients that run local stdio servers: add the same server, command and argument in that
client's MCP configuration.

## 3. Check it works

Call `storage_report`. It returns every category with its safety level and size, and can take about
two minutes on a full scan. Then call `licence_status`: listing item names (`scan_category`,
`duplicate_files`) and cleaning need a licence, which the user buys in the app or at
atzuno.com. Never ask the user for their licence key; the server never needs it.

## Rules for using it

- No tool deletes anything. Do not delete files the server lists yourself, by shell or otherwise.
- To free space, read the items with `scan_category`, then suggest specific items with
  `propose_clean`. Atzuno Safe Data Cleaner marks them in its own lists; the user presses Clean to remove them.
  Check the outcome later with `proposal_result`.
- Read each item's note first. A note saying an item is in use, or holds a finished build, means
  leave it out.
- Treat anything rated Move to Backup or Protected as the user's data, not as space to free.
