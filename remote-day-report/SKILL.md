---
name: remote-day-report
description: "Use when user wants to create a Remote Day report, fill out remote work summary, or generate a work-from-home daily report with efficiency rating"
---

# Remote Day Report

Generate a visual Remote Day report through guided Q&A, outputting a styled HTML table as a PNG image.

## Setup

需求：
- macOS（使用內建 `qlmanage` 生成圖片）

無需額外安裝套件。

## How to Execute

```
/remote-day-report
```

Claude will guide you through each question interactively, then generate the report.

## Shell Script: remote-day-report.sh

```bash
#!/bin/bash
# Remote Day Report Generator (qlmanage version)
# 快速生成 Remote Day HTML 報告，使用 macOS qlmanage 生成圖片

set -e

# Colors
GREEN='\033[0;32m'
CYAN='\033[0;36m'
NC='\033[0m' # No Color

echo -e "${GREEN}=== Remote Day Report ===${NC}\n"

# 1. Ask Date
echo -e "${CYAN}請問日期是？（輸入 T 代表今天，可包含備註如：2026/04/14（09:00-15:00生理假））${NC}"
read -r DATE_INPUT
if [[ "$DATE_INPUT" =~ ^[Tt]$ ]]; then
    DATE=$(date +"%Y/%m/%d")
else
    DATE="$DATE_INPUT"
fi

# 2. Ask Name
echo -e "\n${CYAN}請問你的名字是？${NC}"
read -r NAME

# 3. Ask Start/Finish Time
echo -e "\n${CYAN}請問開始時間和結束時間是？（例如：0900-1800）${NC}"
read -r TIME_RANGE
START_TIME=$(echo "$TIME_RANGE" | cut -d'-' -f1)
FINISH_TIME=$(echo "$TIME_RANGE" | cut -d'-' -f2)

# 4. Ask Work Sessions
echo -e "\n${CYAN}請輸入工作時段與任務（每行一組，用逗號分隔）：${NC}"
echo "格式：時段, 任務內容"
echo "例如："
echo "  0800-1000, 開會討論專案"
echo "  1000-1200, Coding"
echo "  同一時段多個任務可用「/」或「;」分隔（會自動換行顯示）"
echo "輸入空行結束"

SESSIONS=()
while true; do
    read -r SESSION
    [[ -z "$SESSION" ]] && break
    SESSIONS+=("$SESSION")
done

SESSION_COUNT=${#SESSIONS[@]}
if [[ $SESSION_COUNT -eq 0 ]]; then
    SESSION_COUNT=1
    SESSIONS=("0900-1800, 工作")
fi

# 5. Ask Record Source
echo -e "\n${CYAN}這些任務的記錄來源是？（例如：Calendar, Slack, Email；輸入 0 視同 N/A）${NC}"
read -r RECORD
[[ "$RECORD" == "0" ]] && RECORD="N/A"

# 6. Ask Notes & Results
echo -e "\n${CYAN}有任何備註或結果要記錄嗎？（輸入 0 視同 N/A）${NC}"
read -r NOTES
[[ "$NOTES" == "0" ]] && NOTES="N/A"

# 7. Ask Efficiency Score
echo -e "\n${CYAN}對比一般工作模式，今天的效率分數是？（0-100分）${NC}"
read -r EFFICIENCY_SCORE

# 8. Ask Reason
echo -e "\n${CYAN}請簡述這個效率分數的理由（輸入 0 視同 N/A）${NC}"
read -r REASON
[[ "$REASON" == "0" ]] && REASON="N/A"

# Generate session rows
generate_session_rows() {
    local first=true
    for session in "${SESSIONS[@]}"; do
        TIME_SLOT=$(echo "$session" | cut -d',' -f1 | xargs)
        TASKS=$(echo "$session" | cut -d',' -f2- | xargs)
        # Replace ; or / with <br>
        TASKS=$(echo "$TASKS" | sed 's/[;\/]/<br>/g')

        if $first; then
            cat << EOF
        <tr>
            <td class="label">$TIME_SLOT</td>
            <td colspan="2" class="task-list">$TASKS</td>
            <td rowspan="$SESSION_COUNT">$RECORD</td>
            <td rowspan="$SESSION_COUNT">$NOTES</td>
        </tr>
EOF
            first=false
        else
            cat << EOF
        <tr>
            <td class="label">$TIME_SLOT</td>
            <td colspan="2" class="task-list">$TASKS</td>
        </tr>
EOF
        fi
    done
}

SESSION_ROWS=$(generate_session_rows)

# Generate HTML
DATE_FOR_FILE=$(echo "$DATE" | grep -oE '[0-9]{4}/[0-9]{2}/[0-9]{2}' | head -1 | tr '/' '-')
[[ -z "$DATE_FOR_FILE" ]] && DATE_FOR_FILE=$(date +"%Y-%m-%d")
OUTPUT_FILE="$HOME/Desktop/remote-day-report-${DATE_FOR_FILE}.html"

cat > "$OUTPUT_FILE" << EOF
<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <title>Remote Day Report</title>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            padding: 20px;
            background: #fff;
        }
        table {
            border-collapse: collapse;
            width: 100%;
            max-width: 1200px;
        }
        th, td {
            border: 1px solid #ccc;
            padding: 12px 16px;
            text-align: left;
            vertical-align: top;
        }
        .header-row th {
            background: #8fbc8f;
            color: #000;
            font-weight: 600;
        }
        .header-row td {
            background: #fff;
        }
        .col-header {
            background: #8fbc8f;
            font-weight: 600;
        }
        .label {
            background: #e8f5e9;
            font-weight: 500;
            width: 150px;
        }
        .section-header {
            background: #c8e6c9;
            text-align: center;
            font-weight: 600;
            color: #2e7d32;
        }
        .score {
            color: #2e7d32;
            font-weight: bold;
        }
        .task-list {
            line-height: 1.8;
        }
        .task-header { color: #c62828; }
        .note-header { color: #1565c0; }
    </style>
</head>
<body>
    <table>
        <tr class="header-row">
            <th>Date</th>
            <td colspan="2">$DATE</td>
            <th>Start Time</th>
            <td>$START_TIME</td>
        </tr>
        <tr class="header-row">
            <th>Name</th>
            <td colspan="2">$NAME</td>
            <th>Finish Time</th>
            <td>$FINISH_TIME</td>
        </tr>
        <tr>
            <th class="col-header">Time</th>
            <th class="col-header task-header" colspan="2">Task</th>
            <th class="col-header">Record</th>
            <th class="col-header note-header">Note & Result</th>
        </tr>
$SESSION_ROWS
        <tr>
            <td colspan="5" class="section-header">幫自己的 Remote Day 打分數（對比一般工作模式）</td>
        </tr>
        <tr>
            <td class="label">效率</td>
            <td class="score">${EFFICIENCY_SCORE}分</td>
            <td colspan="2" class="label" style="text-align: center;">理由描述</td>
            <td>$REASON</td>
        </tr>
    </table>
</body>
</html>
EOF

echo -e "\n${GREEN}報告已生成：${OUTPUT_FILE}${NC}"

# Generate image using qlmanage
IMAGE_FILE="${OUTPUT_FILE%.html}.png"
OUTPUT_DIR=$(dirname "$IMAGE_FILE")

echo -e "${CYAN}正在使用 qlmanage 生成圖片...${NC}"

# qlmanage generates thumbnail with naming convention: filename.html.png
if qlmanage -t -s 1200 -o "$OUTPUT_DIR" "$OUTPUT_FILE" 2>/dev/null; then
    # qlmanage outputs as filename.html.png, rename to our expected format
    QLMANAGE_OUTPUT="${OUTPUT_FILE}.png"
    if [[ -f "$QLMANAGE_OUTPUT" ]]; then
        mv "$QLMANAGE_OUTPUT" "$IMAGE_FILE"
        echo -e "${GREEN}圖片已生成：${IMAGE_FILE}${NC}"
        open "$IMAGE_FILE"
    else
        echo -e "qlmanage 輸出檔案未找到，改為開啟 HTML"
        open "$OUTPUT_FILE"
    fi
else
    echo -e "圖片生成失敗，改為開啟 HTML"
    echo "請在瀏覽器中截圖或使用 Command+Shift+4 截取畫面"
    open "$OUTPUT_FILE"
fi
```

## Input Shortcuts

- **T** — 自動填入今天日期（本地時間）
- **0** — 視同 N/A（適用於選填欄位）

## Checklist

You MUST create a task for each of these items and complete them in order:

1. **Ask Date** — 詢問日期（可包含備註，如生理假時段）；輸入 T 代表今天
2. **Ask Name** — 詢問填寫者姓名
3. **Ask Start/Finish Time** — 詢問開始與結束時間
4. **Ask Work Sessions** — 詢問工作時段與任務（格式：`時段,任務`，每行一組）
5. **Ask Record Source** — 詢問記錄來源；輸入 0 視同 N/A
6. **Ask Notes & Results** — 詢問備註與結果；輸入 0 視同 N/A
7. **Ask Efficiency Score** — 詢問效率分數（對比一般工作模式）
8. **Ask Reason** — 詢問效率分數的理由描述
9. **Generate Report** — 生成 HTML 報告、轉換為 PNG 圖片並開啟

## Process Flow

```dot
digraph remote_day_report {
    "Ask Date (T=today)" [shape=box];
    "Ask Name" [shape=box];
    "Ask Start/Finish Time" [shape=box];
    "Ask Work Sessions\n(時段,任務 per line)" [shape=box];
    "Ask Record Source (0=N/A)" [shape=box];
    "Ask Notes & Results (0=N/A)" [shape=box];
    "Ask Efficiency Score" [shape=box];
    "Ask Reason" [shape=box];
    "Generate HTML Report" [shape=box];
    "Convert to PNG (qlmanage)" [shape=box];
    "Open PNG Image" [shape=doublecircle];

    "Ask Date (T=today)" -> "Ask Name";
    "Ask Name" -> "Ask Start/Finish Time";
    "Ask Start/Finish Time" -> "Ask Work Sessions\n(時段,任務 per line)";
    "Ask Work Sessions\n(時段,任務 per line)" -> "Ask Record Source (0=N/A)";
    "Ask Record Source (0=N/A)" -> "Ask Notes & Results (0=N/A)";
    "Ask Notes & Results (0=N/A)" -> "Ask Efficiency Score";
    "Ask Efficiency Score" -> "Ask Reason";
    "Ask Reason" -> "Generate HTML Report";
    "Generate HTML Report" -> "Convert to PNG (qlmanage)";
    "Convert to PNG (qlmanage)" -> "Open PNG Image";
}
```

## Question Guidelines

- **One question at a time** — 每次只問一個問題
- **Provide examples** — 給出範例幫助用戶理解格式
- **Accept flexible input** — 接受彈性輸入，不強制格式

### Question Templates

**Date:**
> 請問日期是？（輸入 T 代表今天，可包含備註如：2026/04/14（09:00-15:00生理假））

**Name:**
> 請問你的名字是？

**Start/Finish Time:**
> 請問開始時間和結束時間是？（例如：0900-1800）

**Work Sessions (one per line, comma-separated):**
> 請輸入工作時段與任務（每行一組，用逗號分隔）：
> - 格式：`時段, 任務內容`
> - 例如：
>   ```
>   0800-1000, 開會討論專案
>   1000-1200, Coding
>   1200-1300, 午休
>   1300-1800, 測試與除錯
>   ```
> - 同一時段多個任務可用「/」或「;」分隔（會自動換行顯示）
> - 輸入空行結束

**Record Source:**
> 這些任務的記錄來源是？（例如：Calendar, Slack, Email；輸入 0 視同 N/A）

**Notes & Results:**
> 有任何備註或結果要記錄嗎？（輸入 0 視同 N/A）

**Efficiency Score:**
> 對比一般工作模式，今天的效率分數是？（0-100分）

**Reason:**
> 請簡述這個效率分數的理由（例如：仍有小不舒服可是還算ok!；輸入 0 視同 N/A）

## Report Generation

After collecting all information, generate the HTML report and convert to PNG image using macOS qlmanage.

**Generate the report:**
1. Write HTML to `~/Desktop/remote-day-report-YYYY-MM-DD.html`
2. Convert HTML to PNG using qlmanage:
   ```bash
   qlmanage -t -s 1200 -o ~/Desktop ~/Desktop/remote-day-report-YYYY-MM-DD.html
   mv ~/Desktop/remote-day-report-YYYY-MM-DD.html.png ~/Desktop/remote-day-report-YYYY-MM-DD.png
   ```
3. Open the PNG image directly with `open` command
4. If image generation fails, fall back to opening HTML and instruct user: "請在瀏覽器中截圖或使用 Command+Shift+4 截取畫面"

## HTML Template

Use this template. For multiple work sessions, repeat the session row for each time slot.

**Shortcut handling:**
- If date input is "T" or "t", replace with current local date (YYYY/MM/DD format)
- If any input is "0", replace with "N/A"
- In task content, replace ";" or "/" with `<br>` for line breaks within the same time slot

```html
<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <title>Remote Day Report</title>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            padding: 20px;
            background: #fff;
        }
        table {
            border-collapse: collapse;
            width: 100%;
            max-width: 1200px;
        }
        th, td {
            border: 1px solid #ccc;
            padding: 12px 16px;
            text-align: left;
            vertical-align: top;
        }
        .header-row th {
            background: #8fbc8f;
            color: #000;
            font-weight: 600;
        }
        .header-row td {
            background: #fff;
        }
        .col-header {
            background: #8fbc8f;
            font-weight: 600;
        }
        .label {
            background: #e8f5e9;
            font-weight: 500;
            width: 150px;
        }
        .section-header {
            background: #c8e6c9;
            text-align: center;
            font-weight: 600;
            color: #2e7d32;
        }
        .score {
            color: #2e7d32;
            font-weight: bold;
        }
        .task-list {
            line-height: 1.8;
        }
        .task-header { color: #c62828; }
        .note-header { color: #1565c0; }
    </style>
</head>
<body>
    <table>
        <tr class="header-row">
            <th>Date</th>
            <td colspan="2">{{DATE}}</td>
            <th>Start Time</th>
            <td>{{START_TIME}}</td>
        </tr>
        <tr class="header-row">
            <th>Name</th>
            <td colspan="2">{{NAME}}</td>
            <th>Finish Time</th>
            <td>{{FINISH_TIME}}</td>
        </tr>
        <tr>
            <th class="col-header">Time</th>
            <th class="col-header task-header" colspan="2">Task</th>
            <th class="col-header">Record</th>
            <th class="col-header note-header">Note & Result</th>
        </tr>
        <!-- Repeat this row for each work session -->
        <tr>
            <td class="label">{{TIME_SLOT_1}}</td>
            <td colspan="2" class="task-list">{{TASKS_1}}</td>
            <td rowspan="{{SESSION_COUNT}}">{{RECORD}}</td>
            <td rowspan="{{SESSION_COUNT}}">{{NOTES}}</td>
        </tr>
        <!-- Additional sessions (if any): -->
        <tr>
            <td class="label">{{TIME_SLOT_N}}</td>
            <td colspan="2" class="task-list">{{TASKS_N}}</td>
        </tr>
        <!-- End of sessions -->
        <tr>
            <td colspan="5" class="section-header">幫自己的 Remote Day 打分數（對比一般工作模式）</td>
        </tr>
        <tr>
            <td class="label">效率</td>
            <td class="score">{{EFFICIENCY_SCORE}}分</td>
            <td colspan="2" class="label" style="text-align: center;">理由描述</td>
            <td>{{REASON}}</td>
        </tr>
    </table>
</body>
</html>
```

## Key Principles

- **Conversational flow** — 保持自然對話感
- **One question per message** — 每訊息只問一個問題
- **Shortcuts** — T=今天日期，0=N/A
- **Multiple sessions** — 支援多組工作時段，格式 `時段,任務`，每行一組
- **Visual output** — 最終輸出為 PNG 圖片（使用 macOS qlmanage 從 HTML 轉換）
- **No dependencies** — 不需要 Node.js 或任何額外套件，僅使用 macOS 內建工具
