---
title: 'Antigravity 2.0 懶人包 #03：建立第二大腦 Obsidian'
date: '2026-05-22'
type: 懶人包
version: v1.0
status: 發布版
tags:
  - Antigravity
  - Obsidian
  - 第二大腦
  - MCP
video: EP07
---

# Antigravity 2.0 懶人包 #03：建立第二大腦 Obsidian

> 📌 **本懶人包可獨立執行**：會自動檢查並安裝所需工具。

---

## 這個懶人包會幫你做什麼？
- 指引您設定 Obsidian 筆記庫（Vault）
- 連接 Obsidian MCP 伺服器，讓 Antigravity 2.0 可以直接讀寫您的 Obsidian 筆記與工作區
- 自動將您的專案進度、日誌同步至 Obsidian 筆記中，打通程式與思維的「第二大腦」

---

## 先備條件
- [ ] 電腦已安裝 **Obsidian** 軟體。
- [ ] 已安裝 Antigravity 2.0 桌面版或 CLI。
- [ ] 知道您的 Obsidian 筆記庫（Vault）在硬碟中的絕對路徑。

---

## 請 Antigravity 幫我執行以下步驟

### 步驟零：環境檢查
1. 檢查 `uv` 與 `node` 是否已安裝。
2. 🖐️ **詢問使用者**：「您的 Obsidian Vault 絕對路徑是什麼？」（例如：`C:\Users\<你的名字>\Documents\ObsidianVault\`）
3. 驗證該路徑是否存在：
   ```bash
   # Windows PowerShell
   Test-Path "<Obsidian路徑>"
   ```

---

### 步驟一：配置 Obsidian MCP 伺服器
我們將配置 `mcp-server-obsidian`，讓 Antigravity 能夠安全地讀寫筆記庫中的 Markdown 檔案。

更新或建立 `.antigravity/mcp.json`：

```json
{
  "mcpServers": {
    "obsidian": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-server-obsidian",
        "--vault",
        "<使用者提供的Obsidian路徑>"
      ]
    }
  }
}
```

---

### 步驟二：建立專案筆記目錄與工作駕駛艙
在您的 Obsidian 筆記庫中，自動建立一個與本專案同名的資料夾，並寫入「工作日誌」的初始範本：

```powershell
# 建立 Obsidian 筆記庫內的專案資料夾
mkdir -p "<Obsidian路徑>/antigravity-classroom-tools"
```

在 `<Obsidian路徑>/antigravity-classroom-tools/工作筆記.md` 建立以下檔案：

```markdown
# 🚀 Antigravity 專案工作筆記

> 本筆記由 Antigravity 2.0 自動化管理與同步，作為專案的核心駕駛艙。

## ⏯️ 上次做到哪
- **最後動作**：已配置 Obsidian 第二大腦與專案連線。
- **當前代碼儲存庫**：[GitHub Link](https://github.com) *(將於執行懶人包 #02 後自動更新)*

## 🛠️ 開發中工具清單
- *(尚無，待新增)*

## 🗓️ 最近變更紀錄
| 日期 | 變更摘要 | GDrive 同步 | Obsidian 同步 | GitHub 同步 |
| :--- | :--- | :---: | :---: | :---: |
| 2026-05-22 | 初始化 Obsidian 第二大腦 | ✅ | ✅ | ❌ |

## 🕳️ 踩坑與解決方案
- 暫無。
```

---

### 步驟三：驗證連線
請 Antigravity 讀取剛才建立的 `工作筆記.md`，並在最後一行自動加上以下內容：
```markdown
*連線測試成功於：2026-05-22*
```

> 執行完畢後對使用者顯示：
> 「✅ Obsidian 第二大腦連接完成！您可以打開 Obsidian 查看 `antigravity-classroom-tools/工作筆記.md`，連線測試已自動更新。」
