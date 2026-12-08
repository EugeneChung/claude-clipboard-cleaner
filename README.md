# Claude Clipboard Cleaner

macOS MenuBar app that automatically cleans Claude Code terminal output when you copy it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/demo-dark.png">
  <img src="docs/demo-light.png" alt="Demo">
</picture>

When you copy text from Claude Code's terminal, it comes with trailing space padding and leading 2-space indentation. This app detects that pattern and strips it automatically — so your paste is always clean.

## Install

```bash
brew install --cask esc5221/tap/claude-clipboard-cleaner
```

Or download the DMG from [Releases](https://github.com/esc5221/claude-clipboard-cleaner/releases).

## Usage

Launch the app — it sits in your menu bar as **⌘C**. That's it.

- Clipboard is monitored automatically (0.3s polling)
- Icon flashes **✓** when a clean happens
- Click the menu bar icon for Enable/Disable, Launch at Login, and clean count

## How it works

**Two independent detection paths:**
- **Trailing space padding** — terminal copy pads lines to fixed width with spaces. If 50%+ of lines have ≥3 trailing spaces, it strips them.
- **Leading 2-space pattern** — Claude response text uses consistent 2-space indent. If 60%+ of lines match, it strips the indent.

**Box-drawing tables** become markdown pipe tables with aligned columns, so the same copy reads as a table in plain text, renders as a table in markdown (GitHub, Notion, Obsidian), and lines up in a Slack code block:

```
┌────────┬────────┬───────┐
│ metric │ before │ after │
├────────┼────────┼───────┤
│ p50    │ 12ms   │ 9ms   │
├────────┼────────┼───────┤
│ p99    │ 80ms   │ 41ms  │
└────────┴────────┴───────┘
```

```
| metric | before | after |
|--------|--------|-------|
| p50    | 12ms   | 9ms   |
| p99    | 80ms   | 41ms  |
```

- Columns are padded by display width (CJK = 2 columns); `|` inside a cell becomes `\|`
- Cells wrapped onto several lines are merged back into one row
- A copy that starts mid-table has no header row, so only the row lines are emitted
- Single-column frames such as the welcome box, and tables inside ``` code blocks, are left unchanged
- Tables are converted even when neither detection path matches; the rest of the text is then left as copied
- Slack does not render pasted pipe tables; open a code block (```) in the composer before pasting to keep the columns aligned

## Build from source

```bash
git clone https://github.com/esc5221/claude-clipboard-cleaner.git
cd claude-clipboard-cleaner
./build.sh
open "build/Claude Clipboard Cleaner.app"
```

## Test

```bash
./test.sh
```

## Requirements

- macOS 13.0+ (Ventura)
- Apple Silicon (arm64)

## License

MIT
