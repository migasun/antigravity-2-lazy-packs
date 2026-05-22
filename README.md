# Antigravity 2.0 懶人包 (Lazy Packs)

> 每支教學影片都會附一個 MD 檔（懶人包），丟給 Antigravity 2.0 桌面版或 CLI 就能自動完成環境安裝與專案同步。

---

## 什麼是 Antigravity 2.0 懶人包？

**Antigravity 2.0** 是 Google 推出的「代理人優先」（Agent-first）開發平台與獨立桌面應用。與一般的程式編輯器不同，它內建了強大的自主代理人（Autonomous Agents）與動態子代理人（Subagents），能夠自主規畫、執行並驗證複雜的開發任務。

本專案仿照 `claude-code-lazy-packs`，專門為 **Antigravity 2.0** 設計了一系列 Markdown 格式的自動化步驟說明。使用者只需將這些檔案直接丟給 Antigravity 2.0，AI 代理人便會：
1. **自動環境檢查**：自動檢查所需軟體（如 Git、GitHub CLI、uv 等），並針對不同作業系統選擇正確的安裝指令。
2. **自動配置與同步**：自動生成設定檔案、排除敏感 token、建立 GitHub repo、發布 Pages，並同步 Obsidian 筆記。
3. **遇到需要人工操作的地方（例如：OAuth 授權）**：自動暫停並指引使用者操作，待完成後繼續。

---

## 使用方式

1. 看完相關教學影片了解操作流程。
2. 下載對應的懶人包（MD 檔）到您的專案根目錄中。
3. 打開 **Antigravity 2.0 桌面版**（或在該目錄下運行 `antigravity` CLI）。
4. 對 Antigravity 說：
   ```
   幫我執行 00-環境建置.md 裡面的步驟
   ```
5. AI 將會自動處理後續事宜，您只需在它提示時配合輸入授權即可。

---

## 🌟 每份懶人包都是獨立且可執行的

為了提供最懶人的體驗：
* 您可以直接跳到任何一集影片的懶人包開始執行。
* 每份懶人包內建自動檢查機制，如果發現環境缺少必要工具，會**自動為您下載並安裝**（支援 Windows 10/11 winget、macOS Homebrew 與 Linux apt）。

---

## 懶人包清單

| 編號 | 懶人包名稱 | 對應影片 | 狀態 | 說明 |
|------|-----------|---------|------|------|
| 00 | [環境建置](00-環境建置.md) | EP03 | v1.0 | 安裝 Git、GitHub CLI、uv 等基礎工具，並驗證 `antigravity` CLI 狀態。 |
| 01 | [連接 NotebookLM](01-連接-NotebookLM.md) | EP03 | v1.0 | 連接 Google NotebookLM、Google Drive 以匯入課程或文檔生成。 |
| 02 | [連接 GitHub](02-連接-GitHub.md) | EP05 | v1.0 | 自動初始化 Git，建立並連接 GitHub Repository 並啟用 Pages 靜態網站。 |
| 03 | [建立第二大腦 Obsidian](03-建立第二大腦-Obsidian.md) | EP07 | v1.0 | 安裝 Obsidian，整合 MCP 伺服器並同步本地專案筆記。 |
| 07 | [初始化班級工具工作模式](07-初始化班級工具工作模式.md) | EP10 | v1.0 | 設定 `/開工` 與 `/收工` 自動化任務（利用 Antigravity 2.0 的 Task 與 Scheduled Tasks 進行三方自動同步）。 |

---

## 最低先備條件

在開始使用之前，請確認：
- [ ] 擁有 Google 帳戶並已註冊 Gemini API / Google AI Studio 權限。
- [ ] 電腦已安裝 **Antigravity 2.0 桌面版**（或已安裝 `antigravity` CLI 工具）。
- [ ] 電腦有暢通的網路連線。

---

## 授權條款

本專案基於 [MIT License](LICENSE) 開源。
