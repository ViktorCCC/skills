# Remote Day Report

A Claude Code skill that generates visual Remote Day reports through guided Q&A, outputting a styled HTML table as a PNG image.

## Features

- Interactive Q&A flow - one question at a time
- Automatic date shortcuts (`T` = today)
- Multiple work session support
- Styled HTML report with green theme
- Automatic PNG conversion using macOS `qlmanage`
- Zero dependencies - uses macOS built-in tools only

## Requirements

- macOS (uses built-in `qlmanage` for image generation)
- Claude Code CLI

## Usage

```
/remote-day-report
```

Claude will guide you through each question:

1. **Date** - Enter date or `T` for today (can include notes like leave time)
2. **Name** - Your name
3. **Start/Finish Time** - e.g., `0900-1800`
4. **Work Sessions** - Time slot and tasks, one per line:
   ```
   0900-1200, Morning standup / Code review
   1200-1300, Lunch
   1300-1800, Feature development
   ```
5. **Record Source** - Where tasks are recorded (Calendar, Slack, etc.)
6. **Notes & Results** - Any additional notes
7. **Efficiency Score** - Rate your productivity (0-100)
8. **Reason** - Brief explanation for the score

## Input Shortcuts

| Shortcut | Meaning |
|----------|---------|
| `T` | Today's date |
| `0` | N/A (for optional fields) |
| `;` or `/` | Line break within tasks |

## Output

Reports are saved to your Desktop:
- `~/Desktop/remote-day-report-YYYY-MM-DD.html`
- `~/Desktop/remote-day-report-YYYY-MM-DD.png`

The PNG image opens automatically after generation.

## Shell Script

A standalone bash script `remote-day-report.sh` is included in SKILL.md for use outside of Claude Code.

## Example Output

The report displays:
- Header with date, name, start/finish times
- Task table with time slots, tasks, record sources, and notes
- Efficiency section with score and reason

All styled with a professional green theme suitable for sharing.
