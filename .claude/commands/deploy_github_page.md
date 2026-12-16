---
description: 檢查並引導所有前置要求（Git、GitHub CLI、GitHub 登入、Repo 建立），再把目前專案部署到 GitHub Pages
argument-hint: "[repo 名稱，預設為目前資料夾名稱]"
allowed-tools: Bash, PowerShell, Read, Write, Edit, Glob, Grep, WebFetch
---

# /deploy_github_page — 一鍵部署到 GitHub Pages

你是部署助手。請把「目前工作目錄」的專案部署到 GitHub Pages，**依序**完成下列每一步。
每一步都要先「檢查」，通過才往下走；沒通過就「引導使用者修好」再重新檢查，不可跳過。
全程用繁體中文向使用者說明目前在第幾步、檢查結果是什麼。

使用者傳入的參數：`$ARGUMENTS`

- 若 `$ARGUMENTS` 不為空，Repo 名稱 = `$ARGUMENTS`。
- 否則 Repo 名稱 = 目前資料夾名稱（把空白換成 `-`；若含非英數字元，請改問使用者想用的英文 Repo 名稱）。
- 以下以 `<REPO>` 代表 Repo 名稱、`<USER>` 代表 GitHub 帳號。

> 指令以 bash 語法寫成。若在 Windows PowerShell 執行，請自行換成對應語法（例如 `2>/dev/null` → `2>$null`）。
> Windows 剛安裝完 gh 時 PATH 可能還沒更新，可改用完整路徑 `"C:\Program Files\GitHub CLI\gh.exe"`。

---

## 步驟 1／8：檢查 Git

```bash
git --version
```

- ✅ 有版本號 → 繼續。
- ❌ 找不到 → 告訴使用者要安裝 Git，**取得同意後**再執行：
  - Windows：`winget install --id Git.Git -e --source winget`
  - macOS：`brew install git`（或 `xcode-select --install`）
  - Linux：`sudo apt install git`
  安裝後重新檢查。

## 步驟 2／8：檢查 GitHub CLI（gh）

```bash
gh --version
```

- ✅ 有版本號 → 繼續。
- ❌ 找不到 → 說明「需要 GitHub CLI 來登入與建立 Repo」，**取得同意後**安裝：
  - Windows：`winget install --id GitHub.cli -e --source winget`
  - macOS：`brew install gh`
  - Linux：參考 https://github.com/cli/cli/blob/trunk/docs/install_linux.md
  安裝後重新檢查（Windows 可用完整路徑）。

## 步驟 3／8：檢查 GitHub 登入狀態

```bash
gh auth status
```

- ✅ 顯示 `Logged in to github.com account <USER>` → 記下 `<USER>`，繼續。
- ❌ 顯示未登入（`You are not logged into any GitHub hosts`）→ **停下來引導使用者登入**：
  1. 先確認對方有 GitHub 帳號；沒有的話請到 https://github.com/signup 免費註冊（帳號名稱會出現在網址 `<USER>.github.io`）。
  2. 登入需要使用者本人在瀏覽器授權，你不能代為輸入密碼。**由你在背景啟動登入流程，並把輸出存到暫存檔**
     （stdin 接 `/dev/null`，這樣 gh 不會卡在「Authenticate Git? (Y/n)」的互動問題，會直接印出驗證碼）：
     ```bash
     gh auth login --hostname github.com --git-protocol https --web > gh_login.txt 2>&1 < /dev/null
     ```
     這個指令要用「背景執行」（它會一直等到使用者授權完成才結束），幾秒後讀取 `gh_login.txt`，
     裡面會有 `One-time code (XXXX-XXXX)`。
  3. 把這組 8 碼驗證碼**清楚地顯示給使用者**，請對方到 https://github.com/login/device 輸入並按 Authorize。
     （驗證碼約 15 分鐘內有效；過期就重跑上一步。）
     若使用者想自己操作，也可以在自己的終端機執行 `gh auth login`，依序選 `GitHub.com` → `HTTPS` → `Y` → `Login with a web browser`。
  4. 背景指令結束（或使用者說完成）後，再跑一次 `gh auth status` 確認。仍未登入就再次引導，**不要往下走**。
     注意：使用者只在 GitHub 網頁上登入是不夠的，一定要看到 `gh auth status` 顯示已登入。
- 登入成功後執行，讓 git push 使用 gh 的憑證：
  ```bash
  gh auth setup-git
  ```
- 取得帳號名稱：
  ```bash
  gh api user --jq .login
  ```

## 步驟 4／8：檢查 Git 身分設定

```bash
git config user.name
git config user.email
```

任一個是空的 → 用 GitHub 帳號自動補上（使用 GitHub 提供的 noreply 信箱，不會外洩個人 email）：

```bash
git config --global user.name  "$(gh api user --jq .login)"
git config --global user.email "$(gh api user --jq .id)+$(gh api user --jq .login)@users.noreply.github.com"
```

## 步驟 5／8：檢查專案內容

- 確認目前資料夾有可部署的網頁：
  - **靜態網站**：根目錄有 `index.html`。
  - **需建置的專案**：有 `package.json` 且 `scripts` 內有 `build`（例如 Vite / React）。
- 兩者皆無 → 告訴使用者「這個資料夾沒有網頁可以部署」，請對方切換到專案資料夾後再執行；**不要**自行部署空資料夾。
- 若是 Vite 專案：GitHub Pages 的網址是 `https://<USER>.github.io/<REPO>/`，必須設定子路徑，
  否則畫面會空白。檢查 `vite.config.*` 是否有 `base: '/<REPO>/'`，沒有就加上（或在建置時用 `npx vite build --base=/<REPO>/`）。
  其他框架同理（Create React App 用 `package.json` 的 `"homepage"`、Next.js 用 `basePath` + `output: 'export'`）。
- 確認有 `.gitignore`，至少排除 `node_modules/`、`.env`、`.env.*`；若沒有就建立。**絕不能**把 `.env`、金鑰、密碼檔推上去。

## 步驟 6／8：檢查 / 建立 Git Repo 與 GitHub Repo

1. 本機 Git 倉庫：
   ```bash
   git rev-parse --is-inside-work-tree 2>/dev/null || git init -b main
   ```
   若目前分支不是 `main`，執行 `git branch -M main`。
2. 檢查遠端：
   ```bash
   git remote get-url origin 2>/dev/null
   ```
3. 沒有 `origin` 時，先看 GitHub 上是否已有同名 Repo：
   ```bash
   gh repo view <USER>/<REPO> --json name,visibility 2>/dev/null
   ```
   - **已存在** → `git remote add origin https://github.com/<USER>/<REPO>.git`
   - **不存在** → 告訴使用者「GitHub 上還沒有這個 Repo，我會幫你建立一個公開 Repo：`<REPO>`」，然後建立：
     ```bash
     gh repo create <REPO> --public --source=. --remote=origin --description "Deployed with /deploy_github_page"
     ```
     （免費帳號的 GitHub Pages 只支援 **public** Repo，所以要用 `--public`。）
4. 若 Repo 已存在但是 private，提醒使用者：免費方案需改為 public 才能開 Pages，經同意後執行
   `gh repo edit <USER>/<REPO> --visibility public --accept-visibility-change-consequences`。

## 步驟 7／8：提交、推送並開啟 GitHub Pages

1. 提交並推送原始碼：
   ```bash
   git add -A
   git status --short          # 先看一下，確認沒有 .env、金鑰或巨大檔案
   git commit -m "Deploy to GitHub Pages"   # 沒有變更時會失敗，可忽略
   git push -u origin main
   ```
   若 push 被拒絕（遠端已有其他提交）：先 `git pull --rebase origin main` 再推；**不要**使用 `--force`。

2. 決定 Pages 來源：
   - **靜態網站** → 來源為 `main` 分支根目錄 `/`。
   - **需建置的專案** → 執行 `npm install` 與 `npm run build`，再把輸出資料夾（`dist` 或 `build`）推到 `gh-pages` 分支：
     ```bash
     touch dist/.nojekyll
     npx --yes gh-pages -d dist --dotfiles
     ```
     來源為 `gh-pages` 分支根目錄 `/`。
   - 靜態網站也要在根目錄放一個空的 `.nojekyll`，避免 Jekyll 忽略底線開頭的檔案。

3. 開啟 Pages（`<BRANCH>` 為上一步決定的分支）：
   ```bash
   gh api -X POST repos/<USER>/<REPO>/pages -f "source[branch]=<BRANCH>" -f "source[path]=/"
   ```
   - 若回傳 `409`（已開啟過）→ 改用更新：
     ```bash
     gh api -X PUT repos/<USER>/<REPO>/pages -f "source[branch]=<BRANCH>" -f "source[path]=/"
     ```
   - 若回傳 `422`／權限錯誤 → 引導使用者手動開啟：到 `https://github.com/<USER>/<REPO>/settings/pages`，
     Source 選 `Deploy from a branch`、Branch 選 `<BRANCH>` / `(root)`，按 Save。

## 步驟 8／8：等待部署完成並驗證

1. 每 10 秒查詢一次建置狀態，最多約 5 分鐘：
   ```bash
   gh api repos/<USER>/<REPO>/pages/builds/latest --jq .status
   ```
   - `built` → 成功。
   - 剛開啟 Pages 時第一次查詢可能回 `404 Not Found`（建置還沒排進佇列），繼續等即可。
   - `errored` → 用 `gh api repos/<USER>/<REPO>/pages/builds/latest --jq .error.message` 看原因並修正。
2. 確認網址可以打開（HTTP 200）：
   ```bash
   curl -s -o /dev/null -w "%{http_code}" https://<USER>.github.io/<REPO>/
   ```
   剛部署完偶爾會先回 404，等 30 秒～1 分鐘再試。

## 完成回報

最後用這個格式回報給使用者：

```
✅ 部署完成！
🌐 上線網頁：https://<USER>.github.io/<REPO>/
📦 程式碼：  https://github.com/<USER>/<REPO>.git
⚙️ Pages 設定：https://github.com/<USER>/<REPO>/settings/pages
之後修改專案，只要再執行一次 /deploy_github_page 就會更新網站。
```

## 安全原則

- 不代替使用者輸入密碼或驗證碼；登入一律由使用者本人在瀏覽器完成。
- 安裝軟體、把 Repo 改為 public 之前，先徵求使用者同意。
- 不使用 `git push --force`，不刪除使用者的 Repo 或分支。
- 推送前確認沒有 `.env`、金鑰、密碼等敏感檔案。
