# Claude Clipboard Cleaner

macOS MenuBar app that automatically cleans Claude Code terminal output when you copy it.

Fork of [esc5221/claude-clipboard-cleaner](https://github.com/esc5221/claude-clipboard-cleaner) that also converts box-drawing tables to markdown pipe tables, so a table copied from Claude Code pastes into Slack as a native table.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/demo-dark.png">
  <img src="docs/demo-light.png" alt="Demo">
</picture>

When you copy text from Claude Code's terminal, it comes with trailing space padding and leading 2-space indentation. This app detects that pattern and strips it automatically — so your paste is always clean.

## Install

Download the DMG from [Releases](https://github.com/EugeneChung/claude-clipboard-cleaner/releases) and drag the app to `/Applications`.

The DMG is ad-hoc signed, not notarized, so macOS blocks the first launch. Clear the quarantine flag once:

```bash
xattr -dr com.apple.quarantine "/Applications/Claude Clipboard Cleaner.app"
```

## Usage

Launch the app — it sits in your menu bar as **⌘C**. That's it.

- Clipboard is monitored automatically (0.3s polling)
- Icon flashes **✓** when a clean happens
- Click the menu bar icon for Enable/Disable, Launch at Login, and clean count

## How it works

**Two independent detection paths:**
- **Trailing space padding** — terminal copy pads lines to fixed width with spaces. If 50%+ of lines have ≥3 trailing spaces, it strips them.
- **Leading 2-space pattern** — Claude response text uses consistent 2-space indent. If 60%+ of lines match, it strips the indent.

**Box-drawing tables** become markdown pipe tables with aligned columns, so the same copy reads as a table in plain text, renders as a table in markdown (GitHub, Notion, Obsidian), and becomes a native table when pasted into Slack (see [Tables in Slack](#tables-in-slack)):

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

## Tables in Slack

Copy a table from Claude Code, paste it into the Slack composer, and Slack turns it into a native table.

Copied from Claude Code:

```
  ┌─────────────┬─────────────────────────────────────────┬─────────────────────────────────────┐
  │ 항목        │ 값                                      │ 비고                                │
  ├─────────────┼─────────────────────────────────────────┼─────────────────────────────────────┤
  │ 버전        │ v1.1.0                                  │ 개인 repo의 Latest 릴리즈           │
  ├─────────────┼─────────────────────────────────────────┼─────────────────────────────────────┤
  │ DMG 크기    │ 2.4MB                                   │ ad-hoc 서명만 했고 공증은 하지 않음 │
  ├─────────────┼─────────────────────────────────────────┼─────────────────────────────────────┤
  │ 테스트      │ 118 통과, 0 실패                        │ ./test.sh 실행 결과                 │
  ├─────────────┼─────────────────────────────────────────┼─────────────────────────────────────┤
  │ 파이프 문자 │ a | b                                   │ 셀 안의 | 이스케이프 확인용         │
  ├─────────────┼─────────────────────────────────────────┼─────────────────────────────────────┤
  │ 긴 설명     │ 이 셀은 일부러 길게 썼습니다. 터미널    │                                     │
  │             │ 폭이 좁으면 Claude Code가 이 셀을 여러  │                                     │
  │             │ 줄로 나눠 그리고, 클리너는 나뉜 줄을 한 │                                     │
  │             │ 행으로 다시 합쳐야 합니다               │                                     │
  ├─────────────┼─────────────────────────────────────────┼─────────────────────────────────────┤
  │ 빈 칸 확인  │                                         │ 가운데 셀이 비어 있음               │
  └─────────────┴─────────────────────────────────────────┴─────────────────────────────────────┘
```

Pasted into Slack:

<img src="docs/slack-table.png" alt="Slack composer showing the pasted copy as a native table titled 항목, 값, 비고" width="618">

<details>
<summary>Clipboard text after conversion</summary>

```
| 항목        | 값                                                                                                                                            | 비고                                |
|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------|
| 버전        | v1.1.0                                                                                                                                        | 개인 repo의 Latest 릴리즈           |
| DMG 크기    | 2.4MB                                                                                                                                         | ad-hoc 서명만 했고 공증은 하지 않음 |
| 테스트      | 118 통과, 0 실패                                                                                                                              | ./test.sh 실행 결과                 |
| 파이프 문자 | a \| b                                                                                                                                        | 셀 안의 \| 이스케이프 확인용        |
| 긴 설명     | 이 셀은 일부러 길게 썼습니다. 터미널 폭이 좁으면 Claude Code가 이 셀을 여러 줄로 나눠 그리고, 클리너는 나뉜 줄을 한 행으로 다시 합쳐야 합니다 |                                     |
| 빈 칸 확인  |                                                                                                                                               | 가운데 셀이 비어 있음               |
```

</details>

## Build from source

```bash
git clone https://github.com/EugeneChung/claude-clipboard-cleaner.git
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
