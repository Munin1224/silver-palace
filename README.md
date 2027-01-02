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

## Pickup 背景圖
- 網站背景係當前限時劇目 UP 角色嘅大圖，加深色漸層遮罩保持文字清晰；頁首會顯示「當前 UP」。
- 背景由 `data.json` 嘅 `pickupSchedule` 驅動，瀏覽器按日期自動揀：灰姑娘（至 2027-01-04 11:59 +08:00）→ 紅薔薇（2027-01-04 12:00 起），唔使人手改。
- 背景圖放 `assets/bg-<slug>.webp`（現有 `bg-cinderella.webp`、`bg-red-rose.webp`，官方宣傳圖，©Elementa），用嚟做頁面背景。發布時要連新背景圖一齊上載 `assets/`。
- 頁首 hero 大圖用較細嘅優化版 `assets/bg-<slug>-hero.webp`（闊 1280、quality ~80；現有 `bg-cinderella-hero.webp`、`bg-red-rose-hero.webp`），`pickupSchedule` 每條同時有 `bg` 同 `hero` 欄位。`index.html` 嘅 hero `<img>` 預設已寫死當前 hero 圖（`loading=eager`、`fetchpriority=high`）兼有 preload，唔使等 data.json fetch 完先有圖，JS 之後按日期換圖；hero 載入失敗會 fallback 去全尺寸 `bg`。換池嗰陣記得同時更新 index.html 預設 hero src／preload，或者靠 JS 換圖（預設圖只係首屏保底）。
- 加下一個池：1) 放新大圖入 `assets/bg-<slug>.webp`（橫圖最好，唔好有劇透真名文字），再整優化版 `assets/bg-<slug>-hero.webp`（闊 1280、quality ~80）；2) 喺 `build_data.py` 嘅 `pickup_schedule` 同 `data.json` 嘅 `pickupSchedule` 各加一條（slug、公開顯示名、bg、hero、starts/ends +08:00）；3) 將上一條嘅 `ends` 改做新池開始前一刻。每日同步重建 data.json 時必須保留 `pickupSchedule`（連 `hero` 欄位），唔好整甩。

- 手機版（≤640px）頁首 hero 用企立繪 `assets/stand-<slug>.webp`（`<picture>` source，JS 按 pickupSchedule 同步換；現有 `stand-cinderella.webp` 600×1062、`stand-red-rose.webp` 800×1416，官方 title page 立繪裁走底部名字字，©Elementa）；電腦版（>640px）保留宣傳大圖 bg/hero。加新池時同時放 stand 圖並喺 schedule 加 `stand` 欄位，index.html 預設 stand srcset/preload 只係首屏保底。
- 頁首 UP banner/hero 本身係快捷鍵（`<button id="hero">`，成幅圖可撳，手機 tap target 大，鍵盤 Tab + Enter/Space 都得）：撳入去會切返角色名冊、展開當前 UP 角色嘅詳情（行裝＋啟示＋四條終局詞條）、捲去嗰度並短暫 highlight；右下角有「撳入去睇<角色>行裝同啟示 →」提示。目標角色由 `pickupSchedule` 嘅 `slug` 決定（而家灰姑娘，2027-01-04 12:00 起自動紅薔薇），slug 必須同 `data.json` characters 嘅 slug 一致；加新池只要 schedule slug 啱，快捷鍵自動跟。
- JPG fallback（2027-01-02 加，修手機 hero 黑框）：`stand-<slug>.jpg`、`bg-<slug>-hero.jpg`、`bg-<slug>.jpg` 均由對應 webp 以 quality 82 轉出。Hero `<picture>` 次序：手機（≤640px）source 用 stand JPG（`type="image/jpeg"`，最兼容）；電腦（>640px）source 用 hero WebP；`<img>` 預設 `src` 係 `bg-cinderella-hero.jpg` JPG，JS 按 `pickupSchedule` 嘅 `heroJpg`／`standJpg` 換圖，載入失敗 fallback 去全尺寸 `bg-<slug>.jpg`。Preload 亦係 JPG。加新池時要同時整 webp 同 jpg 兩套圖，schedule 加 `hero`、`heroJpg`、`stand`、`standJpg` 四個欄位，發布時 JPG 要連同上載 `assets/`。

## 動機（2027-01-02 加）
- 每名已登場角色有 `motiveZh/motiveEn/motiveExclusive/motiveWhy/motiveAlt/motiveImg`，來源係文字攻略（critpick、silverpalacemeta、tlnd、icy-veins、tooltip.gg、gamerch，2026-12-23 至 2027-01-01 查核），唔跟一圖流；專屬優先，通用更強嘅寫入替代欄。
- 動機圖 `assets/motive-<slug>.webp`：前 10 名嚟自 critpick 圖示，後 10 名嚟自 silverpalace.life 動機頁圖裁切。發布要連呢 20 張圖一齊上載。
- `build_data.py` 嘅 `MOTIVES` 表保留欄位，每日同步重建唔會甩。
