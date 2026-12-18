# 快樂學習學院

兩兄弟共用的學習學園 PWA：小六哥哥 + 小四弟弟，各自檔案與進度。
國語、數學、英語、自然、社會五間學院，小四 25 堂＋小五緩衝 25 堂＋小六 31 堂（含國一先修 7 堂，數學、自然各追加 2 堂；英文進階小四 5 堂＋小六 7 堂，依程度提升），
共 81 堂課、243 題測驗；弟弟先挑戰小五緩衝打底再上小六，哥哥複習小五鞏固基礎。體力制（每日 100 點）、
貓／狗／恐龍寵物收藏制（各一隻、舊寵物留著、切換免費）與 10 級進化（Lv.3/6/9/10 需進化寶石，
經驗門檻 Lv.10 共 4455、約 3 週滿級，複習給完整寵物經驗）、進化圖鑑與解鎖獎勵（Lv.10 剪影保密，
家長預覽完整版）、14 個學習成就、每月登入禮包（累計 1/3/7/14/21/28 天）、進化寶石碎片合成、
季節（春櫻/夏海/秋楓/冬雪）與節日（聖誕/新年/萬聖/中秋/端午）商店裝飾、動態寵物、
錯題本、每日打卡、家長 PIN 專區。舊版進度自動遷移：舊寵物成為收藏第一隻，等級不降級，
點數／課程／錯題／打卡／PIN／商店全部保留。

## 使用方式

直接開 GitHub Pages 連結即可使用；手機瀏覽器可「加入主畫面」安裝成 App，離線也能上課。
家長 PIN 預設為 000000（六個 0），首次使用請家長盡快到家長專區改掉，並可改孩子名字。
進度先存在瀏覽器本機；按學園上方「用 Google 登入綁定進度」後同步到 Firebase Firestore，
首次登入會合併本機進度、不遺失，換裝置登入同一帳號可接續。

## 檔案結構

- `index.html` — 學園本體（課程資料與程式都在裡面）
- `manifest.json` / `sw.js` / `icon-192.png` / `icon-512.png` / `icon-maskable-512.png` — PWA 設定與圖示（上 GitHub Pages 後手機可加入主畫面安裝、離線使用）
- `academy.webp` — 學園主圖
- 全部 11 個檔案平放在倉庫根目錄、沒有任何資料夾，手機逐個選檔上傳 GitHub 即可，不用拖資料夾
- `.nojekyll` — 讓 GitHub Pages 直接照原樣發布（隱藏檔，勿刪）
- `firestore.rules` — Firebase Firestore 規則範本（選配同步時使用）

## Firebase 設定（Google 登入綁定）

已設定完成：`index.html` 開頭的 `FIREBASE_CONFIG` 已填入專案 `happy-campus-28301`，
Authentication 已啟用 Google 登入、授權網域 `coguly71.github.io` 已加入、Firestore 已建立。
使用者按學園上方「用 Google 登入綁定進度」即可綁定；首次登入會合併本機進度、不遺失，之後換裝置登入同一帳號自動同步。
Firestore 規則只允許使用者讀寫自己的 `users/{uid}` 文件（規則範本見學園「上架 GitHub」頁，發布後生效）。
若要換成自己的 Firebase 專案：到 console.firebase.google.com 建專案、啟用 Google 登入與 Firestore，
把 Web 應用程式的 firebaseConfig 換進 `FIREBASE_CONFIG`，並在 Authentication 已授權網域加入你的 GitHub Pages 網域。

Web 版 apiKey 是公開識別碼、不是密碼；不要把服務帳戶私鑰放進倉庫。

## 版本管理

目前版本 v8（共 81 堂課）。每次改版：覆蓋檔案 → Commit（寫清楚改了什麼）→ 重要版本打 Tag（例如 v1.0.0）。
改版時同步提高 `sw.js` 的 VERSION 與 `index.html` 的 APP_VERSION，使用者下次開啟自動更新。

## 授權

MIT License，自由使用與修改，保留授權聲明即可。

