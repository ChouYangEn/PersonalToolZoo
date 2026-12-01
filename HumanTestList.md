# HumanTestList

要人親手驗的項目（真的呼叫 AI、真的開視窗或瀏覽器、真的下載）。電腦能自己跑的檢查在 [VerifyList.json](VerifyList.json)。
一行一件：`- [ ] 日期 · 什麼 · 怎麼測 · 看到什麼算過`。測過了打 `[x]`、寫日期與結果，搬到「測過了」。

## 待測

- [ ] 2026-12-01 · Better Prompt 用 claude-subscription 0.5.1 真的轉換一次（會用掉一點訂閱額度） · 先照 `libs/README.md` 更新 `tools\better-prompt\.venv`（`scripts\setup-venv.ps1 better-prompt`，不加 `-Force`），`tools\better-prompt\run.bat` 開起來，服務選 Claude 訂閱、模型 haiku，轉一小段文字 · 有結果、狀態列沒有錯誤
- [ ] 2026-12-01 · Better Prompt 打包後的 exe 呼叫 Claude 訂閱不閃黑窗 · `scripts\build.ps1 better-prompt` 後開 `dist` 裡的 exe，同上轉一次 · 轉換時沒有跳出任何主控台視窗
- [ ] 2026-12-01 · Video Notes 用 claude-subscription 0.5.1 整理一部短影片（會下載影片、開 127.0.0.1 的本機網頁、用掉訂閱額度；在允許這些的電腦上做） · 更新 `tools\video-notes\.venv`（`scripts\setup-venv.ps1 video-notes`，不加 `-Force`）後重新 build，exe 開起來貼一個幾分鐘的影片網址，AI 選 Claude 訂閱 haiku · 產出筆記；過程沒有閃主控台視窗
- [ ] 2026-12-01 · （遇到時再驗）Claude 訂閱額度用完時的訊息 · 額度真的用完時用任一工具呼叫 Claude 訂閱 · 訊息寫「Claude 訂閱的使用額度用完了」並帶重置時間，不是「可能是額度用完或暫時連不上」

## 測過了

（還沒有）
