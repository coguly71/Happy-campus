# 快樂學習學院

兩兄弟共用的學習學園 PWA：小六哥哥 + 小四弟弟，各自檔案與進度。
國語、數學、英語、自然、社會五間學院，小四 25 堂＋小五緩衝 25 堂＋小六 31 堂（含國一先修 10 堂，數學、英文、自然各追加 2 堂），
共 81 堂課、243 題測驗；弟弟先挑戰小五緩衝打底再上小六，哥哥複習小五鞏固基礎。體力制（每日 100 點）、
貓／狗／恐龍寵物 10 級進化、點數商店、錯題本、每日打卡、家長 PIN 專區。

## 使用方式

直接開 GitHub Pages 連結即可使用；手機瀏覽器可「加入主畫面」安裝成 App，離線也能上課。
家長 PIN 預設為 000000（六個 0），首次使用請家長盡快到家長專區改掉，並可改孩子名字。
進度先存在瀏覽器本機；
使用 Google 登入後同步到 Firebase Firestore，換裝置可接續。

## 檔案結構

- `index.html` — 學園本體（課程資料與程式都在裡面）
- `manifest.json` / `sw.js` / `icon-192.png` / `icon-512.png` / `icon-maskable-512.png` — PWA 設定與圖示（上 GitHub Pages 後手機可加入主畫面安裝、離線使用）
- `academy.webp` — 學園主圖
- 全部 11 個檔案平放在倉庫根目錄、沒有任何資料夾，手機逐個選檔上傳 GitHub 即可，不用拖資料夾
- `.nojekyll` — 讓 GitHub Pages 直接照原樣發布（隱藏檔，勿刪）
- `firestore.rules` — Firebase Firestore 規則範本（選配同步時使用）

## Firebase 設定（Google 登入同步）

1. 到 console.firebase.google.com 建專案，啟用 Authentication 的 Google 登入，建立 Firestore。
2. 把 Web 應用程式的 firebaseConfig 填入 `index.html` 開頭的 `FIREBASE_CONFIG`。
3. Authentication → 已授權網域：加入 `<你的帳號>.github.io`。
4. Firestore 規則只允許使用者讀寫自己的 `users/{uid}` 文件（規則範本見學園「上架 GitHub」頁）。

Web 版 apiKey 是公開識別碼、不是密碼；不要把服務帳戶私鑰放進倉庫。

## 版本管理

目前版本 v4（共 81 堂課）。每次改版：覆蓋檔案 → Commit（寫清楚改了什麼）→ 重要版本打 Tag（例如 v1.0.0）。
改版時同步提高 `sw.js` 的 VERSION 與 `index.html` 的 APP_VERSION，使用者下次開啟自動更新。

## 授權

MIT License，自由使用與修改，保留授權聲明即可。
