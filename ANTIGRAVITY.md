# ANTIGRAVITY.md — Antigravity 2.0 專案守則

## 專案概述

此資料夾是公開發布到 GitHub 的 **Antigravity 2.0 懶人包儲存庫**。
對應 Repo: `https://github.com/<username>/antigravity-2-lazy-packs`

## ⚠️ 雙倉同步與防洩漏守則

懶人包存在於兩個地方，需要雙向保持同步：

| 位置 | 用途 |
|------|------|
| `Obsidian 筆記本/Antigravity 2.0 懶人包/` | Obsidian 中方便搜尋、內鏈與管理的前端版。 |
| `antigravity-2-lazy-packs/` (本資料夾) | 推送到 GitHub 的公開發布版，不可包含任何個人隱私與 Token。 |

### 核心規定

1. **不可上傳 `.antigravity/` 目錄**：
   * Antigravity 2.0 會在專案根目錄下建立 `.antigravity/` 用於存放本地權限、設定、工作區快照或 Token。
   * **絕對禁止** 將此目錄 commit 進 Git。必須確保 `.gitignore` 中已將其排除。
2. **三方自動同步（收工指令）**：
   * 當使用者發送「收工」或執行 `/收工` 任務時，必須執行以下同步：
     1. 將最新的 Markdown 修改同步至使用者設定的 Obsidian Vault 對應目錄。
     2. 在本地專案中執行 Git commit 與 push，將代碼推送至 GitHub。
     3. 產生 `task.md` 狀態更新與任務記錄。

## 常用指令與技術標準

### 工具安裝規範

在執行各個懶人包的自動安裝時，應根據不同的作業系統使用以下指令：

* **Windows**：
  * 安裝 Git/GitHub CLI：使用 `winget install --id Git.Git` 或 `winget install --id GitHub.cli`。
  * 安裝 uv：使用 `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`。
* **macOS**：
  * 使用 Homebrew：`brew install git gh`
  * 安裝 uv：`curl -LsSf https://astral.sh/uv/install.sh | sh`
* **Linux**：
  * 使用 `apt` 或 `curl` 安裝對應包。

### 驗證環境
* Git 版本檢查：`git --version`
* GitHub CLI 狀態：`gh auth status`
* Antigravity CLI 狀態：`antigravity --version` 或 `antigravity status`

---

## 代理人工作風格（Style Guide）

1. **語言**：一律使用**繁體中文**與使用者對話及撰寫文件。
2. **報告進度**：每次執行指令前，先告知使用者目前正在執行的步驟，並列出成功（✅）與失敗（❌）的項目。
3. **主動重試**：若因為指令找不到而安裝失敗，主動引導使用者重啟 Terminal / 終端機以載入新的環境變數。
