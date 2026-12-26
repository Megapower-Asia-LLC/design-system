# Megapower Design System — 使用慣例（群兆視覺設計系統）

這是群兆資訊（Megapower）的官方視覺設計系統。用它生成的所有 UI 都應套用以下 token 與元件 class，產出即為群兆品牌風格。數值來源是 `megaweb/src/styles/*.css`，視覺判斷原則與各種產出的差異在 `megaweb/design/`。

**群兆產出一律淺色白底**：頁面固定寫 `<html data-theme="light">`，不跟隨裝置深色（Aiken 2026-12-24）。下文的 dark mode 是元件能力說明，群兆產出不啟用。

## 套用方式（必讀）

所有樣式來自單一入口 `styles.css`（它 `@import` 了 `tokens/tokens.css` 與 `_ds_bundle.css`）。頁面只要載入 `styles.css`，即取得全部 design token 與元件 class。

- 不需要任何 JS 框架或 provider —— 這是純 CSS（CSS 變數 + BEM class）的設計系統。
- 字體已在 `html`/`body` 設定為 system font stack（PingFang TC / Microsoft JhengHei …），整體字重 600、標題 700。不要自行改字體。
- 顏色、間距、圓角、陰影一律用 token（`var(--…)`），不要寫死色碼。品牌主色是 `var(--color-primary)` = `#F06000`（官方 logo 橘）。

## 樣式語彙（BEM class + token）

這套系統用「語意 class」而非 utility class。生成 UI 時優先組合下列 class；版面細節（grid/flex、間距）用 token 變數自行補。

### 按鈕 `.btn`
- 門面樣式：`.btn--primary`（實心橘）｜`.btn--secondary`（白底灰框）｜`.btn--outline`（橘框深灰字）｜`.btn--ghost`（低調輔助：淡橘底深灰字）
- opt-in 樣式（需另引 `components-app.css`）：`.btn--danger`（危險操作，磚紅底白字）
- 尺寸：`.btn--sm`｜`.btn--md`｜`.btn--lg`
- 在 `.section--dark` 內，`.btn--secondary` 會自動轉淺色描邊。
- **按鈕只有以上五種樣式——不提供、也不得自造 `.btn--success`／`.btn--info`**（語意色當按鈕底色是走鐘前科：飽和綠 #16a34a 對白 3.3:1 fail AA）。操作成功用 toast／訊息回饋，不用綠色按鈕。

### 區塊 `.section`
- 變體：`.section--soft`（淺灰底）｜`.section--dark`（深底，內文自動轉淺）
- 限寬容器：`.section__inner`（max 1200px）｜`.section__inner--narrow`（max 720px，長文）

### 卡片 `.card`
- 變體：`.card--soft`（淺灰底）｜`.card--accent`（左側品牌橘邊條）｜`.card--interactive`（hover 上浮 + 橘框）

### 狀態徽章 `.status`
- 四態：`.status--received`（○ 灰，已收到）｜`.status--active`（● 橘，處理中）｜`.status--done`（✓ 深灰，已結案）｜`.status--cancelled`（✕ 灰虛線框，取消）
- 內含 `.status__icon`（icon slot）；WCAG 1.4.1：icon 形狀 + 文字並存、不單靠顏色。
- **品牌橘對白僅 3.29:1（小字 fail AA）**，故橘只進 `.status__icon`（圖形 3:1 門檻），文字一律深灰。狀態進度一律用此橘+灰套，勿用語意色（如 success 綠）表狀態。
- **業務態擴充規約（門面不新增 class）**：業務狀態映射 canonical 四態、差異用「文字 + icon 字元」表達（icon 從 ○ ● ✓ ✕ ⊘ ◐ ⏸ 選不重複者）。歸類：待確認→received、進行中→active、正常終態→done、異常終態→cancelled。例（報價單）：draft→received(○)、sent→active(●)、accepted→done(✓)、rejected→cancelled(✕)、expired→cancelled(⊘)。禁止自造新態 class（如 `.status--draft`）或引入新色。

### 表單 `.form-*`（Phase 4 收編）
- 結構（門面）：`.form-group` ＞ `.form-label` + `.form-input`｜`.form-select`｜`.form-textarea`｜`.form-checkbox` + `.form-hint`；並排 `.form-row`（640px 收合單欄）
- 錯誤態（opt-in，見下方語意元件）：控件加 `--error` modifier + `.form-error-text`
- focus 已內建（品牌橘框 + 12% tint 光暈，全域 `:focus-visible` 的唯一豁免款）勿覆蓋；控件字級 `--text-base`（16px）勿改小（iOS Safari 聚焦縮放）
- a11y：`label[for]`、錯誤訊息 `aria-describedby` + `role="alert"`、必填 `aria-required`

### 其他 utility
`.container`（限寬置中）、`.skip-link`、`.sr-only`、`:focus-visible`（品牌橘外框）。

## 核心 token（節錄，完整見 `tokens/tokens.css`）

- 顏色：`--color-primary` #F06000、`--color-primary-hover` #D45200、`--color-primary-soft-bg` #FFF7ED、`--color-text` #1E293B、`--color-text-muted` #64748B、`--color-bg` #FFFFFF、`--color-bg-soft` #F8FAFC、`--color-border` #E2E8F0
- 字級：`--text-sm/base/lg/xl`、`--text-display-md/lg`（responsive `clamp`）
- 間距：`--space-2/4/6/8/12`、`--spacing-section`、`--spacing-container`、`--max-width-content/narrow`
- 圓角：`--radius-sm/md/lg/full`；陰影：`--shadow-sm/md/lg`；過場：`--transition-fast/base`
- 狀態：`--color-status-received/active/done/cancelled`（映射 muted／primary／text／muted，狀態語言用）

## 應用層語意色與語意元件（opt-in，非品牌門面）

品牌門面只有橘+灰，**不含** success/warning/danger/info。內部工具（後台／表單）需功能回饋時，另引兩檔（順序在門面之後）：

- **語意色 token** `tokens/tokens-app.css`：muted 版 `--color-success` #2E7D55／`--color-warning` #9A6700／`--color-danger` #B42318／`--color-info` #2C5282（皆過白底 WCAG AA、各附 `-hover`/`-tint`）
- **語意元件** `components-app.css`（依賴上檔）：`.btn--danger`、`.form-input--error`（select/textarea 同型）、`.form-error-text`——內建 fallback，漏引 token 檔 degrade 不爆版

引用方式：CDN `<link href="https://www.megapower.asia/ds/tokens-app.css">` + `…/ds/components-app.css`；npm `@import "@megapower/design-tokens/tokens-app.css"` + `"@megapower/design-tokens/components-app.css"`。

- ✅ 僅限功能回饋：表單驗證錯誤、操作 toast、危險動作確認。
- ❌ 禁用於品牌敘事，與狀態進度（狀態一律用 `.status` 橘+灰）。
- ⚠ 三色皆不過深底；深底（toast／`.section--dark`）改白字 + 彩色 icon。tint 淺底上文字用 `-hover` 深化版或深灰。

## 分層邊界（寫死，生成 UI 時遵守）

| 層 | 檔案 | 內容 | 誰引 |
|---|---|---|---|
| 門面 token | `tokens/tokens.css` | 橘+灰品牌 token、狀態 token | 所有人（含在 megapower.css） |
| 門面元件 | `_ds_bundle.css` | 結構性元件（btn/section/card/status/form 結構） | 所有人（含在 megapower.css） |
| 語意 token（opt-in） | `tokens/tokens-app.css` | success/warning/danger/info | 內部工具另引 |
| 語意元件（opt-in） | `components-app.css` | 帶語意色的元件變體（`.btn--danger`、`.form-input--error`…） | 內部工具另引，**必須先引 tokens-app.css** |

- 門面永遠純橘+灰；語意色與其元件變體只活在 opt-in 兩檔。
- `components-app.css` 依賴 `tokens-app.css`（載入順序：megapower.css → tokens-app.css → components-app.css）；其內部一律 `var(--color-danger, #B42318)` 帶 fallback。**fallback 常值定義為對齊 light 值**——degrade 路徑只保 light，引 components-app 而未引 tokens-app 的消費端**必須釘 `<html data-theme="light">`**。
- **dark mode 條文沿革**：
  - **舊條文（0.4.x 及以前）**：dark mode 為設計系統非目標功能。
  - **0.5.0 條文**（元件能力；2026-12-24 起群兆產出一律釘 light，不啟用）：dark mode 為設計系統核心能力，`[data-theme="dark"]` 與 `prefers-color-scheme: dark` 為正式支援狀態（三態，詳下章）。不實作 dark mode 的消費端須在 `<html>` 上釘 `data-theme="light"` 以維持 0.4.x 視覺行為。消費端仍不得自造 `prefers-color-scheme` 樣式——深色一律吃 DS token。

## Dark mode（0.5.0）

**三態語意**：`:root` 為 light 預設；系統深色（`prefers-color-scheme: dark`）且頁面未釘 `data-theme="light"` 時自動套 dark；`<html data-theme="dark">` 手動勝出雙向。整站釘回淺色 = `<html data-theme="light">`（在 0.4.x CSS 下是無害 no-op，可提前部署）。

**@layer 架構與覆寫鐵則**：DS 樣式全數在 `@layer mp-tokens, mp-components` 內；消費端 unlayered 樣式恆勝（不論 specificity）。因此——

- **覆寫任何 `--color-*` token 必須三塊同構**（`:root` + `@media screen and (prefers-color-scheme: dark){ :root:not([data-theme="light"]) }` + `:root[data-theme="dark"]`）**提供 dark 值；做不到就釘 `data-theme="light"`**。只覆寫 light 值的舊寫法在 dark 態也會恆勝 DS 的 dark token，造成淺底淺字隱形。
- 消費端頁面若有自建 `@layer`，插層順序自行負責；不建層（預設）即最高優先，行為可預期。

**head 必備兩件**（防 FOUC；Astro/SSG 無法在 build time 預知使用者偏好，必用 inline）：

```html
<meta name="color-scheme" content="light dark">  <!-- 釘 light 的頁面改 content="light" -->
<script>
/* 必須位於 <head> 最頂、任何 stylesheet 之前、inline（外部 src 有網路延遲＝閃色） */
(function () {
  var t = localStorage.getItem('mp-theme');
  if (t === 'dark' || t === 'light') document.documentElement.dataset.theme = t;
})();
</script>
```

**切換 UI 官方 snippet**（活範例見 styleguide `/ds/` 頁原始碼）：切換時先在根元素掛 `.theme-switching`（配 `.theme-switching, .theme-switching * { transition: none !important }`）、寫入 `data-theme` 與 localStorage、兩個 `requestAnimationFrame` 後移除——防止 `.btn`/`.card` 等帶 transition 的元素與瞬變元素速度不一的切換撕裂。

**品牌鐵則深色版**：

- 橘 `#F06000` 深色下依然只當 icon／圓點／邊框強調（對深底 4.44:1，比 light 更醒目）；**不得在 badge／標籤／任意文字容器自造橘底包文字**。`.btn--primary`（橘底白字）為唯一經拍板的元件級例外（check-brand EXCEPTIONS 記錄），只能整顆引用、不得仿作。
- **不得以 `--color-text` 當背景色或混色基色**（dark 下 text 反轉成淺色＝隱形）；深色強調區一律 `--color-surface-inverse`。
- `--color-primary-soft-bg`（dark `#523618`）是「橘色環境輕染底」的輔助語意，不得單獨作為狀態唯一線索（搭配 icon／border）；**不得充當 selected／高亮底色**（對深卡底僅 1.03〜1.32:1）。selected 過渡期官方寫法：`.card--accent` 橘左框 + `--color-bg-hover` 亮化 surface 疊加；selected 專屬 token 排 0.6.0。
- 深色下 surface hover 一律**亮化**（用 `--color-bg-hover`），不要 bg→bg-soft 的暗化寫法（會被讀成 disabled）。**hover 容器內的次要文字預設用 `--color-text`、不用 muted**（muted 對亮化後的 hover 底僅 3.8:1，掉出 AA）；muted 只用在非 hover／非強互動 surface。此規則出現多個例外時才考慮補專用 token（0.5.1 pplx 裁定，避免 token 爆炸）。
- 語意色（tokens-app）dark 版為淺 pastel，**僅當前景**（文字／icon／框），不得當白字底色；light 版才可作深色底。
- `disabled` 態（opacity 0.6）對比豁免屬 WCAG inactive 例外——不得把 disabled 樣式挪用到非 disabled 場景。
- 分類／來源型中性標籤（非狀態）勿自造、勿誤用 `.status` 四態；過渡期可用「`--color-bg-soft` 底 + `--color-border` 框 + `--color-text-muted` 字」最小組合（僅既有 token、不寫死色碼），官方 label 元件排 0.6.0。

**Logo 三態**：`<picture media="(prefers-color-scheme: dark)">` 只跟系統、**不跟 `data-theme` 手動切換**——三態頁面用雙 img + CSS 顯隱（與 token 同組選擇器）：

```html
<img class="mp-logo-light" src="…/logo-full-light.png" alt="群兆資訊">
<img class="mp-logo-dark"  src="…/logo-full-dark.png"  alt="群兆資訊" hidden>
```
```css
@media screen and (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) .mp-logo-light { display: none; }
  :root:not([data-theme="light"]) .mp-logo-dark  { display: block; }
}
:root[data-theme="dark"] .mp-logo-light { display: none; }
:root[data-theme="dark"] .mp-logo-dark  { display: block; }
```
（`hidden` 屬性由 CSS `display` 覆寫控制；釘 light 的頁面直接用單張 light 版即可。）

**forced-colors（Windows 高對比）行為聲明**：token 色全數被系統色覆蓋屬預期。焦點靠 solid outline（會被強制上色、保留繪製）、`.status` 靠 icon 形狀、`.card--accent` 深高對比下左框自動加粗（6px）——皆不依賴顏色單一線索。`box-shadow`（focus 光暈）在 forced-colors 下被剝除屬預期，主辨識不依賴它。

**列印**：一律回 light（`@media print` unlayered token 重設，含手動 `data-theme="dark"` 情境）。

## 列印／PDF 報告文件 `document.css`（opt-in，0.6.3）

給評估報告、架構說明等 A4 列印文件。載入順序：`megapower.css` →（要用語意色摘要卡才加）`tokens-app.css` → `document.css`；`<html data-theme="light">`；用 Edge／Chrome 列印成 PDF。系統網頁（公司與客戶使用）也可在螢幕上用 `.doc-table` 與 `.doc-tag`（同樣的載入順序）：螢幕字級為表格 14px、小標籤 12px，表格外包 `<div class="doc-table-wrap">` 即可在窄螢幕橫向捲動；列印樣式不受影響。檢查結果四值：`✓ 有`、`✕ 缺`（加 `.doc-tag--accent`）、`⊘ 不適用`、`○ 無資料`，一律是 `.doc-tag`、一定帶文字；同一張表不和 `.status` 進度狀態混用（它的 ✓、✕、○ 是已結案、取消、已收到）。給客戶看的畫面與報告照對外標準，檢查結果不用成功／警告／危險色。文件標題寫在頁首右側槽（`.doc-header__meta`），頁尾只有右下頁碼。範例見 design-system repo 的 `examples/document-report*.html`。

| 固定（品牌與整體結構） | 可自由組合（皆為可選修飾 class，可混搭） |
|---|---|
| 企業色：橘 `--color-primary` 與設計系統深淺灰 token（顏色一律取自現有 token，不另創色碼、不寫死色碼） | 色塊：`.doc-summary__item--accent｜soft｜outline｜accent-bar`，另有 `--success｜info｜warning｜danger`（需另引 tokens-app.css）；報價單六色 `--tint-peach｜green｜blue｜cyan｜purple｜gray`（token `--doc-tint-*` 定義於 document.css，色碼只寫在那一處；如四色並排＝peach｜green｜blue｜purple 搭 `.doc-summary`） |
| 頁首：`.doc-header`（左：logo＋公司名＋英文名與標語；右上 `.doc-header__meta` 放文件標題，文字由文件自己寫；`--running` 版右上標題與左側橫條靠下對齊）；每頁重複版 `.doc-header--running` 包在 `.doc-frame` 的 `<thead>` | 表格樣式：`.doc-table` 加 `--dark｜accent｜striped｜labeled` 任意組合；`--labeled`＝報價單式左欄標籤（`th scope="row"` 灰底 `--doc-tint-gray`、粗體、列間細線與小留白縫），可省略 `<thead>` |
| 頁尾：`@page` 只留右下「第 N 頁」（約 7.5pt），不再有左下公司名與中央標題 | 摘要卡：`.doc-summary`（預設 4 欄，`--cols-2｜cols-3`）與其排法 |
| 封面有無：整體結構二選一——無封面時 `.doc-title` 接在頁首下方；有封面時用 `.doc-cover` 自成一頁，或舊式封面 `.doc-cover.doc-cover--old`（左上 logo、垂直橘色粗直條 `.doc-cover__bar`（在標題與副標左側、與兩者等高，標記為 `.doc-cover__main` 內「bar＋一個包標題與副標的 div」）、大標題、灰副標、底部資訊列 `.doc-cover__meta`（灰線水平置中、資訊列與灰線左端對齊）；放在 `.doc-frame` 之外，無頁首、無頁尾與頁碼） | 章節標題：`.doc-heading` 加 `--bar`（橘色短色條）或 `--rule`（底線）；編號寫在 `.doc-heading__no`（「01｜」「一、」或不編號） |
| 橘只做圖形（色條、圓點、框線、底色），文字走深灰  | 其他元件：`.doc-info`、`.doc-tag`、`.doc-list`、`.doc-mark`、`.doc-code`、`.doc-note`、`.doc-license` |
| **授權句規則**：授權句一律是該頁最底下最後一行。有封面→封面最底部置中（`.doc-cover--old` 內最後一個 `.doc-license`）；無封面→最後一頁頁碼之下：最後一段內容包在 `<div class="doc-end">`（具名頁，內容照常放頁首與最後一段），並自行帶入頁尾授權句 `<style>@page doc-end { @bottom-center { content: "\A 授權句"; } }</style>`（開頭 `\A` 讓授權句落在頁碼下一行；@page 文字無法由 document.css 提供） | **對照／流程／說明（皆可自由組合、非必用）**：`.doc-compare`（左 `__side--yes` 綠、右 `__side--no` 橘，標題各帶 ✓、×）；`.doc-flow`（`<ol>` 內 `.doc-flow__step`，每格底色 `--doc-tint-peach` 加 3px 橘上緣、格間 › 連接，格內文字一律深灰；`__no` 序號、`__title`）；`.doc-panel`（淡橘底，標題 `.doc-panel__title` 為橘色短豎線＋深色粗體，如「SPF｜說明」，內可放 `.doc-code` 與 `.doc-note`）；結果表＝`.doc-table--dark` 搭 `.doc-tag.doc-tag--accent`（小標籤）與 `.doc-code`（淺灰底、左橘粗直條） |

**列印文件可選元件（用法說明；素材由文件自帶，不在 CDN／repo，皆非必用、可自由組合）**：封面右上 Logo＋Slogan（橫式圖，`position:absolute; top:0; right:0; width:60mm`，放在 `.doc-cover--old`（需 `position:relative`）內）；封面右下 QR（`position:absolute`，右下角，內容為官網網址）加 CC BY-SA 圖示（與 QR 圖形可見寬度同寬、置中、間距約 1mm，下緣對齊授權句）；右下元件超出內容區時用 `@page doc-cover { margin-right: 6mm; margin-bottom: 6mm }` 加 `.doc-cover--old { width: 178mm; overflow: visible }`；內頁淡色底紋用 `position: fixed` 的圖（`z-index: -1`），封面與封底以白底蓋掉；封底用 `@page back { margin: 0 }` 具名頁，區塊固定 210×296mm、`overflow: hidden`。授權句仍是封面最底部最後一行。

## 元件收編準則（給維護者與 agent 的決策規則）

- **收編條件（兩者皆滿足才收）**：≥2 個下游重複自造，且涉及品牌面（色彩／字體／焦點／狀態語言）。
- **不收編清單（佈局屬專案層，統一成本高於各自維護）**：navbar、app-shell/app-layout、modal、pagination、empty-state、utility spacing class（用 `--space-*` token 排版，不提供 `.mt-2` 類 utility）。
- **候選觀察區（已見自造訊號、未達門檻）**：目前不列候選。原 `.table`、`.toast` 的觀察依據來自 MegaQ、MegaQuotr 兩個下游，兩者已於 2026-12-03 封存退役；現行下游出現成形實作時重新起算。

## 真相位置

需要精確值時讀這些檔（綁定副本）：`styles.css`（入口）、`tokens/tokens.css`（所有 token）、`_ds_bundle.css`（base/typography 與元件 class 實作）。

## 品牌 Logo

群兆 logo 託管於公開 URL，依背景選版（淺底用 light、深底用 dark），勿變形或改色：

- 主標誌（純 M，UI/favicon/小尺寸）：`https://www.megapower.asia/ds/logo/logo-mark-light.png`、`…/logo-mark-dark.png`
- 完整標誌（M+公司名+標語）：`…/ds/logo/logo-full-light.png`、`…/logo-full-dark.png`
- 官網 QR：`…/ds/logo/qr-website-light.png`、`…/qr-website-dark.png`

## 慣用範例

```html
<link rel="stylesheet" href="styles.css">
<section class="section section--soft">
  <div class="section__inner--narrow">
    <h2>標題</h2>
    <p>說明文字。</p>
    <div style="display:flex; gap:var(--space-4); margin-top:var(--space-6)">
      <a href="#" class="btn btn--primary btn--md">主要行動</a>
      <a href="#" class="btn btn--outline btn--md">次要</a>
    </div>
  </div>
</section>
```
