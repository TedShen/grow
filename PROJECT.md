# grow.tedshen.link — 專案說明與維護紀錄規範

> 這是本專案唯一的交接入口。**任何人（含 AI 助手）對本專案做任何作業，前後都必須讀這份文件，做完必須按文末規範留下紀錄。**
> 舊的 `BLOG-TODO.md` 為歷史文件，內容若與本文衝突以本文為準。

- 網站：https://grow.tedshen.link（Ted ｜ 財務教練）
- 本機路徑：`C:\dev\grow`（刻意不放 OneDrive）
- 技術：Astro 7.2.10（Content Layer API）、Node >= 22.12（本機 v24.18）、GitHub Pages + GitHub Actions 部署
- Repo：`TedShen/grow`（Public，branch `main`）

---

## 1. 這是什麼專案

沈裕德 Ted 的財務教練個人站。定位：**工程師出身的財務教練**。主線是獲客（資產活化、財務規劃），副線是個人學習紀錄（身心靈成長、軟體與工程、保險學習），用同一個站承載以節省維護成本與集中 SEO 權重。

路由一覽：

| 路由 | 來源 | 說明 |
|---|---|---|
| `/` | `src/pages/index.astro` | 首頁 landing（Hero、服務 Zone、見證、最新 3 篇 blog、官方管道、防冒用、CTA） |
| `/about/` | `src/pages/about.astro` | 關於我（品牌故事精簡版＋服務＋官方管道，Person schema） |
| `/blog/` | `src/pages/blog/index.astro` | 主線列表（只顯示 `draft: false`） |
| `/blog/[slug]` | `src/pages/blog/[slug].astro` | 主線文章，頁尾 `FooterCTA variant="blog"`（有 LINE CTA） |
| `/notes/` | `src/pages/notes/index.astro` | 副線列表；若有保險分類文章則顯示合規提示 |
| `/notes/[slug]` | `src/pages/notes/[slug].astro` | 副線文章；`保險學習` 分類上下各放合規聲明，頁尾 `variant="notes"`（無招攬） |
| `/area/taipei-zhongshan/`、`/area/taipei-beitou/` | `src/pages/area/<slug>.astro` | 〈你家這一帶〉區域頁（政府開放資料：建照、都更、人口）。內容片段由 `taipei-redev` 產生，見 §3.1 |
| `/disclaimer` | `src/pages/disclaimer.astro` | 免責聲明（保險／投資／外部連結） |
| `/404` | `src/pages/404.astro` | 自訂 404（sitemap 自動排除，不用加 redirect） |
| `/rss.xml` | `src/pages/rss.xml.js` | **只收 blog**，notes 不進主 feed |
| `/sitemap-index.xml` | `@astrojs/sitemap` 自動產生 | 需 `astro.config.mjs` 有設 `site` |

## 2. 關鍵檔案索引

```
astro.config.mjs          site、trailingSlash、redirects（見 §4）、sitemap lastmod 自動萃取（讀 frontmatter，發文不用手動改）
public/CNAME              自訂網域（只能放這裡，見 §4.1）
public/avatar.jpg         頭像｜public/og.jpg 1200×630 預設分享圖｜public/robots.txt
src/consts.ts             全站唯一真相：SITE_URL、LINE_URL、FORM_URL、社群、EMAIL、HUB/DEV/PROTECT、PERSON、CLOUDFLARE_BEACON_TOKEN（空=不輸出追蹤碼）
src/content.config.ts     Content Collections 定義（blog / notes，見 §3）
src/content/blog/*.md     主線文章
src/content/notes/*.md    副線文章
src/layouts/Base.astro    <head>、canonical、OG、JSON-LD、導覽列、頁尾、全站 CSS
src/lib/schema.ts         personSchema / websiteSchema / blogSchema / articleSchema
src/components/FooterCTA.astro        variant="blog" 有 LINE CTA；variant="notes" 無招攬
src/components/OfficialChannels.astro 官方管道＋防冒用聲明（首頁引用）
.github/workflows/deploy.yml          withastro/action 建置＋部署 Pages
src/pages/area/*.astro    區域頁外殼：套 Base、填 LINE_URL、areaPageSchema
src/data/area/<slug>.html 區域頁內容片段（產生器輸出，勿手改）＋ <slug>.json（title/description/資料集）
drafts/                   不進 build 的草稿（見 §6）
_backup/                  舊 index.html / CNAME 備份，已 gitignore，勿刪勿提交
```

## 3. 內容模型

`src/content.config.ts`（Astro 7 Content Layer 寫法，注意不是舊的 `src/content/config.js`）：

- 共用欄位：`title`、`description`（必填手寫，影響搜尋點擊率）、`pubDate`（`z.coerce.date()`）、`updatedDate?`、`tags[]`、`cover?`、`draft`（預設 `false`）
- `blog` loader `src/content/blog`，`category` 只能是 `資產活化`、`財務規劃`
  - ⚠️ `買房與房貸` 已於 2026-09-04 下架，不要再用（舊 TODO 曾列此分類）
- `notes` loader `src/content/notes`，`category` 只能是 `身心靈成長`、`軟體與工程`、`保險學習`
- 取資料：`getCollection('blog'/'notes')`，單篇 slug 用 **`entry.id`**（不是 `entry.slug`）；渲染用 `import { render } from 'astro:content'` + `await render(entry)` 取 `Content`
- 列表／首頁一律過濾 `draft: true`；正式環境不上草稿
- Slug 規則：**英文語意化、不放日期**（例 `house-construction-process`）。日期進 URL 會讓文章顯舊
- 現有文章（截至 2026-09-18）：`blog/why-engineer-to-coach`、`blog/house-construction-process`、`blog/idle-property-revitalization`、`notes/insurance-learning-note`

### 3.1 區域頁〈你家這一帶〉

- 資料與產生器在姊妹專案 `P:\Claude_Project\dev\taipei-redev`（`README.md` 有重跑步驟與口徑）
- 流程：`python scripts/build.py <原始資料>` → 每區寫 `notes/<slug>.html`（Ted 原創段落）→ `python scripts/make_page.py 中山區 taipei-zhongshan` → 把 `astro/<slug>.html`、`astro/<slug>.json` 複製到本專案 `src/data/area/` → 複製一份 `src/pages/area/taipei-zhongshan.astro` 改 import 檔名 → `astro.config.mjs` 靜態頁 lastmod 清單加一行
- 片段裡 LINE 連結是 `__LINE_URL__` 佔位字，由 .astro 在 build 時換成 `consts.ts` 的 `LINE_URL`（§4.6）
- CSS 全部限定在 `.area` 底下，不影響全站
- **沒有 Ted 原創段落的區不上線**（AdSense「缺乏價值的內容」教訓）
- 頁面不出現買房、房貸、轉貸、增貸，不談價格，不列實施者

## 4. 硬性約束（不可違反，改壞會直接斷站或違規）

1. **`CNAME` 必須在 `public/`**，放根目錄會被 build 清掉，自訂網域失效。
2. **Pages Source 必須是 GitHub Actions**（不是 Deploy from a branch）。工作流程見 `.github/workflows/deploy.yml`，push 到 `main` 即部署。改完到 Settings → Pages 確認，外加驗證 HTTPS 憑證與 LINE 選單左上格 `#services` 錨點。
3. **`trailingSlash: 'always'`** — canonical、sitemap、站內連結全部統一尾斜線。`Base.astro` 會自動補斜線組 canonical；寫連結時手寫尾斜線（`/blog/slug/`）。
4. **舊網址 redirect 要保留**：`astro.config.mjs` 內 `/blog/house-construction-process_1` → `/blog/house-construction-process/`。已分享出去的連結不可斷，新增 slug 更名時比照加一條。
5. **保險合規（主副線分離的真正原因）**：
   - `/notes` 保險文章頁尾**不可放**「加 LINE 幫你規劃」類 CTA（靠 `FooterCTA` 的 `variant` prop 控制，勿繞過）。
   - 保險分類的列表頁＋文章頁頂端各一行：「個人學習紀錄，非保險商品招攬」＋連到 `/disclaimer`；文章頁底部再加一次短聲明。
   - 寫作只寫「我學到什麼」，不寫「你應該買什麼」；不提具體商品名、保費數字、各家比較。
   - 未辦事項：向所屬公司法遵確認個人網站送審門檻（辦了要在 §7 登記）。
6. **LINE／聯絡網址一律吃 `src/consts.ts` 常數**（build 時 render 進 `href`），不准在頁面 hardcode，也不准用 runtime JS 塞連結。`LINE_URL=https://lin.ee/TWsPv3R`，`FORM_URL=https://forms.gle/GiRtwnPKxajizTHd6`。
7. **JSON-LD 改 `src/lib/schema.ts`＋`src/consts.ts`，不要各頁手刻**。`PERSON.sameAs` 目前含 HUB、DEV、PROTECT、Threads、IG、LINE；`knowsAbout` 必須是網站上實際有的服務，不可虛構。
8. **RSS 只收 blog**。notes（含保險）不進主 feed。
9. **LINE 圖文選單與網站路由連動**：左上「我的服務」→ `/#services`、右上「最新活動」→ 傳送文字觸發自動回應、右下「我想諮詢」→ 問卷；左下格待確認（舊紀錄寫「關於我」→ `/`，但 2026-09-18 Ted 確認現況選單上沒有此格，待對照後台重填）。`/about/` 上線與選單無關，不需改選單。改網站路由或錨點 `id` 時要同步更新選單。

## 5. 基礎設施速查

- DNS：Cloudflare，`grow` CNAME → `TedShen.github.io`
- Email：Cloudflare Email Routing，`ted@tedshen.link` → Gmail（只能收）
- 官方帳號：Threads／IG `@tedshen.grow`；身分正本頁 `https://tedshen.link`；軟體線 `https://dev.tedshen.link`；保險服務 `https://protect.tedshen.link`（grow 的 Notes 不連過去，只在 `sameAs` 宣告同一人）
- 色票（沿用，圖文選單已對齊）：`--brand: #1f9d6b`、`--brand-dark: #157a52`、`--line: #06c755`
- 常用指令（專案根目錄執行）：`npm install`、`npm run dev`（localhost:4321）、`npm run build`、`npm run preview`

## 6. 已知待辦（接手先看這裡）

- [x] `/about` 頁（2026-09-18 已上線：`src/pages/about.astro`，品牌故事精簡版＋服務＋官方管道）
- [ ] `drafts/software.astro` 軟體接案導流頁：2026-09-15 寫好暫緩。上線時搬回 `src/pages/`，並在 `Base.astro` 頁尾導覽加連結
- [ ] 頭像換真實照片（現為 watermark 版 `avatar.jpg`）
- [ ] 第一批主線文章：閒置房地活化（已發 2026-09-18）、品牌故事（已發）；危老都更地主問建商問題待寫；保單健檢類注意合規放 notes
- [ ] 法遵確認：個人網站送審門檻、「財務教練」對外行銷素材可用性、富足家內容不重複原則（寫自己視角，結尾連回 everrich.vip）
- [ ] 〈你家這一帶〉：其他 11 區待 Ted 寫段落；`/area/` 入口頁待做（做好後區域頁麵包屑加上一層）
- [ ] 行銷節奏（FB/IG/Threads）、AdSense（等流量穩定再說）均未定，不要擅自加追蹤碼

## 7. 未來作業紀錄規範（必讀必做）

**任何作業**（改文案、加文章、調樣式、改設定、修 bug、加頁面、動基礎設施）都適用，不分大小。

### 7.1 動手前

1. 先讀本文 §4 硬性約束＋ §6 待辦，確認本次作業不踩線。
2. 大改動先 `npm run dev` 確認現狀；涉及部署／DNS／LINE 選單的，先在 PR 或工作記錄寫影響範圍。

### 7.2 動手後必須更新的三處

1. **本文**：架構、路由、分類、約束、待辦若有變化，直接改對應章節（不要只寫在 commit message）。
2. **文末 Work Log（§8）**：加一筆，格式見 7.3。不寫＝沒做完。
3. **Git commit**：小而清楚，一個 commit 只做一件事。例：`Publish post: <slug>`、`Fix canonical trailing slash`。不要把「順手改」塞進無關 commit。

### 7.3 Work Log 格式（複製貼上）

```md
### 2026-09-18 — <作業標題>（作業人：xxx）
- 動機：
- 變更：檔案／設定／內容（列路徑）
- 驗證：`npm run build` 過／dev 目測／已上線確認（擇實填寫）
- 影響：SEO／合規／LINE 選單／舊連結（無則寫「無」）
- 後續待辦：
```

### 7.4 文章發布檢查清單（發文必跑）

- [ ] frontmatter 齊全：`title`、`description`（手寫）、`pubDate`、`category`（只能用 §3 枚舉）、`tags`、`draft: false`
- [ ] 外部連結原則：結尾 CTA 只留 LINE（不固定連 everrich.vip）；只有內文實質引用富足家資源時才連一次（自然錨文字）
- [ ] slug 英文語意化；更名舊 slug 要在 `astro.config.mjs` 加 redirect
- [ ] 保險主題 → 放 `notes` ＋合規聲明＋`variant="notes"`；非保險獲客文 → 放 `blog` ＋ `variant="blog"`
- [ ] `npm run build` 通過，抽查 canonical／OG／sitemap／RSS 有收錄新文

---

## 8. Work Log（按時間倒序，新紀錄加在最上面）

### 2026-12-18 — Notes〈保單健檢〉title／description 對準查詢「保單健檢」（作業人：AI 助手，SEO 排程每日改善）
- 動機：GSC 11/19–12/16（28 天）查詢「保單健檢」11 曝光、8.6 名、0 點擊，是 grow 曝光第二多的查詢；原 title「保單健檢：我最近學到的觀念」沒有說出內容
- 變更：`src/content/notes/insurance-learning-note.md` frontmatter title 改「保單健檢先看什麼？我重新釐清的 3 個基本觀念（個人學習筆記）」，description 改列出內文既有的 3 個觀念；內文、URL、pubDate 不變；仍是個人學習筆記，不提商品、不放保費、不招攬，不連 protect
- 驗證：`npm run build` 通過；上線後開網址確認
- 影響：SEO（title／description）；合規：維持非招攬筆記定位；LINE 選單無
- 後續待辦：改 title 1～3 週看 CTR，2027-01-08 用 GSC 比較改前 11/28–12/17 與改後同天數的曝光、CTR、排名（曝光 < 20 就延 2 週）；3 週內不再改這兩處

### 2026-12-16 — 〈危老條例 2027 到期〉title／description 改回 11/11 以前的版本（作業人：AI 助手，SEO 排程每日改善）
- 動機：11/11 改 title／description（c6b56ad）的驗收結果無效——改前 10/10–11/11 vs 改後 11/12–12/14（各 33 天）：43 曝光 1 點擊 2.3% 5.7 名 → 29 曝光 0 點擊 9.3 名
- 變更：`src/content/blog/urban-renewal-2027-deadline.md` frontmatter title、description 換回 c6b56ad 之前的原文（git 取回，一字未改）；內文、URL 不變
- 驗證：`npm run build` 通過；上線後開網址確認
- 影響：SEO（title／description）；合規無；LINE 選單無
- 後續待辦：改 title 2～3 週見效，2027-01-06 用 GSC 比較改前 11/23–12/15 與改後同天數的曝光、CTR、排名；3 週內不再改這兩處

### 2026-12-04 — 文章頁自動加「延伸閱讀」（作業人：AI 助手，SEO 排程每日改善）
- 動機：文章之間的內部連結原本全靠手動在內文加，新文上線後舊文要一篇篇補；北投區域頁（11/24 上線）12/04 網址審查仍「已找到-尚未建立索引」、0 曝光；grow 11/25–12/01 共 45 曝光，主要在 7599（22 曝光 11 名）、危老 2027（10 曝光 6.6 名）、收到都更提案（5 曝光 5.8 名，已索引）
- 變更：`src/pages/blog/[slug].astro` 文末（回列表連結前）加「延伸閱讀」：同分類 +1、每個相同標籤 +1，取最高 3 篇（同分取較新）；分類為「資產活化」的文章另加一行連到 `/area/taipei-zhongshan/`、`/area/taipei-beitou/`。文案沒有新增數字或宣傳字眼；不連 protect
- 驗證：`npm run build` 通過（17 頁），檢查 dist 8 篇文章的延伸閱讀清單都正確；上線後開網址確認
- 影響：SEO（內部連結，8 篇文章都多了 1～3 條文章互連，6 篇資產活化文章多了區域頁入口）；合規無；LINE 選單無
- 後續待辦：內部連結 1～3 週見效，2026-12-25 用 index_inspect 看北投頁是否被檢索／索引、GSC 看 grow 文章頁曝光（改前 11/25–12/01：文章頁合計 40 曝光、0 點擊）

### 2026-11-30 — 首頁與部落格列表加「你家這一帶」區域頁入口（作業人：AI 助手，SEO 排程每日改善）
- 動機：北投區域頁（11/24 上線）11/30 網址審查從「Google 不認識」變成「已找到-尚未建立索引」；兩個區域頁原本只靠文章內連結與 sitemap，首頁（已索引，11/14 檢索）與 /blog/（已索引）都沒有入口
- 變更：`src/pages/index.astro`「最新分享」區 Notes 按鈕下加一行連到 `/area/taipei-zhongshan/`、`/area/taipei-beitou/`（＋`.area-links` 樣式）；`src/pages/blog/index.astro` 文章列表下加「你家這一帶」小節，連同樣兩頁；文案只描述頁面內容（新建執照、都更核定、人口老化，政府開放資料），沒有新增數字
- 驗證：`npm run build` 通過；上線後開網址確認
- 影響：SEO（內部連結）；合規無；LINE 選單錨點 `#services` 未動
- 後續待辦：預期 1～3 週內北投頁被檢索／索引，2026-12-21 用 index_inspect 驗收（改前：北投「已找到-未索引」、0 曝光；中山 11/21–11/27 0 曝光）

### 2026-11-26 — 中山區、北投區兩個區域頁互相加連結（作業人：AI 助手，SEO 排程每日改善）
- 動機：北投區域頁（11/24 上線）GSC 網址審查仍「Google 不認識」；中山區域頁已有曝光，但兩頁之間沒有互連，北投只靠危老 2027 文一個入口
- 變更：`src/data/area/taipei-zhongshan.html` #ted 段末加一句連到 `/area/taipei-beitou/`；`src/data/area/taipei-beitou.html` #ted 段末加一句連到 `/area/taipei-zhongshan/`；數字與內文未改
- 驗證：`npm run build` 通過；上線後開網址確認
- 影響：SEO（內部連結）；合規無
- 後續待辦：預期 1～3 週內北投頁被檢索，12/17 用 index_inspect 驗收

### 2026-11-25 — 〈台北公辦都更 7599〉改 title／description（作業人：AI 助手，SEO 排程每日改善）
- 動機：GSC 10/26–11/22 此頁 12 曝光、0 點擊、平均 12.3 名；可見查詢為「7599」「7599專案」「7599懶人包」「都更7599」，原 title 沒有「專案」「懶人包」
- 變更：`src/content/blog/taipei-7599-public-urban-renewal.md` title「台北公辦都更 7599 是什麼？三個階段、75% 和 90% 的門檻一次看懂」→「台北公辦都更 7599 專案懶人包：三個階段、75% 和 90% 門檻一次看懂」；description 開頭加「懶人包：」；內文與事實未改
- 驗證：`npm run build` 通過；上線後開網址確認
- 影響：SEO（title／description）；網址不變
- 後續待辦：預期 Google 重新檢索後 1～3 週見效，2026-12-16 驗收（比改前 12 曝光、0 點擊、12.3 名）；12/16 前不要再改此頁 title／description

### 2026-11-24 — 發布〈三個判斷方法，分辨一個案子能不能碰〉（作業人：AI 助手，Ted 11/24 要求修 404）
- 動機：Threads 自動發文的第二則連到這篇，但它還是草稿（draft: true），網址 404。Ted 要求修正
- 變更：`src/content/blog/three-checks-before-you-commit.md` draft 改 false、pubDate 改 2026-11-24（首次公開日）；內文未改
- 驗證：`npm run build` 通過，dist 有該頁
- 影響：新文章上線（防詐／風險判斷），進 sitemap 與 llms.txt
- 後續待辦：threads-autopilot 的寫稿與發文前檢查加上連結存在檢查

### 2026-11-24 — 新增區域頁〈你家這一帶・臺北市北投區〉（作業人：AI 助手，Ted 11/24 同意 SEO 待辦）
- 動機：成長計畫的「一個東西一頁」區域頁；Ted 11/23 回覆下一個區域頁候選北投、三重（三重屬新北，現有資料只涵蓋臺北市，先做北投）
- 變更：`taipei-redev` 新增 `notes/taipei-beitou.html`（「這一區怎麼讀」，只依頁面上三份開放資料判讀：新建執照件數與戶數全市第 1、都更核定 2021 年以來 14 件排第 7、14 件全為民間自辦重建且集中在明德／奇岩／唭哩岸／復興崗站、老化比例最高的里；第三人稱，不寫成 Ted 的經驗）→ `make_page.py 北投區 taipei-beitou` → 複製到 `src/data/area/`；新增 `src/pages/area/taipei-beitou.astro`；`astro.config.mjs` lastmod 清單加北投；〈危老條例 2027 到期〉文末區域頁那句加北投連結；§2 檔案索引
- 查證：危老條例修法 11/24 搜尋仍未見三讀通過（10/23 媒體仍寫申請至 2027/5/31），頁面「草案還在審議中」維持
- 驗證：`npm run build` 通過；上線後開網址確認
- 影響：新增公開 URL `/area/taipei-beitou/`（進 sitemap）。預期索引 1～4 週、曝光 2～6 週，2026-12-22 驗收
- 後續待辦：資料（建照至 2026/8、都更至 2025/8）更新時重跑；三重要另找新北市開放資料

### 2026-11-23 — npm audit fix：fast-xml-parser（作業人：AI 助手，Ted 11/23 同意資安待辦）
- 動機：npm audit 有 1 個 low（fast-xml-parser ≤ 5.11.2，建置期間接相依），資安日報 11/11 起列為待辦
- 變更：只動 `package-lock.json`（npm audit fix，同大版本），package.json 未動
- 驗證：npm audit 0；`npm run build` 通過；部署後首頁與文章頁正常
- 影響：無（線上仍是純靜態 HTML，網站文案未動）
- 後續待辦：無

### 2026-11-22 — 加 /llms.txt、/version.json，Person knowsAbout 補三個主題（作業人：AI 助手，Ted 11/22 要求學 houseguide.ai 的技術做法）
- 動機：讓 ChatGPT、Claude、Perplexity 推薦時講得對；部署後能確認線上版本
- 變更：新增 `src/pages/llms.txt.ts`（摘要、引用注意事項，自動列部落格、地區資料頁、學習筆記）、`src/pages/version.json.ts`（GitHub Actions 的 commit 編號與建置時間）；`src/lib/schema.ts` Person knowsAbout 加「公辦都更、閒置房產活化、老屋改建流程」（三篇既有文章的主題）
- 驗證：`npm run build` 通過；dist 有 llms.txt 與 version.json，不在 sitemap
- 影響：SEO／GEO；無新頁面、無合規變更（網站文案未動）
- 後續待辦：無

### 2026-11-20 — 兩篇有曝光的都更文加連結到〈收到都更提案，怎麼確認是不是真的？〉（作業人：AI 助手，SEO 每日改善）
- 動機：GSC index_inspect（11/20）新文 verify-urban-renewal-proposal 仍「Google 不認識」；目前只有 7599 文連過去。〈2027 到期〉（11/11–11/17：9 曝光、6.3 名）與〈都更為什麼要那麼久〉（3 曝光、10.7 名）是 grow 有曝光的頁
- 變更：`urban-renewal-2027-deadline.md`「所以該做什麼」第二點、`why-urban-renewal-takes-so-long.md`「等待的時候」第一點各加一句內部連結；title／description 未動
- 驗證：`npm run build` 通過；上線後開網址確認連結存在
- 影響：SEO（內部連結）；無新 URL、無合規變更
- 後續待辦：內部連結預期 1～3 週見效，12/11 用 index_inspect 看新文是否被檢索／索引

### 2026-11-19 — 新文章〈收到都更提案，怎麼確認是不是真的？〉（作業人：AI 助手，Ted 11/19 同意寫）
- 動機：Ted 11/19 回覆素材問題：屋主「怕被收錢，覺得投資就是詐騙，直覺覺得詐騙的都不太願意聽下去」，並同意寫這篇。title 依規則不放「詐騙」
- 變更：新增 `src/content/blog/verify-urban-renewal-proposal.md`（都市更新條例第 3、22、26、27、32、37 條逐條核對全國法規資料庫原文；台北市都更處案件查詢、公展公聽會公告、常見問答；新北都更案件查詢與推動師；Ted 的觀察標明為他實際遇到的屋主反應）；〈台北公辦都更 7599〉文末加一句連到新文
- 驗證：`npm run build` 通過；上線後開網址確認
- 影響：SEO（新 URL、內部連結）；合規：不談買房房貸、不招攬特定案子、不提富足家，附立場說明
- 後續待辦：新頁預期 1～4 週被索引、2～6 週開始有曝光，12/17 驗收；上線當天請 Ted 在 GSC 要求建立索引

### 2026-11-18 — 〈危老條例 2027 到期〉內文加連結到〈台北公辦都更 7599〉（作業人：AI 助手，SEO 每日改善）
- 動機：GSC index_inspect（11/18）〈台北公辦都更 7599〉為「已檢索－目前未建立索引」（上次檢索 11/02）；〈2027 到期〉是 grow 曝光最多的頁（11/09–11/15：9 曝光、平均排名 6.8），三篇都更文中只缺這條連結
- 變更：`src/content/blog/urban-renewal-2027-deadline.md`「所以該做什麼」第二點加一句內部連結；title／description 不動（11/11 剛改，等數據）
- 驗證：`npm run build` 通過；上線後開網址確認連結存在
- 影響：SEO（內部連結）；無新 URL、無合規變更
- 後續待辦：內部連結預期 1～3 週見效，12/09 用 index_inspect 看 7599 是否被索引

### 2026-11-12 — 準備搬到 Cloudflare Pages：加 `.node-version`（作業人：AI 助手，Ted 指示「其他網站也搬」）
- 動機：Ted 11/12 指示 dev 以外的站也從 GitHub Pages 搬到 Cloudflare Pages，之後 repo 改私有
- 變更：新增 `.node-version`（22），讓 Cloudflare Pages build 用 Node 22；部署流程尚未切換（GitHub Pages 照常）
- 驗證：`npm run build` 通過，`dist/404.html` 存在
- 影響：無內容、URL 或合規變更
- 後續待辦：建立 Cloudflare Pages 專案 → pages.dev 驗證 → 切自訂網域 → 移除 `deploy.yml`、更新 §5

### 2026-11-11 — 〈危老條例 2027 到期〉改 title／description（作業人：AI 助手，Ted 11/11 要求每天持續改善）
- 動機：SEO 日報（GSC 10/12–11/08）此篇累計約 20 曝光、平均排名約 5、0 點擊；原標題「危老條例要修了：2027 年 5 月 31 日這條線，你在哪一邊？」沒有直接對到讀者搜尋的「危老 2027 到期／修法」
- 變更：`src/content/blog/urban-renewal-2027-deadline.md` frontmatter title、description（只重排文中既有事實，沒有新增數字或說法）；URL 不變
- 驗證：`npm run build` 通過
- 影響：SEO；無新 URL、無合規變更
- 後續待辦：約 2～3 週後（11/25～12/02）在 GSC 比較此頁 CTR，若排名明顯下滑就改回

### 2026-11-09 — 安全性更新：astro 7.2.10 → 7.4.7、相依套件修補（作業人：AI 助手，Ted 同意）
- 動機：npm audit 8 項（high 6、moderate 2），含 astro JSX／MDX XSS（GHSA-98hj-9722-w3j8）、View Transitions CSS 注入，以及 devalue、sharp、vite、undici、zod、smol-toml、source-map-js；都在 build／dev 期，線上是純靜態 HTML
- 變更：`package.json`（astro ^7.4.7）、`package-lock.json`（npm audit fix，未用 --force，不跨大版本）
- 驗證：`npm audit` 0 項；`npm run build` 通過（14 頁）
- 影響：無內容、URL 或合規變更
- 後續待辦：無

### 2026-11-06 — 三篇都更文章互加內部連結（作業人：AI 助手，Ted 同意）
- 動機：SEO 日報 11/06（GSC 10/28–11/03 grow 曝光 3→18，〈2027 都更期限〉排名 5.4）；讓新文〈都更為什麼要那麼久〉從已有曝光的頁面被找到
- 變更：`src/content/blog/taipei-7599-public-urban-renewal.md`（「三條路」段後加一段，連 why-urban-renewal-takes-so-long、urban-renewal-2027-deadline）；`urban-renewal-2027-deadline.md`（「所以該做什麼」第二點後加一句連 why-urban-renewal-takes-so-long）；`why-urban-renewal-takes-so-long.md`（「等待的時候」加一點連 urban-renewal-2027-deadline）
- 驗證：見 commit 前 `npm run build`
- 影響：SEO 內部連結；無新 URL、無合規變更
- 後續待辦：無

### 2026-11-02 — 發布指南：都更為什麼要那麼久（作業人：AI 助手，素材來自 Ted 的回答）
- 動機：SEO 週報（GSC 10/24–10/30 grow 曝光 5→13，都更長尾文排名前 10）；A 線關鍵字「都更 為什麼那麼久」
- 變更：新增 `src/content/blog/why-urban-renewal-takes-so-long.md`（`draft: false`，分類 `資產活化`）；內連 7599 指南
- 內容依據：都市更新條例（113-11-13 修正）第 22、32、33、37、48、53 條，全國法規資料庫原文核對；Ted 的觀察只有兩句（前段整合最常卡、整合後公部門流程本來就比較久），文中標明為個人觀察
- 驗證：`npm run build` 通過（14 頁）；sitemap、RSS 已收錄；canonical 正確
- 影響：新增公開 URL `/blog/why-urban-renewal-takes-so-long/`
- 後續待辦：上線後到 Search Console 要求建立索引（Ted 手動）

### 2026-10-02 — 新增區域頁：臺北市中山區（作業人：AI 助手，Ted 撰寫判讀段落）
- 動機：免費開放資料工具〈你家這一帶〉第一版上線
- 變更：新增 `src/pages/area/taipei-zhongshan.astro`、`src/data/area/taipei-zhongshan.{html,json}`；`src/lib/schema.ts` 加 `areaPageSchema`；`astro.config.mjs` 靜態頁 lastmod 清單加區域頁；`urban-renewal-2027-deadline.md` 加一句內連到區域頁並設 `updatedDate: 2026-10-02`；本文 §1 路由、§2、§3.1、§6
- 驗證：見本筆 commit 前的 `npm run build` 與本機預覽
- 影響：新增公開 URL `/area/taipei-zhongshan/`（進 sitemap，不進 RSS）；危老文章 lastmod 更新
- 後續待辦：其他區段落；`/area/` 入口頁；上線後到 Search Console 提交網址

### 2026-09-18 — BLOG-TODO 舊規則刪線作廢（作業人：AI 助手，Ted 裁示）
- 動機：承上條決議，Ted 指示把舊規則拿掉
- 變更：`BLOG-TODO.md` 富足家內容原則行，`結尾再連回 everrich.vip` 刪線作廢（沿用該文件既有體例）；效力以 `PROJECT.md` §7.4 為準
- 驗證：文件 only，無程式變更
- 影響：無
- 後續待辦：無

### 2026-09-18 — 決議：拿掉「每篇結尾固定連 everrich.vip」（作業人：AI 助手建議，Ted 裁示）
- 動機：舊規則（BLOG-TODO 富足家內容原則後半）的 SEO／行銷效益評估
- 變更：§7.4 發文檢查清單加外部連結原則；BLOG-TODO 原文凍結不動（歷史文件，衝突以本文為準）
- 驗證：實抓 everrich.vip 確認——Shopline 商城站、自有文章專欄、獨立 LINE（@rpm4922h，非 grow 的 LINE）
- 影響：已發三篇維持不連；未來只在實質引用時連
- 後續待辦：無

### 2026-09-18 — 發布主線第三篇：閒置房地活化（作業人：AI 助手起草，Ted 定稿）
- 動機：第一批主線文章（§6 待辦）
- 變更：`src/content/blog/idle-property-revitalization.md`（`draft: false`）；分類 `資產活化`；`PROJECT.md` §3／§6 同步
- 驗證：檢查清單全過——build 通過；頁面／sitemap（含 lastmod 2026-09-18，`/blog/` 自動跟著更新）／RSS 皆收錄；canonical、og:type=article、BlogPosting＋Organization publisher、內連五關舊文皆確認
- 影響：新增公開 URL `/blog/idle-property-revitalization/`；everrich 連結未放（待 Ted 決定）
- 後續待辦：下一篇候選「危老都更地主問建商問題」，可回連本篇合作段落

### 2026-09-18 — 起草主線第三篇：閒置房地活化（作業人：AI 助手，Ted 定稿中）
- 動機：第一批主線文章之「手上有閒置的房或地，可以怎麼活化」（§6 待辦）
- 變更：新增 `src/content/blog/idle-property-revitalization.md`（`draft: true`，不上線）；分類 `資產活化`，內連五關舊文
- 驗證：`npm run build` 通過（frontmatter schema 合法）；草稿未進 sitemap／dist／RSS
- 影響：無（草稿不渲染）
- 後續待辦：Ted 改寫定稿 → 翻 `draft: false` → 重跑檢查清單 → commit＋push；everrich 連結要不要放結尾待 Ted 決定

### 2026-09-18 — 更正 LINE 選單紀錄＋確認 beacon 開關為關閉（作業人：AI 助手）
- 動機：Ted 確認選單上無「關於我」格，「改指 `/about/`」事項作廢；另確認 token 未貼時 beacon 零輸出屬正常
- 變更：`PROJECT.md` §4.9（左下格改待確認，移除改選單註記）；未動程式碼
- 驗證：`CLOUDFLARE_BEACON_TOKEN` 仍為空字串，`dist\index.html` 無 beacon——開關邏輯正常（有 token 才輸出）
- 影響：無
- 後續待辦：Ted 對照 LINE 後台，把四格實際對應貼回來填 §4.9；beacon 等 token 到手再按步驟啟用

### 2026-09-18 — Push SEO 修補批次（作業人：AI 助手）
- 動機：推送 warnings＋opportunities 兩批修補與 `/about/` 新頁上線
- 變更：2 commits——①程式 batch（titles、sitemap lastmod、publisher Organization、404、about、fetchpriority、beacon 開關）②`PROJECT.md` 交接更新
- 驗證：`npm run build` 通過（9 頁）；push 後到 GitHub Actions 確認綠燈＋線上抽查 `/about/`、sitemap lastmod
- 影響：列表頁 title 換字、新增 `/about/`、sitemap 結構變化（只加 lastmod，URL 不變）
- 後續待辦（Ted 側）：LINE 左下「關於我」改指 `/about/`；Cloudflare beacon token 貼進 `src/consts.ts`（步驟見對話紀錄）

### 2026-09-18 — 做 SEO 稽核 Opportunities（作業人：AI 助手）
- 動機：稽核 Opportunities 全數落地
- 變更：
  - 首頁＋`drafts/software.astro` avatar 加 `fetchpriority="high"`（JPG 轉 WebP 暫緩：98KB 體積可接受，無轉檔工具鏈）
  - 新增 `src/pages/about.astro`（事實取材自首頁＋品牌故事文，無新編履歷）＋`Base.astro` 頁尾導覽加「關於我」
  - `src/consts.ts` 加 `CLOUDFLARE_BEACON_TOKEN`（空字串）＋`Base.astro` 條件輸出 beacon；token 為空時零輸出（已驗）
  - `<link rel="sitemap">`、`article:modified_time` 維持不動（無害／正常）
  - `astro.config.mjs`：靜態頁（disclaimer、about）lastmod 改用來源檔 mtime，迴圈寫法
- 驗證：`npm run build` 通過（9 頁）；sitemap 8 URLs 皆有 lastmod；beacon 零輸出；about 有 Person schema＋麵包屑
- 影響：新增 `/about/`；LINE 左下「關於我」目前仍指 `/`，Ted 可進後台改指 `/about/`（§4.9 已註記）
- 後續待辦：Cloudflare token 由 Ted 貼上即啟用；WebP 待有圖管流程再說

### 2026-09-18 — 修 SEO 稽核 Warnings（5 項全修）（作業人：AI 助手）
- 動機：SEO 稽核 86/100，五個 warnings 逐項修
- 變更：
  - `src/pages/blog/index.astro`、`src/pages/notes/index.astro`：title 加關鍵字（schema 名稱同步）
  - `astro.config.mjs`：sitemap `serialize` 自動帶 lastmod（frontmatter 萃取，列表頁取該區最新一篇日期）
  - `src/lib/schema.ts`＋兩篇 `[slug].astro`：publisher 改 Organization＋logo，文章 image 接 `cover`（目前無 cover 故 fallback `/og.jpg`）
  - `src/layouts/Base.astro`：導覽列 padding 8px→10px（高度約 46px，達 44px 標準）
  - 新增 `src/pages/404.astro`（sitemap 自動排除）
- 驗證：`npm run build` 通過；dist 內 sitemap 7 URLs 皆有 lastmod、404 不在 sitemap、文章頁 publisher 為 Organization＋logo
- 影響：SEO 正向；title 換字上線後觀察點擊率
- 後續待辦：單篇 cover 配圖（plumbing 已接好，還沒圖）；方形品牌 logo 可替換 og.jpg 作 publisher logo

### 2026-09-18 — SEO 稽核（作業人：AI 助手）
- 動機：全面檢查 crawlability、meta、標題結構、圖片、效能、結構化資料、內連、行動版
- 變更：未動程式碼；報告見對話紀錄（總分 86/100，無 critical）
- 驗證：codebase 對照＋上線站實抓（`/`、`/blog/`、文章頁、`/notes/`、`/disclaimer/`、sitemap、rss、舊網址轉址）
- 影響：無（稽核 only，未改站）
- 後續待辦：Warnings 前三項建議排期修（列表頁 title 關鍵字、sitemap lastmod、Article publisher/logo＋單篇配圖）；`404.astro`、avatar `fetchpriority` 為機會項

### 2026-09-18 — 建立 PROJECT.md 交接文件（作業人：AI 助手）
- 動機：專案知識散落在 `BLOG-TODO.md`、程式碼與 git 歷史，新接手者無單一入口；需明訂「任何作業都要更新與紀錄」的規則
- 變更：新增 `PROJECT.md`（本文）；未動程式碼
- 驗證：全文對照 `src/`、`astro.config.mjs`、`.github/workflows/deploy.yml`、`public/`、`drafts/` 與 `git log` 核對
- 影響：無
- 後續待辦：`BLOG-TODO.md` 是否封存待 Ted 決定；`/about` 與法遵確認仍待辦
