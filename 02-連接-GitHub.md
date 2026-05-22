---
title: 'Antigravity 2.0 懶人包 #02：連接 GitHub 與 Pages 靜態網站'
date: '2026-05-22'
type: 懶人包
version: v1.0
status: 發布版
tags:
  - Antigravity
  - Git
  - GitHub
  - GitHub-Pages
video: EP05
---

# Antigravity 2.0 懶人包 #02：連接 GitHub 與 Pages 靜態網站

> 📌 **本懶人包可獨立執行**：會自動檢查並安裝所需工具。

---

## 這個懶人包會幫你做什麼？
- 協助您在本機專案初始化 Git 儲存庫
- 引導您登入 GitHub CLI (`gh`)
- 自動建立一個 GitHub 公開倉庫（Public Repository）
- 將專案推送（Push）到 GitHub，並自動啟用 GitHub Pages 讓您的靜態網頁教材或工具直接上線！

---

## 先備條件
- [ ] 擁有 GitHub 帳號。
- [ ] 已安裝 Antigravity 2.0 桌面版或 CLI。
- [ ] 已執行過懶人包 #00 安裝 Git 與 GitHub CLI。

---

## 請 Antigravity 幫我執行以下步驟

### 步驟零：環境檢查
1. 檢查 `git` 是否已安裝。
2. 檢查 `gh` 是否已安裝。
3. 檢查目前目錄是否已初始化為 Git 儲存庫。

---

### 步驟一：GitHub 帳號登入與授權
請 Antigravity 檢查 GitHub CLI 登入狀態：
```bash
gh auth status
```
* **如果顯示未登入**：
  Antigravity 會執行以下指令並暫停：
  ```bash
  gh auth login -p https -w
  ```
  > 🖐️ **請手動操作**：請按照畫面的提示，複製一次性代碼（One-time code）並在彈出的瀏覽器中貼上，完成 GitHub 的授權登入。

---

### 步驟二：初始化 Git 儲存庫
在專案根目錄中執行：
```bash
git init
```

建立預設的 `.gitignore` 檔案，特別排除 Antigravity 的敏感本地資料夾：
```
# Antigravity 本地設定（內含 Token，絕對禁止上傳）
.antigravity/

# 系統與敏感檔
.env
*.tmp
node_modules/
```

進行第一次 Commit：
```bash
git add .
git commit -m "Initialize project and add Antigravity configuration"
```

---

### 步驟三：建立 GitHub Repository 並 Push
🖐️ **詢問使用者**：
* 「GitHub 倉庫要叫什麼名字？」（預設：當前資料夾名稱）

確認後，由 Antigravity 執行：
```bash
# 建立公開儲存庫並將目前代碼推送上去
gh repo create <倉庫名稱> --public --source=. --push
```
> ⚠️ **重要**：必須是公開的（`--public`），否則免費版 GitHub Pages 將無法正常運作。

---

### 步驟四：啟用 GitHub Pages
專案推送上去後，自動開啟 GitHub Pages 的託管（以 `main` 或 `master` 分支的 `/` 根目錄為網頁來源）：

```bash
gh api -X POST /repos/{owner}/{repo}/pages \
  -f "source[branch]=main" \
  -f "source[path]=/"
```
> （Antigravity 會自動依據當前的分支名稱與倉庫路徑替換上面的參數）

驗證網頁發布狀態：
```bash
gh api /repos/{owner}/{repo}/pages
```

> 執行完畢後對使用者顯示：
> 「✅ GitHub 連接與 Pages 靜態網站啟用完成！您的網站將在數分鐘內發布於：`https://<你的帳號>.github.io/<倉庫名稱>`」
