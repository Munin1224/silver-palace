# 白銀之城角色行裝同啟示

靜態攻略網站，俾 GitHub Pages 用：用戶 `Munin1224`，倉庫 `silver-palace`，
預期網址 `https://munin1224.github.io/silver-palace/`。

## 檔案
- `index.html` — 單頁網站（角色名冊搜尋、角色詳情、四條終局詞條、終局詞條總覽、版本改動時間線）
- `data.json` — 角色／版本資料，網站開嗰陣讀取
- `assets/<slug>.webp` — 角色頭像（20 名已登場角色；絆生未有圖，網站會顯示首字 placeholder）。發布／更新時要連 `assets/` 資料夾一齊上載，唔好淨上 index.html 同 data.json
- `build_data.py` — 由空間 `gethome` 資料重建 `data.json` 嘅腳本（備用）

## 更新資料
1. 先喺 Muse 空間「白銀之城角色行裝同啟示」確認最新資料（每日自動檢查更新）。
2. 用最新 `gethome` 結果更新 `data.json`（保持同一結構：`characters`、`versions`、`changes`、`lastChecked`）。
3. 本地驗證：`python3 -m json.tool data.json > /dev/null`，再開 `index.html`（要用本地伺服器，唔好直接開檔，因為要 fetch data.json）：
   `python3 -m http.server 8000`，然後開 http://localhost:8000
4. Commit 同 push 去 GitHub `silver-palace` 倉庫，GitHub Pages 會自動重新發布，網址唔變。

## 發布（未做）
- 喺 GitHub 開公開倉庫 `silver-palace`，上載 `index.html`、`data.json`（README 可選）。
- Settings → Pages → Source 揀 `main` 分支根目錄。
- 之後每次更新資料，push 就會自動更新網站。

唔好將密碼或者 token 寫入任何檔案。

## 防劇透顯示規則
- 公開網站唔顯示角色真名／真實身份別名，只用遊戲公開顯示名（例如灰姑娘只寫「灰姑娘」）。
- 之後新角色都跟呢條規則：有得唔顯示真名就唔顯示。
- `build_data.py` 內置 spoiler guard，重建 `data.json` 時會自動剝走已知真名別名；每日同步更新 data.json 前亦要跟呢條規則檢查。
