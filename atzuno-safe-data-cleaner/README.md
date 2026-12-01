# Atzuno Safe Data Cleaner for Claude

Ask Claude what is taking space on your Mac and what you can safely remove. This plugin connects
Claude to [Atzuno Safe Data Cleaner](https://www.atzuno.com/claude-code/), a Mac storage cleaner
that rates everything it finds by what removing it costs: **Safe to Remove**, **Review**, **Move
to Backup** or **Protected**.

Claude reads the app's scan and its note on each item, then suggests specific items to clean. The
app marks them in its own lists. Nothing is cleaned until you press Clean in the app.

## What you need

- A Mac with macOS 15 or later. The plugin doesn't work on Windows or Linux.
- **Atzuno Safe Data Cleaner 1.5 or later, the download from
  [atzuno.com](https://www.atzuno.com/claude-code/)**, installed in your Applications folder and
  opened once. The Mac App Store edition can't be used. Its sandbox lets it see too little of the
  disk.
- A licence to see item names and to clean: $24.99 once, or $14.99 a year with the first 7 days
  free. The storage report works without one. No account is needed.

## Install

In Claude Code, add Caddora's marketplace once, then install the plugin:

```
/plugin marketplace add mactifosi/refreshyourmac-mcp
/plugin install atzuno-safe-data-cleaner@caddora
```

## What the plugin runs

The plugin contains no server of its own and downloads nothing. Its one script,
[bin/atzuno-mcp](bin/atzuno-mcp), starts the server built into the app you installed:
`/Applications/Atzu.app/Contents/MacOS/RefreshYourMac --mcp`, or the same file in
`RefreshYourMac.app` for a copy that updated itself from the app's old name. If neither is there,
it stops and says where to download the app.

## Tools

| Tool | What it does |
|---|---|
| `storage_report` | Every category the app measures: safety level, size and item count. A full scan takes about two minutes. |
| `scan_category` | One category's items, largest first, with the app's note on each (needs a licence). |
| `scheduled_clean_plan` | The automatic clean's schedule and what a run would clean or skip now. |
| `duplicate_files` | Sets of identical files and what removing the extra copies would free (needs a licence). |
| `memory_users` | What is using memory, by app, and whether each can be quit. |
| `running_now` | Swap in use, and simulators and log watchers still running. |
| `maintenance_tasks` | The maintenance tasks the app offers. Runs nothing. |
| `licence_status` | Whether this Mac's copy can clean. Never the licence key. |
| `propose_clean` | Marks suggested items in the app's lists. Deletes nothing. |
| `proposal_result` | What happened to an earlier suggestion: cleaned, cancelled or still waiting. |

Every tool except `propose_clean` only reads. Items rated Move to Backup or Protected, such as a
Photos library, can't be suggested.

## Privacy

The app answers Claude on your Mac and sends nothing over the network itself. Claude sends what it
reads, including the file names and paths it asks about, to Anthropic under Anthropic's terms. Your
licence key is never sent. Details: https://www.atzuno.com/privacy/

## Support

https://www.atzuno.com/support/ or hello@caddora.ie

Claude is made by Anthropic. Atzuno Safe Data Cleaner is made by Caddora in Ireland and is not
affiliated with Anthropic. The plugin's files are under the MIT licence; the app has its own terms.
