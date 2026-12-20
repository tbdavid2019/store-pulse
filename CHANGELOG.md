# 更新日誌 (Changelog)

本專案遵循語意化版本與 [Keep a Changelog](https://keepachangelog.com/zh-TW/1.0.0/) 格式，記錄 Store Pulse（888 商店脈搏）的重要更新與迭代歷史。

---

## [2026-12-21]

### 🛠️ Impeccable + EGM 全面健檢與修復

#### 後端安全、穩定度與契約修正
- **移除硬編碼 Google Maps API Key**：將 `index.html` 中原本硬編碼的瀏覽器端 Google Maps API Key 遷移至 Cloudflare Worker Secret `GOOGLE_MAPS_API_KEY`，改由新增端點 `GET /api/config` 動態提供（並支援 `localStorage.CUSTOM_GMAPS_KEY` 覆寫），符合全域零硬編碼安全鐵律並通過 Pre-commit 密鑰掃描。
- **CORS 白名單預設封閉**：`src/index.ts` 移除空白 `STORE_PULSE_API_ORIGINS` 時反射任意 `Origin` / `*` 的行為，改為僅放行白名單並加上 `Vary: Origin`；`wrangler.jsonc` 補齊 `https://storepulse.david888.com` 與本機開發來源。
- **未知 API 路由防誤回 HTML**：對 unmatched `/api/*` 直接回傳 JSON `404`，不再落入 SPA HTML fallback。
- **BYOK 安全性與快取修正**：
  - `src/index.ts` 修復 `computeCacheKey` 讓 `byokModel` 優先於 `env.MODEL_NAME`，避免跨模型快取碰撞；驗證 `X-LLM-Provider` 白名單；未選模型時回傳 `400 missing_model` 而非靜默消耗主站額度。
  - `src/llm.ts` 將 Gemini API Key 改由 `x-goog-api-key` Header 傳遞（不再寫入 URL query string），不再吞掉 Anthropic `401/403` 錯誤，並相容 OpenAI `o1`/`o3` 推理模型參數（省略 `temperature` / `response_format` 並改用 `developer` role）。
  - `src/types.ts` 補上選填 `llm_provider` / `llm_key` / `llm_model` 與 `NormalizedPlace.user_ratings_total` 型別，移除未使用的 `Observation.suggested_action`。
- **SerpApi 快取與排序修正 (`src/serpapi.ts`)**：
  - 缺漏 `iso_date` 的評論不再偽造 `now.toISOString()`，改以穩定空字串計算 `evidence_id` 並正確累加 `excluded.missing_date`，修復快取命中率與時間視窗污染。
  - `validateSerpApiKey` 加入 10 秒 `AbortController` 逾時；多頁擷取於後續分頁逾時時保留已抓到的評論。
  - 4 層排序加入層內穩定排序，`low_rating` 模式優先 1～3 星負評。
- **儲存與分析引擎強化 (`src/storage.ts`, `src/analysis.ts`, `src/reviews.ts`)**：
  - KV 預算 Fail-Closed 時回滾該 isolate 的樂觀計數，避免短暫錯誤永久消耗本地額度；IPv6 限流鍵以 `/64` 前綴歸戶。
  - 清除 `Promise.race` 中殘留的 `setTimeout`；移除 `src/analysis.ts` 硬編碼 `CLOUDFLARE_ACCOUNT_ID` fallback 與原始上游錯誤內文外洩；Cloudflare REST fallback 補上 `response_format: { type: 'json_object' }`；重寫 `extractJsonFromText` 截斷修復狀態機以正確處理字串內括號與跳脫引號。
  - `/api/serpapi-reviews` 補齊 `null` JSON body 防護與 `mode` / `window_days` 邊界驗證。
  - `model_not_configured` 回應改以短 TTL（600 秒）快取；`reviews.ts` 允許 5 分鐘內時鐘誤差；修正 `truncated` 旗標邏輯。

#### 前端 UX、無障礙與工藝強化 (`index.html`, `manifest.json`, `service-worker.js`)
- **修復破圖 SVG 與樣式衝突**：補齊 4 處密碼眼睛圖標缺少的 `M` path 指令；將主分析按鈕改為 `.drawer-analyze-btn`，解除與標題列分享按鈕共用 `.drawer-action-btn` 的樣式覆蓋衝突。
- **修復狀態與競態缺陷**：新增 `placeMap` 解決 `popstate` 返回時抽屜遺失分店資料；`requestDrawerAnalysis` 加入 `controller` 歸屬檢查、離線偵測與 50 秒逾時；移除搜尋後自動背景呼叫 2 次 SerpApi 的隱形額度消耗；`loadStoreCardSerpReviews` 保存結果至 `placeMap`、保留篩選狀態並加上逾時與世代檢查；`onBYOKProviderChange` 切換提供商時自動重置模型選單，`saveBYOKLLM` 強制先選模型；URL/分享連結統一改用 `currentSearchedQuery`；以 `pushState` 記錄從卡片開啟抽屜讓返回鍵先關閉抽屜。
- **前端安全加固**：移除行內 `onclick="loadStoreCardSerpReviews(...)"` 改為 `addEventListener`；所有 `querySelector` 中的 `placeId` 套用 `CSS.escape`；`showGmapsErrorNotice` 對 `customMsg` 與 `origin` 跳脫 HTML；`loadGoogleMaps` 對 key 套用 `encodeURIComponent`；BYOK 金鑰僅透過 Header 傳送（移除重複 body 欄位）；修正設定彈窗隱私文案以如實說明 `localStorage` 明文儲存特性。
- **無障礙與行動版優化**：補齊 Skip Link、`#loader` `role="status"`、抽屜 `<label for>`、設定與篩選 `role="tab"`/`aria-selected`/`role="tabpanel"`、`#openSettingsBtn` `aria-expanded`、`.review-expand-btn` 改為 `<button>`、彈窗/抽屜 Focus Trap、`Escape` 守衛與 `prefers-reduced-motion`；新增搜尋列清除按鈕；行動版 `<=720px` 保留距離徽章、允許地址最多兩行顯示、所有互動按鈕維持 `>=44px` 觸控目標。
- **效能、主題與 PWA**：移除未使用的 `Material Symbols Outlined` 與 Latin-only `Gen Jyuu Gothic` 字型、清除死 CSS（含 `.review-item.is-low` 左側單邊色條）與未引用的 `style.css`；新增語意色票、`caret-color`、`text-underline-offset`；`rating-badge` 圖示對比提升至 `#b45309`；`manifest.json` 色彩對齊 `#17324d` / `#fff0cc`；`service-worker.js` 升至 `v13`（導航 HTML 統一快取鍵至 `/index.html`，靜態資源改 Stale-While-Revalidate，補齊 `favicon.svg` 與 `apple-touch-icon.png`）。
- **建置與文件同步**：`scripts/build.js` 停止將內部 `CHANGELOG.md` 複製至 `public/`；同步更新 `README.md`、`llms.txt`、`llms-full.txt` 與 `CHANGELOG.md`，並修正先前不實描述與本機 `file://` 連結。
- **測試擴充**：新增 7 項回歸測試（CORS 拒絶、未知 `/api/*` 404、`serpapi-reviews` 邊界、無日期評論快取指紋、`low_rating` 排序、BYOK 缺模型阻擋、KV 預算回滾、截斷 JSON 修復）。

---

## [2026-10-22]

### 🔗 搜尋與分店直達路由 (Deep Linking & URL State Routing)
- **標準化 URL 規格**：
  - 關鍵字搜尋：`?q={query}`（例如 `?q=川醉湘`）
  - 選中分店 Place ID：`&place_id={place_id}`（例如 `&place_id=ChIJ...`）
  - AI 分析抽屜狀態：`&drawer=1`（當使用者展開 AI 分析抽屜時自動附加）
  - **純 `place_id` 直達支援**：若分享連結僅帶 `?place_id=...`，自動直達載入分店細節、設定中心、填寫店名並展開檢視。
- **雙向狀態綁定與防競態 (Bidirectional URL Binding & Anti-Race)**：
  - `getUrlState()` 與 `setUrlState()` 智慧處理 `window.location.search`，手動搜尋時觸發 `pushState` 記錄歷史，分店切換與抽屜開關使用 `replaceState` 避免產生冗餘瀏覽歷史。
  - 消除抽屜展開與 Marker click 之間的競態條件，確保直達或切換時 `drawer=1` 參數穩定保留。
  - 當抽屜處於開啟狀態時，點擊地圖上其他分店 Marker 自動連動切換至該分店，內容與 URL 即時同步。
- **網頁初始化直達 (Deep Link Bootstrapping)**：
  - 開啟帶有 URL 參數的連結時，自動填充搜尋框並立即觸發搜尋，自動鎖定指定分店並平移地圖視角，若包含 `drawer=1` 則自動就緒展開 AI 分析抽屜。
  - 當直達的分店超出前 10 筆或搜尋文字不精確時，系統提供自動提權與獨立補抓機制，確保分享的分店 100% 正確顯示於頁面頂部。
- **🛡️ GPS 定位防衝突機制 (Geolocation Conflict Protection)**：
  - 若使用者透過帶有 `q` 或 `place_id` 的分享連結進入頁面，嚴禁使用者本機 GPS 定位回呼覆蓋地圖視角，確保地圖中心與縮放層級以目標店家分店為絕對第一優先。
- **瀏覽器前進/後退歷程支援 (`popstate`)**：
  - 完整支援瀏覽器上一頁/下一頁操作，自動同步搜尋框關鍵字、卡片高亮狀態、地圖 Marker 資訊窗與分析抽屜開關，若返回根目錄則乾淨重置至首頁，不污染瀏覽歷程。

### 📋 一鍵複製分享連結與高對比 Toast (One-Click Store Sharing)
- **分店卡片一鍵分享**：在各分店卡片標題右側新增高質感「分享」按鈕，點擊即時組合該分店之專屬直達連結並複製至剪貼簿。
- **Google 地圖資訊窗分享 (安全 DOM 閉包綁定)**：在 Google Maps 的 Marker InfoWindow 內使用安全 DOM element 與標準 `addEventListener` 綁定，徹底杜絕單引號（如 `McDonald's`）語法錯誤與 DOM XSS 風險。
- **AI 抽屜標題列分享**：在分析抽屜右上角提供專屬分享按鈕，產生含 `&drawer=1` 的完整分析直達網址。
- **WCAG AAA 無障礙深藍/暖金 Toast**：
  - 採用 `#17324d` 深藍底色搭配 `#fff9e8` 暖文字與 `#ffb010` 亮金圖示，對比度超過 13:1，全站嚴格遵循 Impeccable 工藝標準，絕無黃底白字等反模式。
  - 具備 ARIA live (`role="status"`, `aria-live="polite"`) 與剪貼簿優雅降級容錯（fallback prompt）。

### 🧪 單元測試覆蓋 (Unit Testing)
- 新增 `tests/url-routing.test.mjs`，包含 URL 解析、純 `place_id` 直達、單/雙引號與特殊字元（如 `McDonald's`、`&`、`+`）、狀態更新組裝與分享連結產生的完整自動化測試，全套測試擴展至 27 項全面通過。

---

## [2026-10-20]

### 🧠 自備 AI 模型金鑰 (BYOK LLM Hub & Get Model List)
- **支援 5 大主流 AI 提供商**：使用者可於設定中填入個人的 API Key，直接使用 Google Gemini、Groq、OpenAI / ChatGPT、xAI Grok 或 Anthropic Claude，自由選用喜愛的大語言模型且不佔用站點每日配額。
- **動態取得模型清單 (Get Model List)**：填寫金鑰後點擊一鍵查詢，由後端安全端點 `/api/llm-models` 代理查詢官方 API，即時動態抓取該金鑰支援的所有模型選單（如 Gemini 2.5 Flash / Pro、Llama 3.3 70B、GPT-4o、Claude 3.5 Sonnet 等）。
- **本機儲存與不落地轉發**：AI 金鑰存放於客戶端 `localStorage`，後端轉發後不持久化儲存。

### ⚡ SerpApi 自備金鑰深度爬蟲 (BYOK Deep Review Extraction)
- **突破 Places API 5 則評論上限**：提供雙軌制資料擷取架構。未填寫金鑰時維持完全免費的 Google Places API（5 則即時精選）；填寫個人 SerpApi Key 時自動啟用多頁游標翻頁（`next_page_token`）升級至 `~25 則深度地圖爬蟲`。
- **首頁店家卡片直接載入 ~25 則深度評論**：
  - 店家卡片標題處新增 `[載入 ~25 則深度評論]` 按鈕，點擊即時發送 `/api/serpapi-reviews` 擷取並就地展開所有深度評論與負評標籤。
  - 當開啟右側分析抽屜時，亦同步連動將所有萃取的真實佐證評論即時回繪至首頁卡片。
- **4 階加權萃取演算法 (TLDReview 4-Tier Curation)**：
  - 第一優先：在地嚮導（Local Guides）與高等級認證評論者。
  - 第二優先：1~3 星真實負評與爭議點（低分優先排序，精準捕捉避雷細節）。
  - 第三優先：獲得高度認同（Helpful votes）的優質評論。
  - 第四優先：具備客觀長文內容的顧客回饋。
- **零知識儲存安全性 (Zero-Knowledge Architecture)**：
  - 使用者金鑰僅存放於本機瀏覽器 `localStorage`，不入庫、不記錄至 Cloudflare KV 或後端日誌。
  - 呼叫後端分析時透過端對端加密 HTTPS Header (`X-SerpApi-Key`) 傳輸。
- **金鑰設定彈窗 (Settings Modal)**：
  - 頂部導航列新增模式狀態標籤（`5 則精選` / `⚡ 深度爬蟲 (~25則)`），點擊即開啟設定面板。
  - 提供即時測試連線按鈕（`🧪 測試連線與額度`），可直接查詢剩餘額度、本月使用量與帳號狀態。
  - 支援密碼顯示/隱藏切換、一鍵儲存與一鍵清除金鑰。
- **優雅降級容錯機制 (Graceful Fallback)**：
  - 若 SerpApi 額度耗盡或網路波動，後端分析管線自動無縫降級回 Google Places API 5 則評論，確保使用者隨時都能完成分析。
- **Impeccable 工藝標準達成**：
  - 符合 Impeccable Craft Floor，嚴格禁止彩光陰影與非對稱粗邊框，採用無障礙鍵盤焦點、中性光影與平滑動態。
  - Service Worker 快取版本推進至 `v9`。

### 🌐 網域與基礎建設 (Domain & Infrastructure)
- **正式自訂網域上線**：綁定 `https://storepulse.david888.com/`，於 `wrangler.jsonc` 配置 Cloudflare Workers 自訂路由，並設定 DNS 與 SSL 憑證。
- **SEO 與 Open Graph 完整支援**：新增 1200×630 OG 分享縮圖、canonical 標籤、Twitter Card 與 Schema.org JSON-LD 結構化資料。
- **AI 代理與搜尋引擎索引**：新增根目錄 `llms.txt`、`robots.txt` 與 `sitemap.xml`，健全 AI 代理與搜尋引擎的檢索導引。
- **WebMCP 唯讀搜尋工具**：公開 WebMCP 命令式 API，支援 AI 代理直接調用 Google Maps 店家資料（店名、地址、評分、評論數與地圖連結）。

### ⚡ AI 模型推論與穩定度 (AI Resilience & Performance)
- **45 秒推論逾時寬限**：分析請求逾時寬限由 25 秒拉長至 45 秒，避免尖峰期模型推論超時中斷。
- **非逾時錯誤快速備援 (Fallback)**：當首選模型 `@cf/openai/gpt-oss-20b` 發生非逾時錯誤（如解析失敗或無可用觀察）時，自動切換至 `@cf/meta/llama-3.3-70b-instruct-fp8-fast` 重試（逾時直接回報 `model_timeout`）。
- **徹底移除改善建議 (Drop `suggested_action`)**：從 System Prompt、JSON Schema、資料型別（已於 2026-12-21 一併清理 `src/types.ts`）與前端 UI 全面移除「避雷建議 / 改善方針」，聚焦真實發現（`finding`）。
- **嚴格全繁體中文輸出 (`zh-TW`)**：在 System Prompt 與 Schema 強制限制輸出為台灣繁體中文，徹底消除混雜英文或簡體中文詞彙的情況。
- **分析快取升級**：快取版本號已隨迭代推進至預設 `v8`（`STORE_PULSE_ANALYSIS_VERSION`），並綁定 `evidenceFingerprint` SHA-256 雜湊防污染。

### 🎨 介面與閱讀體驗 (UX & Interface Refinements)
- **品牌 Logo 點擊回首頁與即時狀態重置**：將頂部導航列與頁尾的品牌 Logo 重構為標準語意連結（`<a href="/">`），點擊後即刻一鍵重置搜尋關鍵字、清空分店卡片至初始導引狀態、清除地圖標記、關閉所有滑出抽屜與設定彈窗，並平滑滾動至頁面頂部自動聚焦搜尋輸入框；同時支援中鍵、CMD、CTRL 與 Shift 點擊另開新分頁。
- **解除評論展示限制**：移除店家卡片只顯示前 2 則評論的限制，完整展示所有擷取到的真實顧客評論。
- **醒目負評警示標記 (Negative Review Badges)**：為 1~3 星低分評論加上醒目的警示紅標 `🚨 負評 (1-3★)`，幫助使用者一眼識別真實地雷。
- **卡片評論分類頁籤 (Filter Tabs)**：店家卡片新增「全部評論」與「🚨 僅看負評」篩選按鈕，支援即時切換。
- **評論展開/收合功能**：長評論超過 140 字自動截斷，並提供「展開查看完整評論」與「收合」按鈕，保持介面整潔。
- **排版縮排修復**：修復 CSS `white-space: pre-wrap` 與模板字串縮排導致評論開頭出現數十格空白縮排的排版問題，改用 `white-space: pre-line` 與 `trim()` 修正。
- **頁尾品牌致敬**：於畫面底部加入精緻典雅的「技術提供 DAVID888.com」外連頁尾與微互動樣式。

### 🔒 資安防護與穩定度 (Security & Code Integrity)
- **快取污染防禦 (Cache Poisoning Defense)**：在快取鍵值中綁定 `source_sha`（SHA-256 評論內容驗證雜湊），杜絕不同內容共用陳舊快取的安全隱患。
- **DOM XSS 全面防禦**：針對評論作者名稱、評論內文、分析標籤與動態渲染文字全面實施 `escapeHtml()` 轉義。
- **距離排序競態條件防護 (Race Condition Mitigation)**：採用預留卡片槽位（pre-allocated card slots）機制，消除非同步 GPS 距離計算與快速連續點擊時產生的卡片渲染衝突。
- **無障礙 A11y 強化**：分析抽屜關閉時焦點正確回彈至觸發按鈕，並支援鍵盤 ESC 鍵即時關閉抽屜。
- **PWA 快取版本升級**：Service Worker 快取版本升級至 `v4`，全面採用 Network-First 策略，防止瀏覽器過度快取舊版前端資產。

---

## [2026-10-19]

### 🚀 新增功能 (Added)
- **右側滑入式分析抽屜 (Slide-over Drawer)**：將原本卡片內的分析體驗重構為右側滑入式的獨立「頁中頁抽屜」，提供全方位的店家脈搏分析面板。
- **評論時間範圍篩選**：支援「全部時間 (All Time)」與多種時間窗口分析。
- **佐證評論展開與預覽**：分析結果中的關鍵論據支援展開折疊，並提供懸停提示 (Tooltip) 預覽。
- **原生 Cloudflare Workers AI**：後端全面改用 Cloudflare Workers AI 原生綁定，無需外部第三方 API Key 即可穩定運行。

### 🎨 視覺與排版 (Visual & Typography)
- **2md.aiurl.tw 編輯室美學**：引入溫潤的自然米白底色、暖灰層次邊框與高對比閱讀配色。
- **高品質排版系統**：整合 Gen Jyuu Gothic（源柔黑體）與 JetBrains Mono 等寬字體，放大中文字體階層與行距。
- **Lucide SVG 向量圖標**：全面替換低解析度 Emoji，採用現代輕量化向量圖標體系。
- **搜尋欄自動聚焦**：開啟首頁時自動聚焦至搜尋輸入框，提升操作流暢度。

### 🛠️ 修復與重構 (Fixed & Refactored)
- **大模型相容與錯誤修復**：引入防禦型 JSON 解析器（Bulletproof JSON Parser），修復大模型包含 Markdown 標記或不完整 JSON 造成的解析失敗。
- **變數作用域修復**：修正 `analysisGeneration` 與 `analysisControllers` 未宣告導致的 JavaScript `ReferenceError`。
- **Service Worker 策略升級**：升級 Service Worker 為 Network-First 策略，解決首頁 HTML 被強烈快取導致改版延遲生效的問題。
- **Google Maps 網域授權降級保護**：提升地圖 API 在自訂網域與本地環境下的容錯彈性。

---

## [2026-10-01]

### 🎨 品牌識別 (Branding)
- **888 商店脈搏全新識別**：更新 Logo 與應用程式圖示，採用明亮溫暖的橘色底色搭配愛心脈搏 (Store Pulse) 視覺意象。

---

## [2026-04-02]

### 📜 授權協議 (License)
- **開源授權聲明**：正式加入 GNU Affero General Public License v3.0 (AGPL-3.0) 授權規範。

---

## [2025-10-27]

### 📍 地理位置與搜尋 (Location & Search)
- **GPS 距離計算與排序**：新增瀏覽器地理位置定位功能，根據使用者當前 GPS 座標即時計算與店家的直線距離，並支援距離排序與距離標籤顯示。

---

## [2025-10-19]

### 📱 PWA 與離線支援 (PWA & Offline)
- **PWA 漸進式網頁應用支援**：新增 `manifest.json`、Google Maps 風格應用程式圖示、Service Worker 離線快取與桌面/手機安裝提示。
- **架構純前端化重構**：移除中繼代理後端，直接在前端調用 Google Places API，大幅降低搜尋延遲。

---

## [2025-07-15]

### 🎉 初版發佈 (Initial Release)
- **Store Pulse 初代發佈**：提供 Google Maps 店家搜尋、顧客評論擷取與核心摘要分析的原型系統。
