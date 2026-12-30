# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# ExileAppraiser(流亡鑑價)專案守則

> 2026-09-28 由 `poe-price-zh` 改名:英文 ExileAppraiser、slug `exile-appraiser`、中文顯示名「流亡鑑價」。
> main 啟動時若新 userData 沒有 `config.json` 而舊的 `%APPDATA%\poe-price-zh\config.json` 存在,會複製過來(`migrateLegacyConfig`)。

Path of Exile 查價工具(Electron + TypeScript)。把 `apt-patched`(Awakened PoE Trade 繁中 fork,PoE1)與
`ee2-patched`(Exiled Exchange 2 繁中 fork,PoE2)合併成一支 app;設計參考 poenavi(日文客戶端用的 PoE1/PoE2 一體查價)。
**獨立 git repo**,位於 `C:\src\exile-appraiser\`(2026-10-06 從 Pob2 底下搬出,原在 `D:\codeproject\`;PobTools 在 `../Pob2`,apt-patched / ee2-patched 在 `../過時專案`),不併進 PobTools。

## 佈局(npm workspaces)
每個模組的完整說明(設定鍵、IPC、事件、測試檔、歷次使用者裁定)在 **`docs/architecture-details.md`**;動某個模組前先讀該列。下表只留結構與不可違反的規則。

| 目錄 / 模組 | 內容 | 不可違反 / 細節 |
|---|---|---|
| `core/` | 純 TS 共用層:`http/`(HttpFetch、RateLimiter、Cache、429 Retry-After)、`realm/`(intl/tw、聯盟、`tradeApiBase`:PoE1 `/api/trade`、PoE2 `/api/trade2`)、`games/adapter.ts` | 不得 import Vue / Electron / DOM API |
| `core/src/ninja/` | poe.ninja 價格源(只 intl;快照 schema 4、15 分鐘 TTL);PoE2 經 renderer `poe2-price-source.ts` 注入 | `docs/ninja-poe2.md`;單位規則 `units.ts` |
| `core/src/exchange/` + `currency-exchange.ts` / `CurrencyPrices.vue` | 官方通貨交易所每小時成交(`web.poecdn.com`,台服 `webtw.poecdn.com`),與 poe.ninja 並排在「市價」卡 | **兩個來源份量完全相同,不可替任何一邊放大 / 上色 / 標建議**;**「非即時價格」、資料時段、說明固定顯示,不可改成提示氣泡或可關閉**;Id 對照 `data/poe{1,2}/exchange-ids.json` 由腳本產生 |
| `core/src/dust/` + `renderer/src/web/dust/` | 拆粉公式 / 資料 / 排行(設定視窗「拆粉排行」分頁) | 對接一律英文 `name + baseType`;`docs/dust-tool.md`、規則 17 |
| `poe1/`、`poe2/` | 兩代 adapter,與 apt-patched / ee2-patched 的 `renderer/src` **同路徑、同 `@/…` 匯入**;`src/index.ts` 對外入口、`src/cli.ts` 無頭驗證、`test/` 回歸網;`poe2/src/renderer-entry.ts` = `@poe2-entry` | 移植檔只切耦合點(規則 6);PoE2 耦合點清單 `docs/poe2-port-notes.md`;PoE2 型別檢查兩段(`tsconfig.json` + `tsconfig.vue.json`) |
| `renderer/` | Vite + Vue 3 殼(`App.vue`、`settings/`、`web/background/*` 取代上游同名模組) | `@/…` 由 `vite.config.mts` `gameAwareAtAlias()` 依 importer 解析:poe2/src 的檔先找 poe2/src 再退回 renderer;其餘 `@/parser*`、`@/assets/data*`、`@/web/price-check/*` → poe1。renderer 引用遊戲元件用 `@poe1/…`、`@poe2/…`、`@poe2-entry`;`web/games/active.ts` `loadedGame` 決定 parser 與元件 |
| `renderer/src/theme/` + `useTheme.ts` | 主題 token(取自 PobTools,四主題)+ Tailwind 4(`tailwind.css` 以 `@config` 載入 JS 設定) | gray 等色階是 token 別名,移植元件 class 不改;**不要改成 `@theme` 變數**;utilities 不放 `@layer`;含 `@apply` / `theme()` 的 `<style>` 要 `@reference`;module CSS 不寫巢狀 `:global { }`;**含 `url()` 的 CSS 不能在 App.vue `<style>` `@import`**(改在 `main.ts` JS import) |
| `renderer/src/web/settings/` | 設定視窗:三組左選單、熱鍵總表、overlay 可拖曳縮放、獨立字級 | **全域熱鍵只在熱鍵總表編輯**;**設定視窗內新尺寸用 `--fs-*` / em,不要用 rem**;Teleport 到 body 的元素綁 `useSettingsFs().style` 與 `.cls`;只對某遊戲 / 伺服器 / overlay 有效的項目不符就隱藏;換分頁經 `settingsTab`、跳轉用 `jumpToTab`;守門 `settings-ia.test.ts` |
| 倉庫價格(PoE1)`core/src/stash/` + `main/src/ocr/stash-scan.ts` + `overlay/StashPrices.vue` | 碎片 / 綢帶頁每格疊價格、讀堆疊數量算價值 | 格子位置一律 `gridRects`,**不要再用 `cellRects(…)` 自己推**;數字過濾 `outlineGate` **不可改硬門檻**;版面 / 數字模板由腳本產生;新增改變 `stashBlock` 的狀態記得 `poke()`;`docs/stash-prices.md` |
| 祭祀(PoE2)`core/src/ritual/` + `main/src/ocr/ritual-scan.ts` | 祭祀面板恩賜之物價格清單 | **上方讀得到「貢禮 / Tribute」才算面板,不可拿掉**;物品上不放標籤;重讀前一定先 `peek`;重讀結果相同只延後變化的格子;`icons.json` 新賽季重跑腳本;`docs/ritual-prices.md` |
| 查價面板 `renderer/src/web/price-panel/` | B 改版呈現層:市價卡、詞綴卡、掛單方塊 / 長條、稀有度 / 破裂 / 汙染、匯率列 | 呈現層可直接改移植檔(規則 6 例外),查詢組法不動;**任何查價都不查以物易物 `/exchange`**(守門 `no-barter.test.ts`);掛單卡**不可帶 `min-h-0` / 內層捲動區**;「線上」選單記憶**不可改成監看 filters 自動存**;匯率列只讀 ninja 快照、不呼叫 `queuePricesFetch` |
| PoE1 懸停浮窗 `poe1/…/trade/{display-item,display-zh}.ts` | 移植 EE2 浮窗 + 繁中翻譯 | 屬性名只以英文全字比對,新屬性名補進 `sync-poe1-item-classes.mjs` 白名單 |
| poedb / wiki / 計時器 | 熱鍵開 poedb / wiki;speedrun / 一般 / 倒數計時器 | `docs/speedrun-timer.md` |
| 章節助手 `core/src/campaign/` + `main/src/guide-log.ts` | 待辦自動打勾(每角色一份)、章節地圖 | 聊天、附近玩家名字一律不送出 main;**另一端改了存檔一律以對方為準**;`docs/campaign-guide-sources.md` |
| 地圖詞綴檢查 `poe1/…/map-check/` | 依正則書籤替地圖詞綴上色 | 不另存標記 |
| `renderer/src/web/trade-site.ts` | 開交易站網頁的唯一入口(系統瀏覽器) | **不要把看交易站接到 `openCaptcha`**(使用者要重新登入) |
| 過濾器同步 `main/src/filter-sync/` | ExileFilter 網站配對同步 | API 以 FilterBlade repo `docs/ea-sync.md` 為準;不送按鍵;IPC 全部 `preview: false`;`docs/filter-sync.md` |
| `main/src/host-handlers.ts` | IPC 登錄表 | **新增 IPC 一律加在登錄表,並決定預覽能不能用** |
| 手把 `main/src/gamepad.ts` | 手把熱鍵(XInput + DS4 / DualSense HID)與介面操控 | 按壓**不能用 `el.click()`**(detail 0 會被略過);○ / B **放開才交還**焦點;手把叫出選單**維持點擊穿透**;不送輸入、不裝掛鉤 |
| 聊天指令 / 倉庫搜尋 `main/src/text-box.ts` | 對遊戲送聊天 / 搜尋按鍵 | 只 overlay;遊戲保留鍵不註冊;**`clipboard.readText/writeText` 是 Promise,一定要 await**(守門 `clipboard-await-guard.test.ts`);驗證只准假 keyTap(規則 14) |
| 背景圖 `main/src/backgrounds.ts` + `ui/BgLayer.vue` | 自訂背景圖、預先模糊、位置 / 填滿 | **不可把 canvas 直接放進 DOM**;來源圖要 CORS 載入;**不可淺拷貝 `BG_DEFAULT`**;來源圖**不要轉 ImageBitmap**;新增會藏起 `.bg-host` 的狀態要傳給 `<bg-layer :shown>` |
| `main/src/preview-server.ts` | 瀏覽器預覽 | 規則 18;`docs/browser-preview.md` |
| OCR 掃描:`main/src/ocr/` + `poe2/src/desecration/`、`poe2/src/runeshape/` | 褻瀆 / 符文塑形自動持續辨識、遮掉自己的徽章、徽章外觀 | **新的掃描徽章層一律用 `useScanLayer`**;**不用 `setContentProtection`**;是不是面板要有固定元素當證據,**放寬判定前先跑負樣本測試**;徽章 CSS 寫成 `var(--badge-x, 原值)`;main 端的共用比對檔零依賴、只准相對路徑 import;**徽章不加可點模式**;`docs/reveal-ocr.md`、`docs/runeshape.md`、規則 21 |
| Regex `regex/` + `renderer/src/web/regex/` | 正則產生器、書籤(資料夾 / 熱鍵 / 自訂字串)、快速面板、一鍵貼進遊戲、分享碼 | 純邏輯放 `regex/src/`(書籤操作一律走 `folders.ts`,狀態轉換走 `embed.ts`);**renderer 不得 import `@exile-appraiser/regex/node`**;`<style>` 非 scoped,**新類別名先全域 grep**;`docs/regex-port.md`、`docs/regex-share-cli.md` |
| 回報 `renderer/src/web/{feedback,report,report-inline}.ts` | 一鍵 / 就地回報 | 新入口一律 `reportIssue` / `copyIssueReport`;查價錯誤分類只在 `trade-error.ts`(**改了產生點的訊息要同步**) |
| 懸浮選單 `overlay/FloatMenu.vue` | overlayKey 叫出:市況、物價追蹤、辨識開關、書籤、速查表 | **叫出選單不上網**,只有「更新」鈕呼叫 `queuePricesFetch`;速查表匯入另開資料夾 |
| `main/` | Electron main + preload:熱鍵、uiohook、`windowing/`(electron-overlay-window)、更新器、session fetch、`app://` | **`uiohook-prebuild-init` 必須是 `main.ts` 第一個 import**;Windows overlay 不可縮放;session fetch 只准 `ALLOWED_HOSTS`;外部網址規則 `external-links.ts` |
| `data/` | 資料檔(`poe1` / `poe2` 由本專案維護;`dust/`、`regex/`)+ `MANIFEST.json` | 不手改;規則 1、11、16 |
| `renderer/public/brand/`、`scripts/`、`docs/` | 圖示來源、同步 / 產生腳本、文件 | 圖示只改 SVG 再 `npm run build-icons`;腳本一覽見 `docs/architecture-details.md` |

**PoE1 / PoE2 切換 = 寫 config.json 的 `game` + 自我重新啟動,不是換綁**:`electron-overlay-window` 原生碼 `windows.c:176`
用 `strcmp` 精確比對單一視窗標題,`attachByTitle` 每行程只能呼叫一次。`GameDetector` 每 2 秒查視窗標題(2026-12-28 起 user32 `FindWindowExW`,**不可改回 `getSources`**:那是螢幕擷取;koffi 載不到才退回),
目前遊戲不在、另一款在連續 2 次才切(「只是最小化」的否決 10 秒內一律沿用、之後清單不變沿用到 60 秒,遊戲 detach 立即作廢);overlay 模式下手動切 game / 改該遊戲標題 / 改 overlayMode 也立即重新啟動。詳見 `docs/game-auto-switch.md`。

## 必守規則
1. **遊戲資料由本專案自己維護,用腳本更新、不手改 ndjson**(使用者 2026-11-14 裁定:不再關任何上游)。完整規則(PoE1 規則 1–38、PoE2 P1–P39)與每次開季 / 修 issue 的紀錄在 **`docs/season-data-rules.md`**,改資料或規則前先讀。
   - PoE1:`node scripts/poe1-season/update.mjs --from <pob-zh-engine 絕對路徑> [--report …] [--write]`;PoE2:`node scripts/poe2-season/update.mjs [--from …] [--write]`;開季總控 `node scripts/season.mjs --game poe1|poe2 --from … [--write]`。**跑到摘要全 0 為止**;寫入後自動重建索引與 MANIFEST。規則在 `scripts/poe{1,2}-season/lib.mjs`,一律用語言無關鍵。
   - matcher 只加不刪(例外見文件);被取代的舊寫法標 `"superseded": true`。⚠ 這個欄位也標「別的數值才印的句子」,不能只靠它挑顯示的字。
   - **不要再 `sync-data --game poe2` 從 ee2-patched 同步**(會蓋掉本專案的修改)。
   - 修回報(使用者 2026-11-18 裁定):先存成 `poe{1,2}/test/docs/issue-<號>.*.txt` 用 `npm run check` 重現 → 修好那一條 → 中英都要解析得到 → 跑類型掃描看同類物品;各種 `*-gaps.json` 缺口清單**只能變少**,`UPDATE_FIXTURES=1` 重寫後看差異。
   - 改 `data/**` ndjson 不要用 Git Bash `sed -i`;`data/poe2/*/{items,stats}.ndjson` 是 CRLF,改寫行要用檔案自己的行尾。
   - **不要大量抓國際服掛單**(會撞 IP 限流,連使用者自己都查不了價)。
   `npm test` 第一步就是 `verify-data`;MANIFEST 不符一律紅。改行尾/改 ndjson 必重跑 `make-index-files`(byte offset 索引)。
2. **語言無關鍵對接**:詞綴送 trade stat id、物品名送 `refName`(intl)或 `name`(tw)。`items` 端點沒有 id,**禁止位置對位**。
3. **realm 模型**:`intl` = `www.pathofexile.com` + 英文名;`tw` = `pathofexile.tw`(裸 host)+ 繁中名。`useIntlSite` 由 realm+language 推導,不是開關。
   `TradeClient` 狀態(限流、快取)每個 realm 各一套(`tradeSession(realm)`)。
   **PoE2 國際服網頁在 `pathofexile2.com/trade/{search|exchange}/poe2/{league}/{id}`(2026-12-13,API 仍在 www.pathofexile.com)**:不吃 `?q=`(開成空白搜尋),搜尋 id = `query` 的 JSON → gzip → base64url,沒搜尋過時自己組;網頁網址一律走 core `tradeWebUrl`(`realm/config.ts`),元件不要自己拼。**網域可選**(2026-12-15,設定 `poe2TradeWeb`:`pathofexile2`(預設)/ `pathofexile` = 舊網域 `www.pathofexile.com/trade2` + `?q=`;renderer `main.ts` watch → core `setPoe2TradeWeb`,設定 › 查價只在 PoE2 國際服顯示;測試 `poe2/test/trade-web-domain.test.ts`)。台服 PoE2 與 PoE1 照舊 `?q=`。
   **聯盟自動跟上新賽季(2026-11-14,使用者回報 3.30 開季後停在 Standard)**:載入清單時走 core `pickLeagueOnLoad(list, current, seen)` —— 清單第一個賽季軟核聯盟與設定 `leagueSeenBy[game][realm]` 不同 = 新賽季 → 切過去(私人聯盟除外;已選這個賽季的專家模式不動,上一季選專家模式的換到這一季的專家模式),同一個賽季裡使用者改選的照舊沿用;
   清單除了啟動 / 切區 / 切遊戲,查價時(`queuePricesFetch` → `useLeagues().loadIfStale()`)超過 1 小時也會重抓(失敗 1 分鐘後才再試,已有清單時失敗不擋畫面);不另開計時器。測試 `core/test/leagues.test.ts`、`renderer/test/league-auto-switch.test.ts`。
4. **版號與 User-Agent**:版號用 `0.x.y` 語意版號(v0.1.0 起),root、`main/` 與各 workspace 的 `version` 保持一致。
   Electron 把 `exile-appraiser/<version>` 寫進 User-Agent;GGG 的 Cloudflare 擋過舊版 Awakened PoE Trade 的產品名+版號
   (`awakened-poe-trade/0.1.0` 403),但本產品名 0.1.0 / 0.1.1 / 3.29.0 實測皆 200(2026-09-30)——「major.minor 必須等於遊戲版本」是從 APT 照搬、**不適用本專案**。
   **發版前跑 `npm run check-user-agent`**(以實際 UA 打 GGG 驗 200);遊戲改版或 GGG 政策改變時重驗。
5. **匿名查詢**:沒有 POESESSID、沒有登入。Cloudflare cookie 靠內建瀏覽器視窗(`openCaptcha`)解一次,與 `session.fetch` 共用。
   **給使用者看的交易站網頁一律開系統瀏覽器**(`trade-site.ts` `openTradeSite` / `Host.openExternal`,使用者在那裡已登入);`openCaptcha` 只給「開啟驗證視窗」。
6. **移植檔只切耦合點**,每處加 `// exile-appraiser:` 註解。**例外(使用者 2026-10-14 裁定)**:查價面板**呈現層**(兩代 CheckedItem / FiltersBlock / FilterModifier* / FilterBtn* / TradeListing / TradeItem / PriceTrend / StackValue 等模板與樣式)可直接改寫,檔頭加「2026-10-14 B 改版:本檔呈現層已重寫」一段即可,資料 / 查詢邏輯仍只切耦合點。已切的:
   - `poe1/src/assets/data/index.ts`:fetch/import.meta → `configureDataSource(DataSource)`
   - `poe1/src/web/price-check/trade/common.ts`:Vue/AppConfig → `createRateLimitRules` / `tradeSession(realm)` / `adjustRateLimits(..., latencySeconds)`;`activeTradeContext()` 由 shell 注入
   - `pathofexile-trade.ts`:`Host.proxy` → `ctx.http`,函式第一個參數是 `TradeContext`
   - `core/src/http/RateLimiter.ts`:去 Vue,`queue = { value }`,`subscribe()`
   - `poe1/src/web/background/Leagues.ts`、`trade/{RateLimiter,Cache}.ts`:轉接殼
   - `.vue` 元件的改動見各檔頭 `exile-appraiser:` 註解
   - **例外(使用者 2026-10-24 核准:升級到 Tailwind 4 的計畫,以及事後對本條例外的明確裁定)**:Tailwind 4 升級批次改了 poe1 / poe2 / renderer 約 49 個 `.vue` 的 class 名稱與 `<style>` 寫法(`rounded`→`rounded-sm`、`flex-grow`→`grow`、`@apply … !important`→`utility!`、每個含 `@apply` / `theme()` 的區塊加 `@reference`…),**不逐處加註**;範圍僅限**純樣式的 class 名稱與 `<style>` 語法改名,不含資料與查詢邏輯**(那部分仍只切耦合點、逐處加註)。完整對照列在 `docs/poe2-port-notes.md`「Tailwind 4 升級耦合點」;從 apt-patched / ee2-patched 重新同步移植檔後照該節重套(`@reference` 行本身帶 `exile-appraiser:` 註解)
   - `poe2/…/trade/TradeItem.vue`(物品浮窗):tippy `appendTo: () => document.body` + flip 後備(第 14 項耦合點,原因見 `docs/poe2-port-notes.md`);設定 › 查價「滑鼠懸停顯示物品」只在 PoE2 顯示
   - `poe2/…/trade/pathofexile-trade.ts` `requestResults`(第 19 步,耦合點 15):國際服 + 介面語言繁中 + 懸停浮窗不是「關閉」時,浮窗詞綴 / 物品名經自寫的 `trade/display-zh.ts` 換成 `data/poe2/cmn-Hant` 繁中(code review 第 B 批:不 await 資料,第一次背景載入、下一次查價生效;重用 `@/assets/data` 已載入語系 `LOADED_DATA`)(trade stat id → `ref` 配對、英文行須完整匹配英文 matcher、`negate`/`value` 挑變體,不唯一就保留英文;tier 不動),細節見 `docs/poe2-port-notes.md`「物品浮窗繁中」
   - PoE2(`poe2/`)的完整清單見 `docs/poe2-port-notes.md`;`poe2/test/src-coupling.test.ts` 擋 src 再 import `@/web/Config` / IPC / `import.meta.env`
7. **未解析詞綴不丟棄**:`unknownModifiers` 一律顯示(UI 的 UnknownModifier、CLI 的 ⚠ 清單)。
8. Windows 環境:寫含中文的檔案用 Write/Edit,不用 PowerShell 讀改寫;spawn Electron 前移除 `ELECTRON_RUN_AS_NODE`(build/script.mjs 已做)。
9. **介面語言 `uiLanguage` ≠ 客戶端語言 `language`**:`language` 決定資料集與剪貼簿解析(切換要重載資料);`uiLanguage`(`cmn-Hant|cmn-Hans|en`)只換 UI 字串與托盤選單,不重載資料。新增 UI 字串兩語系都要補(`renderer/src/i18n/{cmn-Hant,en}.json` 的 `ppz.*`;簡中 `cmn-Hans*.json`(大陸用詞、遊戲名詞沿用台服譯名;2026-12-08 合併 PR #95)手動維護,沒補的鍵會退回繁中 → 英文;**簡中只是介面語言,查價不支援簡中**(使用者 2026-12-08 裁定:`language` 仍只有 `cmn-Hant|en`、不支援國服客戶端;設定 › 一般選簡中時語言列下方有一句說明 `ppz.ui_language_hans_note`);托盤在 `main/src/tray-strings.ts`;托盤右鍵選單只有 在瀏覽器開啟設定 / 版本灰字 / 檢查更新 / 結束,雙擊圖示叫出視窗;「開啟設定資料夾」在設定 › 更新與關於,IPC `config-open-folder`)。
   **第 27 步(查價依物品文字自動判斷語言,`docs/item-language.md`)**:國際服的剪貼簿文字語言 ≠ `language` 時改用文字的語言解析(查詢只用語言無關鍵 → 與客戶端語言設對時逐字相同);
   台服一律 `language`(英文文字照舊 `item.wrong_language`)。判斷 = `core/src/realm/item-language.ts`(名牌區 `ITEM_CLASS` / `RARITY` 標頭,**字串取自各語系 client_strings**);
   兩代 `assets/data/index.ts` 每個語系一套繫結(`activateLangData`,最多兩套、綁 DataSource、失敗回復),`loadForLang` = 客戶端語言那一套(PoE2 `PRIMARY_DATA` / PoE1 `PRIMARY_LANG`);
   adapter `prepareItemText(text, realm)` / `dataLanguage()`,與 `loadData` 共用佇列。renderer `App.vue` `load()` 先 `prepareItemText` 再解析;`dataLanguage`(`web/games/active.ts`)決定 `useIntlSite` 與一鍵回報重算;
   ⚠ **背景功能(揭露面板 OCR、符文塑形)的「客戶端語言」一律取 primary,不得改回讀 `LOADED_DATA`**(查價時目前那一套可能是另一語言);PoE2 host 選項 `language` 由 adapter 設,renderer provider 不給。
10. **主題 token 來自 PobTools `app.css`**(`renderer/src/theme/pobtools.css`);Tailwind 的 gray 色階等是指向 token 的別名,**移植的 poe1/poe2 `.vue` 不改 class**(例外:2026-10-24 Tailwind 4 升級的批次改名,見規則 6);要改色改 token。淺色主題下 tooltip 維持深色島。
11. **Regex 資料由本專案的產生器產生,不手改**(2026-11-13 使用者裁定;PobTools 已移除正則功能,原本的單向同步與「演算法與 C++ 版同步」都作廢):`node scripts/gen-regex-data.mjs --from ../Pob2/pob-zh-engine` 跑 `regex/gen/gen_regex_data{,2}.py`(Python 3.12;自 PobTools 未版控的 `tools/` 搬入,移入時產出與原資料逐位元組相同)→ 寫 `data/regex/regex_poe{1,2}.json` 並重寫 MANIFEST `data/regex`(記 `fetchedAt` + 兩代 `game_version` + `stats.json` sha256)。輸入 = `<from>/tools/{ggpk_zh,ggpk2_zh}/{cache,schema,out}`(**維護者本機的 GGPK 抽取,3.8 GB,不在任何版控**;被清掉就要重抽 GGPK)。要改頁面 / 語料就改產生器的 `PAGES` 再重產;產生器檔是 CRLF,改的時候保留行尾。新增或改頁後 `regex/test/golden/selftest-report.json` 的該頁列由 TS 實作算出後手動更新(C++ 報告已不存在),`perf-equivalence.json` 用 `PERF_EQ_WRITE=1` 重產並逐鍵確認只有預期的頁變動。
12. **更新器**(2026-09-30 使用者裁定改為自動):設定 `autoUpdate`(預設開)+ 安裝版 = 背景自動下載、**下次開啟程式時提示後靜默套用**(2026-12-23 起;`startup-update.ts`,記錄 `userData/pending_update.json`,同一版最多自動試 2 次、30 秒內取回才裝、`--relaunched` / `--preview` 不裝;**不可改回結束時安裝**:使用者結束後馬上關機,舊版已移除、新版還沒複製,整個程式不見),
    關於頁另有「立即重啟並更新」(`quitAndInstall(true, true)`);`autoUpdate` 關 = 手動下載 / 安裝;portable 只導去 Releases。狀態機與旗標規則在 `main/src/updater-core.ts`(有測試)。
    `autoInstallOnAppQuit` 一律 false。
    **安裝中斷與捷徑防呆(2026-12-23)**:`main/build/installer.nsh` 移走舊版前檢查磁碟空間、在 HKCU RunOnce 登記「下次登入補裝」,檔案齊全才刪(寫在安裝檔 → 從舊版升上來那次就有效);
    靜默更新的小視窗**遊戲開著時不顯示、平常放右下角不搶焦點**(使用者裁定:不要影響正在遊玩),新版提醒在遊戲前景時也不跳(`canShow`);`install-space.ts` 門檻與 nsh 一致(測試鎖住);
    `shortcut-repair.ts` 啟動 10 秒後修指向不存在檔案的本程式捷徑;所有使用者安裝不自動裝、只提醒;可攜版解壓到各自的暫存目錄(`unpackDirName: true`,`portable-temp.ts` 清殘留)。
    改安裝程式後跑 `node scripts/installer-guard-test.mjs [--quick]`(真安裝檔、另一個名稱;會短暫出現小視窗,**使用者在玩遊戲時不要跑**)。docs/release-flow.md「安裝中斷的復原」。
    **設定檔**:`config-file.ts` 暫存檔換名 + `.bak`;讀不到又沒有備份 → 這次執行不存檔(不蓋掉原檔)。**熱鍵被佔用**:`Shortcuts.ts` 每 10 秒 / 喚醒 / 解鎖時只補註冊被佔用的,狀態經 `hotkey-registration` 即時到設定頁。
    無輸入控制:第二個行程帶 `--quit`(= 托盤「結束」)/ `--install-update`(= 立即重啟並更新)轉交主行程(`second-instance`)。
    本機真安裝檔實測:`scripts/make-local-update-test.mjs`(docs/release-flow.md「本機實測」)。`electron-builder` 永遠 `-p never`;發版照 `docs/release-flow.md`,**使用者說「發」才 `gh release create`**。
    發版紀錄:v0.1.1 為線上更新測試版,已撤下(Release / tag 刪除,版號還原為 0.1.0 重新發佈)。Release 建立後約 1 分鐘內 GitHub `releases/latest` 可能仍回舊版。
    **啟動提示**(`main/src/startup-toast.ts` 純邏輯有測試 + `main.ts` `showStartupToast`):第一次收到 Electron 視窗的 host-config 時在工作區右下角顯示約 3 秒
    (所有提示畫在**遊戲所在螢幕**,`toastWorkArea`;沒有遊戲視窗 → 主螢幕;code review 第 B 批)
    (不搶焦點 `showInactive`、點擊穿透、data URL 無腳本);`userData/last_run.json` 的 `lastRunVersion` 較舊 = 更新後第一次啟動 → 顯示「已更新至 vX」。
    設定 `startupToast`(一般分頁,預設開);控制參數 / `--preview` / 預覽端 / 第二實例 / selftest 不顯示;`--toast-selftest <png>` 只截自己的 webContents(docs/release-flow.md「啟動提示」)。
    第 16 步:overlay 模式遊戲視窗「不在 → 附著」時再顯示一次(`shouldShowGameAttachToast`;啟動時遊戲已在 = 第一次 attach 且 5 秒內 → 不重複);
    褻瀆 / 符文暫停熱鍵按下顯示「褻瀆辨識:已啟動 / 已暫停」等通知(`scanToastMessage`,`--toast-selftest --toast-scan=reveal:on,rune:paused`);
    所有提示共用一個視窗(`presentToast`,畫面上已有就換內容重新計時)。兩個暫停熱鍵相同 → `shortcut-actions.ts` 合併成 `scan-toggle-both`
    (`nextScanPaused`:任一在執行 → 全停,全停 → 全開),設定頁 `hotkey-conflicts.ts` 標 `shared` 不標重複(docs/reveal-ocr.md)。
    **更新提醒(第 34 步,2026-10-04)**:`main/src/update-reminder.ts`(純邏輯)+ `main.ts` `showUpdateReminder`:有新版(`downloaded` → 安裝;`available` 安裝版 → 開關於並下載;
    `available` portable → Releases 頁;版號取自 updater 回報)時右下角立刻一次、之後每 10 分鐘(「稍後」/ 約 5 秒淡出,滑鼠停住暫停淡出),「略過此版本」存設定 `updateSkippedVersion`
    (main 送 `update-reminder-skip` → renderer 寫檔,不在 `PREVIEW_EVENTS`);**沒有新版絕不彈**;設定 › 關於 `updateReminder`(預設開)、`--preview` / selftest / 安裝中不彈。
    提醒是**可點擊**的獨立視窗(`focusable: false` + `showInactive`,不搶焦點,不經 overlay → 不受 30.4 閒置隱藏影響);頁面無腳本,按鈕 = `https://ppz-reminder.invalid/<動作>` 連結,
    main `will-navigate` 攔下判斷(⚠ 不可改回 `#` 錨點:data: 頁面不發 `did-navigate-in-page`)。與一般提示同位置:一般提示優先(提醒收回、稍後再出),提醒等其他提示結束才出現。
    常駐期間每 2 小時重新檢查更新(`UpdaterCore.periodicCheck` / `shouldPeriodicCheck`;原本 16 小時)。開發模式 `install()` 一律拒絕(假 feed 的假 exe)。
    `scripts/make-fake-update-feed.mjs` 預設版號 = package.json patch + 1(原本寫死 3.29.1)。
    **桌面捷徑(2026-11-16,v0.3.11)**:設定 › 一般「建立桌面捷徑」→ IPC `desktop-shortcut-create`(`main/src/desktop-shortcut.ts`,安裝版與可攜版都能用;同檔設 `APP_USER_MODEL_ID`);安裝檔每次安裝都建立桌面與開始功能表捷徑;釘選工作列 Windows 不給程式做,只有文字說明。
    **查價熱鍵延遲(2026-12-12,使用者要求叫出面板不能有延遲)**:① `HostClipboard` 送出複製鍵後前 100 ms 每 8 ms 讀剪貼簿(Windows 計時器實際約 16 ms),之後 48 ms(原本固定等 48 ms 才第一次讀);讀到就交出,還原剪貼簿在背景做。② `main/src/hotkey-priority.ts`:按住 Ctrl 的前 1.5 秒、查價進行中、讀到物品後 300 ms,三個掃描(`hotkeyHold`)不擷取 / 不 OCR,擷取與放大編碼之間讓一次事件迴圈(實機記錄:掃描撞上按鍵會讓複製鍵晚 62 ms)。**main 上新增同步的重工作(> 10 ms)時一律先看 `hotkeyHold`**。測試 `main/test/{hotkey-priority,host-clipboard}.test.ts`。
    **聊天輸入框有游標時查價沒反應(2026-12-13,Discord 回報 + 實機記錄)**:遊戲這時不會複製游標下的物品(log `與按鍵前相同(遊戲沒有複製)`);視窗失焦再回來游標就消失。`main/src/copy-refocus.ts`:送出複製鍵 150 ms 沒讀到物品 → overlay 取得焦點 → 還給遊戲 → 重送複製鍵(最多兩輪,第二輪失焦停 150 ms:只停 50 ms 實機約一成游標沒消失;只在 Windows overlay 模式;程式分不出聊天游標與「游標下沒有物品」,兩者都會切換焦點)。重送後修飾鍵已放開 → 一律開鎖定面板。鎖定熱鍵的修飾鍵一律先放開再送 Ctrl + C(2026-12-25 起不再送 Alt)。**不可改送 Esc**(會關掉聊天視窗、物品浮窗跟著不見)。測試 `main/test/copy-refocus.test.ts`(假遊戲);使用者 2026-12-13 實機確認單輪版 8 次成功 7 次,第二輪是之後補的、**待實機確認**。重送時 Ctrl+D 的使用者可能還按著 Ctrl:`trackHeldKeys` 落空後才短暫開全域掛鉤讀真實修飾鍵狀態,還按著就不送放開(否則同一次按住的下一次查價、Ctrl + 點擊失效)。
    **查價熱鍵偶爾沒反應(原因未明,只有診斷)**:`Shortcuts.ts` 在全域掛鉤開著時看到查價熱鍵的主鍵按下、300 ms 內全域熱鍵沒觸發 → app-log 一行 `[shortcuts] 按了 … 的按鍵但全域熱鍵沒觸發:多按 … 少按 …`;**不改行為、不另外持有掛鉤**(掛鉤沒開就沒有這行)。驗證參數(非 packaged):`--reminder-interval-ms=`、`--reminder-auto=later,skip`、`--toast-display=secondary`(docs/release-flow.md「更新提醒」)。
13. **一鍵回報不含 accountName**(`feedback.ts` 也會遞迴剝掉 account/token/cookie 類鍵);只開預填網址,不自動上傳。
    **預填網址的長度要量「沒登入 GitHub 時被導去的登入網址」**(`issueUrlCost`:整個網址再編碼一次,中文每字 15 字元;超過約 7000 GitHub 回 500「Whoops」,2026-11-15 實測);放不下先拿掉查詢 JSON、再拿掉解析摘要,還是不行才走剪貼簿(網址仍帶不含原文的摘要:使用者常沒貼上)。
14. **派工/驗證禁止合成鍵盤/滑鼠輸入**(SendInput、uiohook 模擬、PowerShell SendKeys 等):GUI 行為由使用者實測,自動驗證只用 log、DOM 錨點、`--window` 無輸入啟動。
    聊天指令 / 倉庫搜尋(`text-box.ts`)在執行期會對遊戲送鍵,**驗證只准注入假 keyTap / 假剪貼簿的單元測試**,不得為了驗證真的觸發。
15. **poe.ninja 只有國際服**:只在 `realm === 'intl'` 抓;價格表快照 15 分鐘 TTL(`userData/cache/ninja/`),同一執行抓過後 31 分鐘才更新,且最近 20 分鐘有人查價才上網。
    自動驗證/測試**只用錄製檔**(`core/test/recordings/ninja/`),不為了測試真的打 ninja。
16. **Regex 資料 schema 2**:`labels{zh,en}` 以資料檔為準,`data/regex/labels.poe*.json` 只補缺鍵(`regex/scripts/gen-labels.mjs` 從 PobTools clientstrings 以**鍵**取值);
    `templates.json` 手寫,鍵必須在資料檔 / 演算法頁找得到(測試擋)。演算法頁、合併、分享碼全部自寫,**不參考 poe.re 原始碼**(無 LICENSE)。
17. **拆粉基數以 APT `unique.disenchantValue` 為主**;poe-dust 只補 `goldCost` / `slots` 與排行的**固有勢力**(`inherentInfluencesFromPoeDust`:只接受 n=1/2 且 q0、q20 兩欄恰好吻合),不覆寫 disenchantValue。
    單件查價有物品文字,勢力照 parser;資料同步後重跑 `node scripts/dust-crosscheck.mjs` 並更新 `core/test/dust.test.ts` 的統計。
18. **瀏覽器預覽伺服器只綁 `127.0.0.1` + 每次啟動隨機 token(`/t/<32 hex>/`,錯一律 404)+ `Host` 必須正好是 `127.0.0.1:<port>`(否則 421)**,跨站 `Origin` 403。
    RPC 權限不得多於 Electron renderer(`http-fetch` 仍受 `ALLOWED_HOSTS`);`item-text` 不送預覽(避免重複查價)。
    **預覽端改遊戲 / 視窗標題 / overlayMode 不 relaunch**,只回 `needsRestart: true` 顯示「下次啟動才生效」(overlay 綁定只能在啟動時做)。
19. **褻瀆 Tier:進階複製以遊戲給的為準(不動);一般複製是推定,UI 一律標「推定」**(候選多個就列候選、範圍外不硬給)。
    **複製鍵兩個遊戲都只送 `Ctrl + C`(2026-12-25 使用者裁定:QQ 截圖、AI 助理輸入列等被叫出來的問題儘量避免)**:PoE2 0.5.0 / PoE1 3.29 起遊戲複製一律是進階格式,**不要再加 Alt**;熱鍵含 Alt / Shift 時先放開(左右都放)再送,Ctrl 隔 10 ms 放開後才開面板。例外:快速查價「按住」鍵選 Alt 時手還按著(設定頁有說明)。測試 `main/test/copy-refocus.test.ts`。
    v0.9.2 以前的版本回報「改了查價熱鍵還是觸發別的程式」= 當時送的 `Ctrl + Alt + C` 造成的,見 `docs/desecration-tiers.md`「熱鍵」。
20. **PoB2 資料版本鎖 = `--git` 的 commit(逐檔驗 git blob sha1),或 portable `manifest.xml` 的逐檔 sha1**:`build-desecration-tiers.mjs` 驗證磁碟檔與 manifest 相符才產生(`--allow-mismatch` 只給本機實驗);
    輸出不含時間戳、可逐位元組重現;profile id(`p000…`)隨 PoB2 版本漂移,不得存到資料檔以外的地方。
21. **揭露面板 OCR 不送任何輸入、不上傳**:自動辨識只截圖 + 本機內建模型;`reveal-scan-result` 不進 `PREVIEW_EVENTS`;
    **Windows 的 OCR 只用內建模型**(2026-12-29,使用者指定 Electron + Rust napi-rs:`native/ocr`(oar-ocr / PP-OCRv6)→ `create-ocr.ts` → 子行程 `ocr-worker.ts` → `rust-ocr.ts`;不需要語言包);**不可改回或退回 Windows OCR / PowerShell**(使用者裁定:會有嚴重問題),起不來就在設定頁說明(`model-load`);要用 OCR 一律走 `createOcr()`;`npm run build-ocr` 要 Rust 1.95,模型雜湊在 `native/ocr/models.json`;改模型 / 門檻後重產 `*.model.json` 並跑 `poe2/test/ocr-model-fixtures.test.ts`;
    **程式任何地方都不准啟動 PowerShell 或用 Windows OCR**(使用者 2026-12-29 裁定;守門 `main/test/no-powershell.test.ts`):要問 Windows 的一律經 koffi 直接呼叫(`main/src/win-native.ts`、`gamepad-native.ts`、`windowing/window-titles.ts`);安裝程式用 tasklist;electron-updater 自帶的 PowerShell 簽章驗證打包時換掉(`main/build/updater-verifier.mjs`,換上的**一律拒絕**);以後加程式碼簽章要先在那裡補上驗證,不可改成放行;
    **OCR 語言包預設跟著客戶端語言**(第 22 步,`main/src/ocr/ocr-lang.ts`:PoE2 `language === 'en'` → `en-US`,其他 → `zh-Hant-TW`;換語言 `WinOcr.setLang` 重啟行程、兩個掃描 `ocrLangChanged()`);
    **第 25 步起辨識語言獨立**:`ocrLang`(`follow` / `cmn-Hant` / `en`,預設 follow)與介面語言、客戶端語言三者獨立,**有效辨識語言**(`effectiveOcrLang`,main / renderer 各一份純函式、測試對照)決定 OCR 語言包與比對索引;`ocrLang` 在 `HOST_CONFIG_IMMEDIATE_KEYS`;符文塑形辨識語言 ≠ 客戶端語言時 `ensureRuneshapeIndex` 另讀那個語言的 `items.ndjson`(輸出 `name` 仍是客戶端語言;`docs/runeshape.md`「辨識語言獨立設定」),褻瀆 `matchRevealLines(rows,{lang})`;UI 只放一處(設定 › 自動辨識 › 共用卡片,兩者共用;第 39 步前在褻瀆卡片);
    **內建辨識起不來要說明**:啟動時(PoE2)與使用者操作辨識後檢查,失敗就提示、設定頁寫原因(`model-load`);遊戲在前景時啟動檢查不跳提示(docs/reveal-ocr.md「內建模型與起不來時」);
    英文比對另走 `normalizeOcrTextEn` / `EN_FUZZY` / 英文否決關鍵字,**繁中函式省略 `lang` = 改版前行為,不得改動繁中路徑**(docs/reveal-ocr.md「英文客戶端」、docs/runeshape.md「英文客戶端」);
    比對結果一律標出 profile 不精確(「?」)與模糊命中(「≈」),對不上的行顯示原文。
    **框選區域(WP-S2)只在 overlay 的無頭頁面 / 假 host 驗證**(CDP `Input.dispatch*` 只作用於無頭頁面);`ocrRegion` 一律存 client 比例,main 以 client 尺寸換算再減擷取偏移;
    **框了區域就只看區域**(2026-10-01 第 13 步使用者裁定,推翻原本「區域內沒找到必須退回整張」):區域內沒找到面板 → 清徽章、設定頁顯示「區域內沒找到面板」,不改找整個畫面(會把物品浮窗當成面板);
    沒框區域才自動定位整個畫面;`ocr-region-pick` 不進 `PREVIEW_EVENTS`。
22. **renderer 錯誤一律進 main log**(2026-10-03):main 只收得到 renderer console 的訊息字串(沒有堆疊),所以 `renderer/src/web/renderer-errors.ts` 自己組成一行 `[renderer-error] <位置>(<Vue 來源>) <錯誤> + 堆疊`;
    入口 = `app.config.errorHandler`、`window` error / unhandledrejection(renderer `main.ts`)、查價區的 `ui/ErrorBoundary.vue`(子元件 setup / 渲染 / watch 出錯 → 錯誤框 + 重試,換物品清除;事件處理出錯只記 log)。
    **查價面板空白一律先搜 log 的 `[renderer-error]`**;沒有 = 不是拋錯,是 v-if 把整塊藏掉(例:PoE2 未鑑定傳奇沒掛 UnidentifiedResolver,`docs/poe2-port-notes.md`「renderer 接線」;PoE1 同樣問題 2026-10-08 使用者回報羊毛之鞋,補移植 APT `unidentified-resolver/UnidentifiedResolver.vue` 逐字,測試 `renderer/test-vue/poe1-unidentified-mount.test.ts`)。
23. **常駐記錄 + 設定 › 記錄**(第 28 步,2026-10-03):`main/src/app-log.ts` 在 `main.ts` 最前面**只攔一次** console.log / warn / error(`captureConsole`;`--ppz-log-file` 的同步附加寫檔改掛 `appLog.onLine`,行為不變),
    renderer 轉印(`console-message`)改依等級走 `console.log / warn / error`(行首仍是 `[renderer] `,renderer-error 因此是 error 等級)。**不要再另外攔 console**。三個出口:
    ① `LogRing` 環形緩衝最近 3000 行(每行 `seq` 遞增、單行上限 8000 字元);② `LogFileWriter` 寫 `userData/logs/exile-appraiser-<YYYY-MM-DD>.log`
    (**非同步** write stream、單檔上限 20 MB 超過換 `.1`(只留一份,覆蓋舊的)、跨日換檔、whenReady 後先 `purgeOld()`(依修改時間刪 7 天前、只動符合檔名規則的檔)再 `attachFile` 補寫已在緩衝裡的行、寫檔失敗只回報一次且不再進 console 鏈);
    ③ `LogBatcher` 即時追加(~200 ms 一批,**只有 renderer 送 `log-subscribe(true)` 之後才累積 / 送**;視窗 `did-start-loading` 重置訂閱)。
    IPC(都在 `main.ts` 登錄表):`log-get`(invoke、預覽可讀;`sinceSeq` 只回較新的 → `{ entries, lastSeq }`)、`log-subscribe`(send、預覽 no-op)、`log-open-folder`(invoke、`preview: false`);事件 `log-lines` **不進 `PREVIEW_EVENTS`**,預覽端記錄分頁每 2 秒用 `sinceSeq` 輪詢(`Host.logIsPolled`)。
    renderer:`settings/tabs/Log.vue`(`SettingsTabId` `log`,在「關於」前;`.settings-body` 加 `.fill`;虛擬捲動重用 `virtual-window.ts`、列高依 `useSettingsFs`;自動捲到底 / 往上捲暫停 / 捲回恢復;
    「清除畫面」只清畫面,模組層級記 `clearedUpTo` seq,不刪檔)+ `settings/log-view.ts`(**純函式**:`filterLogEntries`、`matchesFilter` 以行內容 tag 判定 OCR / 查價 / 熱鍵、`isErrorLine`、`mergeLogEntries` seq 去重、複製格式 `formatLogLine` 與 main `formatLogEntry` 逐字相同)。
    **新增記錄 tag 要讓篩選抓得到,就改 `log-view.ts` 的三組 tag 清單**(子字串比對,含 `[renderer] ` 轉印行)。**隱私**:記錄只存本機、不自動上傳;回報問題請使用者在「設定 › 記錄」自己複製貼上,或按「匯出記錄檔」(2026-11-26,IPC `log-export` `preview: false`:存檔對話框,內容 = 版本 / 系統 / 設定摘要 `log-view.ts` `logExportSummary`(不含帳號)+ 今天與昨天的記錄檔 `pickExportLogFiles`,上限 30 MB 留最後面)。
    **查價 / 倉庫辨識的診斷記錄點(2026-11-26,使用者回報「啟動正常但查價沒反應」)**:查價一次依序是 `[shortcuts] 觸發` → `送出複製鍵` → `讀到物品文字`(逾時 = `[ClipboardPoller] No item text found.(… describeClipboard)`:剪貼簿空 / 與按鍵前相同 / 第一行不是支援的標頭;**剪貼簿可能是密碼,只有 ≥ 3 行且像「標頭: 值」才記冒號前的標頭名;匯出檔的使用者資料夾換成 `%USERPROFILE%`(`maskHomeDir`)**)→ renderer `[app] 收到物品文字` → `[app] 解析` → `[http]`(`http.ts` `httpLogLine`:交易站每筆、poe.ninja 只記失敗;失敗附 HTML(Cloudflare)/ JSON 錯誤開頭)。倉庫:`[stash] 設定:` / `擷取:`(有變才記)、沒找到按鈕(顯示中或熱鍵等待時認到 0 顆也記,30 秒一次)、判不出子頁(p99)、`收起倉庫價格(原因)`(`hide` 一律帶 `why`,測試守門)、renderer `[stash] 徽章 …`(各狀態格數,有變才記)。測試 `main/test/diagnostic-logs.test.ts`。
24. **效能量測**(第 29 步,2026-10-03,`docs/perf/README.md`):內建診斷 `main/src/perf/perf-monitor.ts`(`--perf-log` 或設定 › 記錄 › 效能;開關存 `userData/perf.json`,**不進 config.json / host-config**;預設關)每 5 秒記 getAppMetrics、卡頓(`perf/lag-probe.ts`,capture-bench 共用)、uiohook 事件、兩個 PanelScan 與 PoE1 `StashScan`(B8,`stashSnapshotOf`,情境 `+stash`)擷取 / OCR / 被擋原因、GameDetector 列舉與**情境鍵**(`deriveScenario`),寫 app-log `[perf]` 一行 + `userData/logs/perf-<日期>.log`(JSONL schema 2,共用 `LogFileWriter` 的 `fileName` / `isOwnFile`)。
    **B8(2026-10-14)整個 app**:renderer 指標 `renderer/src/web/perf/renderer-perf.ts`(longtask、rAF 幀間隔 p95(只在視窗顯示且 overlay 有內容時)、查價延遲 = 物品文字 → 第一個交易站請求 / 第一筆結果(`IPC.ts` `proxy` 的 `perfHooks.trade`)、背景圖載入 / 繪製 / 編碼 / 解碼 / 快取換上(`perfHooks.bg`))只在 main 廣播 `perf-state` 開著(或啟動時 `perf-get` 開著)才啟動,每個取樣間隔送 IPC `perf-renderer`(send、`preview: false`;main `RendererPerfAccumulator` 驗證累加);摘要依區塊分列(`perfSummarySections`:行程 / main 卡頓 / renderer / 查價 / 辨識 / 背景圖 / 系統,設定頁逐列);背景圖旗標用記憶體(`config-save` 時 `bgActiveFromConfigText`),**取樣不再讀 config.json**;背景圖每次重畫一行 `[bg]` app-log(不論 perf 開關)。
    **關著必須零成本**:不開計時器 / 監聽 / 寫檔器,模組計數只准 `++`(`detectorCounters`、PanelScan `sched.captures` / `blockCounts`、StashScan `counters` / `blockCounts`);renderer 0 observer / 0 rAF / 0 計時器、`perfHooks` 為 null。IPC `perf-get` / `perf-set` / `perf-open-file` / `perf-renderer` 全部 `preview: false`,事件 `perf-state` 不進 `PREVIEW_EVENTS`。
    外部量測 `scripts/perf-scenario.mjs`(只讀:Win32_Process + Get-Counter,PresentMon 有才量 FPS;**只印提示等使用者按 Enter,絕不送輸入**);基準表 `docs/perf/baseline-v0.1.2.md` 由使用者實機跑。
    **第五輪閒置降耗**(`docs/perf/changes-round5.md`,改前改後數字):30.2 PanelScan 被 `scanBlock` 擋下不再每秒重排(`nextTickDelay`:停用 / 不是 PoE2 不排、其他原因 10 秒保底;
    事件 `poke()` / `wake()`(attach / detach / moveresize)立刻重看)。**新增會改變 scanBlock 結果的狀態時,記得在那個事件 `poke()` 掃描**,否則最壞要等 10 秒保底(停用時永遠不會重看)。
    30.3 GameDetector 兩款遊戲都不在時列舉退避 2 → 5 → 10 秒(`absentDelayMs`;有任一款 / 候選確認期每 2 秒,連續 2 次條件不變),退避中 `nudge()`(attach / detach / active-change / powerMonitor resume、unlock-screen)立刻重查;
    另一款遊戲啟動沒有事件可接(overlay 原生只回報綁定標題)→ 最壞偵測延遲約 12 秒(`docs/game-auto-switch.md`)。
    30.8 poe.ninja 4 分鐘定期更新不再常駐:`queuePricesFetch` 才 `touch()`(`renderer/src/web/background/interest-refresh.ts`),最近一次查價 20 分鐘後關掉計時器;**新的「有人在查價」入口一律呼叫 `queuePricesFetch`**,不要自己 `load()`。
    30.6 背景圖:關閉 / 容器隱藏時圖層整個不掛載(`BgLayer.vue` 閘門 + `bgBakeCache` 保留畫好的圖),霧面 0 也預先處理;**新增會藏起 `.bg-host` 的狀態要同步傳給 `<bg-layer :shown>`**。
    30.7 調查(不改程式):electron-overlay-window 的原生 hook thread(83 ms 計時器 + 全系統 FOREGROUND / MINIMIZEEND + 前景 NAMECHANGE)**沒有 stop API、attach 後常駐到結束**;遊戲沒開時約 0.045 % 單核,比 GameDetector 一次 `getSources` 列舉便宜得多,延後 attach 得不償失。
    30.4(未量測,使用者裁定略過):overlay 視窗閒置隱藏 —— 遊戲在前景、overlay 沒焦點、renderer 回報(IPC `overlay-content`,`renderer/src/web/overlay/overlay-content.ts`)
    面板 / 設定 / 框選層 / 兩個徽章層都沒有 → 延遲 500 ms `hide()`,有東西立刻 `showInactive()`(`main/src/windowing/overlay-idle.ts`;只藏 / 只再顯示自己藏的,遊戲失焦 / detach 交還套件;
    `OverlayWindow.isInteractable` setter 在 `activateOverlay` 前同步顯示;查價熱鍵讀剪貼簿前 `wake()`)。**新增畫在 overlay 上的東西一定要接進 `overlayLayers` / App.vue 的回報**,否則遊戲前景時視窗可能藏著;
    限流狀態鈕只在 `panelVisible` 時掛載(展開時的 1 秒輪詢跟著停)。
    30.1(未量測,使用者裁定):倉庫頁籤捲動只在「開著 + 遊戲前景 + **按住 Ctrl**」才持有 uiohook 掛鉤(`stashScrollShouldHold`);Ctrl 由 `main/src/ctrl-watch.ts` 每 50 ms 經 koffi(`win-native.ts`)`GetAsyncKeyState` 偵測
    (只在前景 + 開著時輪詢、10 分鐘不需要就關;不裝掛鉤、不送輸入);用不了(非 Windows、DLL 載入不了)→ 退回前景期間一直持有。
    30.5(未量測):硬體加速改為設定 `hardwareAcceleration`(預設 false = 改版前一律關;`main/src/hw-accel.ts`):main 在 `migrateLegacyConfig` 之後、ready 前同步讀 config.json,selftest / 控制參數 / 第二實例一律關;
    不進 host-config,改了要重新啟動(設定 › 一般「立即重新啟動」= IPC `app-relaunch`:renderer 送整份設定、main 寫檔再 `relaunchSelf`;`hw-accel-active` 回這次啟動的值;兩者 `preview: false`)。

## 指令
```bash
npm install                      # 一次裝完六個 workspace(core / poe1 / poe2 / regex / renderer / main,含 Electron)
npm test                         # verify-data + core / poe1 / poe2 / regex / renderer(兩份 vitest 設定)/ main 的 vitest
npm run typecheck                # core / poe1 / poe2(tsc + vue-tsc)/ regex / renderer(vue-tsc)/ main
npx vitest run test/foo.test.ts  # 單一測試:在該 workspace 目錄下跑(例 cd poe2 後)
npx vitest run -c vitest.vue.config.mts test-vue/foo.test.ts   # renderer 的元件掛載測試(test-vue/)要用這份設定
npm run build-ocr                # 內建 OCR 原生模組(native/ocr,Rust 1.95);npm run package 會先跑它
npm run check -- <物品.txt> [--game poe2] --realm both [--online]   # 無頭驗證:兩區 payload / 端點 / 網頁網址;--online 真的打(可能被 CF 擋)
npm run cli --workspace regex -- --game poe1 --page map_mods --lang zh --mode any --random 7,5   # Regex 無頭產生 + Verify(--list 列頁面)
node scripts/gen-regex-data.mjs --from ../Pob2/pob-zh-engine   # Regex 資料產生(regex/gen/*.py 讀 pob-zh-engine/tools 的本機 GGPK 抽取)→ data/regex/regex_poe{1,2}.json + MANIFEST;在 worktree 裡 --from 要給絕對路徑
node scripts/sync-runeshape-data.mjs --from ../Pob2/pob-zh-engine   # 符文塑形配方結果 → data/poe2/runeshape/recipes.json + MANIFEST(來源 tools/ggpk2_zh/out/poe2/tables/expedition2recipes.json;新賽季重抽 GGPK 後重跑)
node regex/scripts/gen-labels.mjs --from ../Pob2/pob-zh-engine  # Regex 暫代標籤 data/regex/labels.poe*.json(clientstrings,以鍵取值)
node scripts/sync-dust-data.mjs --from <poe-disenchant-tool clone>   # 拆粉資料 data/dust/poe-dust.json + LICENSE + MANIFEST
node scripts/dust-crosscheck.mjs                            # APT vs poe-dust 交叉比對 → docs/dust-crosscheck.md
npm run build-icons              # brand/*.svg → icon.png/ico、tray-*.png(冪等,重跑 hash 不變)
npm run dev:renderer             # Vite 5173(純瀏覽器只能看 UI)
npm run dev:main                 # esbuild watch + 啟動 Electron(需先起 dev:renderer)
npm run dev:main -- --window --preview --no-updates --user-data-dir=<暫存目錄>   # 另開瀏覽器預覽,log 印 `[preview] --preview:<網址>`(預覽供應已 build 的 renderer/dist)。⚠ 驗證時務必帶 `--user-data-dir`(隔離真實設定),並先看 log 的 `[main] 視窗模式 window(--window)` 與 config 路徑再開網址;2026-10-24 前根目錄 `dev:main` 結尾沒有 `--`,npm 11 會把 `--window` 等參數當自己的旗標吞掉,實際以 overlay 模式、真實 `%APPDATA%\exile-appraiser` 啟動
node scripts/build-desecration-tiers.mjs --git <PoB2 commit 或 dev>   # (或 --from <portable>/Data) 褻瀆 Tier 資料表 → data/poe2/desecration + MANIFEST
node scripts/ocr-fixture.mjs --set all --with-locate   # fixture 截圖 → *.model.json 快照(內建模型;先 npm run build-ocr);*.ocr.json 是舊 Windows OCR 的結果,留作讀錯字樣本、不再重產
npx electron main/dist/main.js --runeshape-selftest <png>   # WP-R2:自動定位 + 手動區域兩條路的耗時、定位框、每列比對與錄製檔價格
npx electron main/dist/main.js --ocr-selftest <png>   # WP-S:無視窗跑 prepare + WinOcr,印行與耗時(先 build main、清 ELECTRON_RUN_AS_NODE)
node scripts/ocr-mask-check.mjs [--fill feather,ring-median,dark] [--control] [--keep <dir>]   # 第 18 步:正樣本畫上徽章 → 不遮(必須重現掉組)/ 遮罩後(比對須與原圖相同)走真 WinOcr;不開視窗、不送輸入
npx electron main/dist/main.js --capture-bench --bench-title=<前景視窗標題> --bench-fixture=<圖,...> --bench-out=<json>   # 第 17 步:overlay screenshot() vs getSources 耗時 + 像素 / OCR 一致性(量測視窗只開在副螢幕;不送輸入、不存影格);只在非 packaged 接受(`cli-flags.ts`),正式版忽略
node scripts/uiohook-hookcheck.mjs [--exe <win-unpacked\ExileAppraiser.exe>] [--user-data-dir <dir>]   # uiohook 全域掛鉤能否註冊(`--uiohook-selftest`;只 start / stop、不送輸入、不拿單一實例鎖);結束碼 0 = PASS
npm run package                  # 先 build(renderer/dist + main/dist)再 electron-builder(nsis + portable),-p never;產物見 docs/release-flow.md
UPDATE_FIXTURES=1 npm test       # 改寫 parser / golden-query 快照;產出必人工 review
node scripts/perf-scenario.mjs --game <遊戲行程名> --hwaccel off --label <版本>   # 第 29 步:逐情境量 CPU / GPU / WS(+ 遊戲 / FPS);手動擺情境按 Enter,不送輸入(docs/perf/README.md)
```

## 發版 checklist
1. `node scripts/bump-version.mjs <0.x.y>`(root、main 與各 workspace 的 `version` + package-lock 一次改齊)→ `npm run check-user-agent`;更新說明寫在 `docs/release-notes/v<version>.md`。
   確認關於頁「支援遊戲版本」(`renderer/src/web/settings/game-versions.ts`)仍是兩代的最新版本,不是就更新。
2. 遊戲改版後先跑 `node scripts/poe1-season/update.mjs`(規則 1)→ `npm test` 全綠(快照差異逐筆 review)。
3. `npm run typecheck` → `npm run package` → 乾淨機器裝一次:熱鍵 → 列表;intl / tw 各查一件真實物品。
4. 產物內含 `LICENSE.txt`、`NOTICE.md`、`LICENSES/`;`latest.yml` 的 `path` = `ExileAppraiser-Setup-<version>.exe`。GitHub Release 由 `gh release create` 手動建(electron-builder 永遠 `-p never`),四個檔與步驟見 `docs/release-flow.md`。
5. 發版前必先讓使用者確認;`git push` 也算對外動作。

## 測試守則
各測試檔的涵蓋範圍見 **`docs/testing-guide.md`**。要點:
- 快照:`poe1/test/parser-fixtures`(真實繁中剪貼簿 → ParsedItem)、兩代 `golden-query`(同一件物品 intl / tw 兩份查詢,stat id 集合相同、intl 名稱全 ASCII);`UPDATE_FIXTURES=1` 的產出必人工 review。
- 中英同名 fixture 必須產生相同查詢(語言無關鍵對接)。
- renderer 元件掛載測試在 `renderer/test-vue/`(`vitest.vue.config.mts`;自寫 `mini-dom.ts` 渲染器,**不裝 jsdom**)。
- 網路一律用錄製檔(`core/test/recordings/`、`poe2/test/docs/fetchResponses*.json`),測試不連網。
- 實跑驗證用 skill `verify`;修 GitHub issue / 開季用 skill `issue-fix-round`。
- GUI(熱鍵、Cloudflare、真實掛單)由使用者實測,不得宣稱已驗。

## 剩餘待辦
待使用者實機確認的項目與已知限制見 **`docs/pending-verification.md`**;各工作包摘要見 `docs/phase{2,3,4,5}-summary.md`。commit / push / 發版逐項等使用者指示。
