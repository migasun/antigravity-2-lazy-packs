---
title: 'Antigravity 2.0 懶人包 #01：連接 NotebookLM 與 Google 雲端硬碟'
date: '2026-05-22'
type: 懶人包
version: v1.0
status: 發布版
tags:
  - Antigravity
  - NotebookLM
  - Google-Drive
  - MCP
video: EP03
---

# Antigravity 2.0 懶人包 #01：連接 NotebookLM 與 Google 雲端硬碟

> 📌 **本懶人包可獨立執行**：會自動檢查並安裝所需工具（Git、uv 等）。

---

## 這個懶人包會幫你做什麼？
- 協助您連接 Google 雲端硬碟同步資料夾
- 配置 NotebookLM 相關的 Model Context Protocol (MCP) 伺服器
- 自動處理課程筆記、講義並生成結構化簡報大綱或 Markdown 圖表

---

## 先備條件
- [ ] 擁有 Google 帳戶並已啟用 Google Drive
- [ ] 已安裝 Antigravity 2.0 桌面版或 CLI
- [ ] 擁有 NotebookLM 存取權限

---

## 請 Antigravity 幫我執行以下步驟

### 步驟零：環境檢查
1. 確認作業系統與網路狀態。
2. 檢查 `uv` 與 `git` 是否可用，若不可用，自動調用作業系統包管理器進行安裝。

---

### 步驟一：設定 Google 雲端硬碟工作區
🖐️ **詢問使用者**：
* 「您的 Google 雲端硬碟本地同步資料夾路徑在哪裡？」（例如 Windows 預設通常是 `G:\我的雲端硬碟\`）
* 「我們要建立的專案資料夾名稱是什麼？」（例如 `antigravity-classroom`）

確認後，由 Antigravity 執行：
```powershell
# 建立專案資料夾
mkdir -p "<Google雲端硬碟路徑>/<專案資料夾名稱>"
cd "<Google雲端硬碟路徑>/<專案資料夾名稱>"
```

---

### 步驟二：配置 NotebookLM MCP 伺服器
Antigravity 2.0 可以透過 uv 執行 MCP 伺服器。我們將建立本地 MCP 配置以啟用 Google 雲端硬碟與 NotebookLM 的檔案整合。

在專案目錄下建立或更新 `.antigravity/mcp.json`（若無此目錄則自動建立）：

```json
{
  "mcpServers": {
    "google-drive": {
      "command": "uv",
      "args": [
        "run",
        "mcp-server-gdrive",
        "--port",
        "8000"
      ]
    }
  }
}
```

> 🖐️ **請注意**：第一次執行時，Google Drive MCP 會彈出瀏覽器要求您登入 Google 帳號授權，請依照提示點擊同意。

---

### 步驟三：測試與生成
1. 讀取專案資料夾下的參考文檔或講義。
2. 利用 NotebookLM / Gemini 整理出結構化的簡報大綱，並寫入本專案的 `slides_outline.md`。
3. 利用 Mermaid 繪製流程圖，寫入 `workflow.md`。

> 執行完畢後對使用者顯示：
> 「✅ NotebookLM 與 Google Drive 同步設定完成！已為您生成簡報大綱與流程圖。」
