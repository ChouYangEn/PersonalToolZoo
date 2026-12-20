---
name: video-notes
description: 用 PersonalToolZoo 的 Video Notes CLI 把一支或多支影片（YouTube 等）變成逐字稿與結構化筆記（analysis.json、Markdown、樹狀圖、網頁），或查筆記庫。要替擁有者整理影片、做影片摘要、把影片變成學習筆記、合併多支影片成一份之前先讀這份。
---

# Video Notes skill —— 給 agent 讀的

> 這份放在 PersonalToolZoo 裡（`skills/video-notes/`），任何 agent host 讀同一份。它只講**怎麼叫 CLI、讀回來的 JSON、哪些事不要做**。
> 規則本身（整理方案、輸出形式、沿用規則）都在工具的 README；不要抄、不要自己算。

## 0. 它是什麼

貼網址 → 下載 → 語音辨識 → AI 依影片類型分析一次（`analysis.<preset>.json`）→ 從它產生筆記／樹狀圖／網頁，或把多支合併成一份。
每支影片一個資料夾在「下載\Video Notes\」底下，名稱結尾是 `[<kind>-<id>]`；**檔案在就沿用、不重做、不花 token**。

## 1. 怎麼叫（Windows，在 PersonalToolZoo 資料夾）

```
tools\video-notes\run.bat <網址或選項> … --json
```

打包過的 exe 叫 `VideoNotes.exe`，參數一樣。**一律加 `--json`**：stdout 只有一份 JSON 信封。

| 要做的事 | 指令 |
|---|---|
| 有哪些整理方案／加料／輸出 | `--list --json` |
| 自我檢查（不連網：ffmpeg、JS、yt-dlp、金鑰有沒有設） | `--check --json` |
| 一支影片，用某方案 | `<網址> -p <preset> --json`；加料 `-w actions,timeline`；聚焦 `--focus "<主題>"` |
| 只要逐字稿 | `<網址> --no-notes --json` |
| 已處理過的，換一種輸出（不花 token） | `--render "<影片資料夾>" --outputs tree-md,html-tabs --json` |
| 沿用逐字稿重新分析 | `--reanalyze "<影片資料夾>" -p <preset> --json` |
| 多支合併成一份 | `<網址1> <網址2> --preset <preset> --combine --title "<標題>" --json` |
| 筆記庫（已經有哪些） | `--library --json` |
| 先看會送給 AI 的 prompt（不呼叫） | `--dry-run -p <preset> -w brief` |

## 2. 回來的信封與退出碼

- 成功：`{"ok": true, "data": …}`；失敗：`{"ok": false, "error": {code, reason, retryable, remedy, detail, source}, "data": …}`。批次時 `data` 每支一筆。
- 退出碼：0 成功；2 輸入有問題；3 依賴或環境（ffmpeg、yt-dlp 太舊、金鑰沒設）；4 暫時性可重試（網路、rate limit）；1 其他；130 使用者中斷。
- **拿到 3 就把 `remedy` 原文給擁有者，不要自己猜怎麼修**；程式不會自動升級任何套件。
- 同一個依賴連續 3 次同樣錯誤會被記成「壞掉」、之後直接回報；要解除用 `--recheck`。

## 3. 不要做

- 不要自己下載影片、不要自己呼叫 Whisper 或 AI 重做分析：一律經這個 CLI，它會沿用既有檔案。
- 不要刪或改「下載\Video Notes\」裡的任何檔。
- 要用雲端語音辨識（`--stt openai`）會把音訊上傳：**先問擁有者**。
- `--post`（處理完 HTTP 送結果給別的程式）與 socket 模式只在擁有者明說要接別的程式時用。

## 4. 回報給擁有者時

先一句話結論（這支影片在講什麼），再給筆記檔的路徑；長筆記不要整份貼，給大綱與路徑。
