# 7E 商學院官網｜工程交接說明

給負責搬移網站的工程師。本文件說明網站怎麼組成、怎麼建置、搬到新空間要改哪些設定。
更新紀錄請看 `CHANGELOG.md`。

---

## 1. 網站是什麼

- **純靜態網站**：`build.mjs`（Node.js）把 `templates/`（版型）＋ `content/`（內容）組成 HTML，輸出到 `dist/`。
- **沒有資料庫、沒有伺服器端程式**。表單與 LINE 會員走 Google Apps Script（見第 5 節）。
- **後台**是 [Pages CMS](https://app.pagescms.org)：直接讀寫 GitHub repo 裡的 `content/`、`media/`，存檔即 commit。設定檔是 `.pages.yml`。
- 目前部署：GitHub `7eacademy/7e-website` → Cloudflare Pages（push 自動建置）→ `https://7e-website.pages.dev`

```
GitHub repo ──(Pages CMS 編輯即 commit)──┐
                                        ▼
                         Cloudflare Pages：npm run build → dist/
                                        ▼
                               https://7e-website.pages.dev
```

## 2. 本機建置

需求：Node.js 20 以上。

```bash
npm install          # gray-matter、marked；sharp 為選用（產生縮圖）
npm run build        # 輸出到 dist/（每次會先清空 dist/）
npm run preview      # http://localhost:8080 預覽
```

- `sharp` 裝不起來也能建置，只是課程回顧與文章內圖不會產生壓縮縮圖（會直接用原圖）。
- 建置完成會印出「完成：N 頁」。若出現「還有未套用的 {{ }} 標籤」代表版型或內容欄位不一致。

## 3. 檔案結構

| 路徑 | 內容 |
|---|---|
| `build.mjs` | 建置程式（簡易 Mustache 版型引擎、文章 SEO、結構化資料、sitemap、縮圖、轉址） |
| `templates/pages/*.html` | 各頁版型；`_article.html` 是文章內頁 |
| `templates/partials/*.html` | 共用區塊（head、header、footer、表單、icon…） |
| `content/pages/*.json` | **每一頁的文字與圖片**（後台「頁面文字」編輯的就是這些） |
| `content/articles/*.md` | 最新文章（含 SEO 欄位、FAQ、延伸閱讀） |
| `content/news/*.md` | 最新消息（IG 貼文連結） |
| `content/courses/*.md` | 商業教育課程卡片 |
| `content/recaps/*.md` | 課程回顧 |
| `content/consultants/*.md` | 顧問卡片（`show: false` 為下架） |
| `content/settings.json` | 全站設定：LINE、IG、FB、聯絡資訊、表單網址、網站正式網址、Search Console 驗證碼 |
| `content/forms.json`、`faq-*.json`、`plans.json`、`partners.json` | 表單欄位、FAQ、方案、協力夥伴 |
| `assets/` | `site.css`、`site.js`（選單、輪播、燈箱、表單）、`member.js`（LINE 會員） |
| `images/`、`media/` | 圖片。`media/` 是後台上傳區 |
| `backend/apps-script.gs` | Google Apps Script（表單接收＋LINE 會員），部署在 Google，不在網站主機上 |
| `backend/gen-pages-config.py` | 重新產生 `.pages.yml`（改了 `content/pages/*.json` 結構才需要執行） |
| `.pages.yml`、`pages-config.txt` | Pages CMS 後台設定（兩份內容相同） |
| `deploy/` | 搬到 nginx／Apache 時可參考的設定範例 |

`dist/` 由建置產生，不需版控。

## 4. 搬到新空間：必須處理的事項

### 4-1 網址不帶 .html（重要）
網站所有內部連結、canonical、sitemap 都用「不帶 .html」的網址（例如 `/about`、`/member`）。
Cloudflare Pages 會自動處理；**其他主機要設定**：請求 `/about` 時回傳 `about.html`，請求 `/about.html` 時 301 到 `/about`。
- LINE 登入回呼網址固定是 `https://<網域>/member`，這條沒設好，會員登入會失敗。
- 範例：`deploy/nginx.conf.example`、`deploy/apache.htaccess.example`。

### 4-2 轉址規則
建置時會產生 `dist/_redirects`（Cloudflare／Netlify 格式），內容是舊網址 → 新網址（舊手機版 `/m/`、已下架顧問頁、文章舊網址）。
換到 nginx／Apache 時，請把這些規則轉成對應寫法（範例檔內已附上目前的規則）。

### 4-3 404 頁
建置會產生 `dist/404.html`（目前與首頁相同），請設為主機的 404 頁。

### 4-4 自動建置
內容編輯者用 Pages CMS 改內容，改完只會 commit 到 GitHub。新空間需要「GitHub 有新 commit → 自動 `npm run build` → 上傳 `dist/`」的流程，例如：
- 繼續用 Cloudflare Pages／Netlify／Vercel（直接連 GitHub，設定 build command `npm run build`、output `dist`）；或
- GitHub Actions 建置後以 rsync／FTP 部署到主機。

**沒有自動建置的話，後台改的內容不會出現在網站上。**

### 4-5 換網域時要同步修改

| 項目 | 位置 | 說明 |
|---|---|---|
| 網站正式網址 | 後台「網站設定」→ `site_url`（`content/settings.json`） | 影響 canonical、sitemap、Open Graph、結構化資料 |
| LINE Login 回呼網址 | LINE Developers → Provider「7E商學院」→ LINE Login 頻道（Channel ID 2012270476）→ Callback URL | 加入 `https://<新網域>/member`（保留舊的直到切換完成） |
| Google Search Console | 新增新網域資源 | 驗證碼貼到後台「網站設定 → Google Search Console 驗證碼」，再提交 `sitemap.xml`，並用「網址變更」工具 |
| 舊網址轉新網址 | 舊站（`7e-website.pages.dev`） | 建議整站 301 到新網域，保留搜尋排名 |
| 隱私權政策網址 | LINE Login 的 Email 權限申請 | 使用 `https://<新網域>/privacy` |

## 5. 表單與 LINE 會員（Google Apps Script）

- 程式：`backend/apps-script.gs`，綁定在公司 Google 帳號（7eacademy.unicorn@gmail.com）的試算表「7E官網資料」。
- 網站送出位置：`content/settings.json` 的 `form_endpoint`（Apps Script 網頁應用程式 `/exec` 網址）。
- 功能：
  - 官網表單（顧問預約、企業內訓諮詢、聯絡我們）→ 每種表單一個分頁＋通知信。
  - LINE 會員：`assets/member.js` 走 LINE Login（OAuth 2.1，scope `profile openid email`）→ Apps Script 用 code 換 token、驗證 id_token → 寫入「會員名單」分頁。
- **Channel secret 只存在 Apps Script「指令碼屬性」**（`LINE_CHANNEL_ID`、`LINE_CHANNEL_SECRET`），不在 repo、網站或後台裡。請勿把 secret 放進程式碼。
- 搬主機**不需要**重新部署 Apps Script；只有換網域時要更新 LINE 回呼網址（4-5）。
- 修改 Apps Script 後要「部署 → 管理部署作業 → 編輯 → 版本：新版本 → 部署」，網址不變。
- `form_personal`、`form_biz`、`form_four`、`form_beast` 是另外四支外部報名表單（Google Apps Script），由業主維護。

## 6. 後台（Pages CMS）

- 登入：https://app.pagescms.org，用有 repo 權限的 GitHub 帳號。
- 若 repo 換位置或改名，需在 Pages CMS 重新連結；`.pages.yml` 不用改。
- 後台分類依網站選單排列（首頁、選單・頁尾、關於7E、顧問團隊、最新文章、最新消息、品牌行銷服務、企業內訓、商業教育課程、品牌公關經理人、聯絡我們、加入會員、網站設定）。
- `content/pages/*.json` 新增或刪除欄位後，執行 `python3 backend/gen-pages-config.py` 重新產生 `.pages.yml`（需 PyYAML）。一般改內容不用。
- 圖片欄位：後台存的路徑可能是 `/media/...`，建置時會自動去掉開頭斜線。
- 文章內文是 rich-text（存成 Markdown），內文插入的 `media/` 圖片建置時會壓成 1280px 寬。

## 7. 新增一個頁面的做法

1. 新增 `templates/pages/<name>.html`（參考 `pr-manager.html`）。
2. 新增 `content/pages/<name>.json`。
3. 在 `build.mjs` 的 `PAGES` 陣列加一行 `['<name>', '頁面標題', '<選單 key>']`，並加入 `RESERVED`。
4. 在 `backend/gen-pages-config.py` 的 `PAGES` 與 `LAYOUT` 加入，執行後更新 `.pages.yml`。
5. 要出現在選單：後台「選單・頁尾・共用區塊 → 上方選單」新增。

## 8. 安全與內容規範（業主要求）

- 不公開顧問個人電話、Email、LINE 或 QR code，一律走 7E 官方管道。
- 不公開講師／顧問費用與合作方內部報價；職能四獸計算方式為商業機密，不得公開。
- 商業機密或重要課程內容的照片需模糊處理（人像不受影響）。
- `templates/partials/head.html` 內有防止右鍵、F12、Ctrl+U 的腳本，HTML 輸出時也會壓縮成一行。這只能擋一般訪客。
- repo 裡沒有任何密碼或金鑰；Apps Script 端的密鑰請勿移入 repo。

## 9. 外部服務帳號一覽（請向業主確認權限）

| 服務 | 用途 |
|---|---|
| GitHub `7eacademy/7e-website` | 原始碼與內容 |
| Cloudflare Pages | 目前的主機與自動建置 |
| Pages CMS | 後台 |
| Google（7eacademy.unicorn@gmail.com） | Apps Script、試算表「7E官網資料」、Search Console |
| LINE Developers（Provider：7E商學院） | LINE Login 頻道 2012270476；官方帳號 @781gijbe |
