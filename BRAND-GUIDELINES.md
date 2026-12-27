<!-- 由 megaweb/design/MASTER.md 同步，勿手改 -->
# 群兆設計總則

適用於所有群兆產出。先讀這份，再讀 `channels/` 裡這次產出的那一份。數值以 `src/styles/tokens.css` 為準。

## 1. 不變的規則

- **淺色白底：** 群兆風格的產出一律白底，不跟著裝置切換深色。網頁在 `<html>` 加上 `data-theme="light"`（Aiken 2026-12-24）。
- **品牌橘不當文字色：** 橘只用在圖示、線條、直條、底色與邊框，文字一律深灰。白字壓橘底只限 `.btn--primary`、`.btn--outline:hover`、`.skip-link` 這三個元件。
- **只用既有色票：** 能引用 CSS 的用 `var(--…)`；電子報、Office 這類不能引用的，只抄下表的色碼，不自創顏色。
- **系統字型：** PingFang TC、Microsoft JhengHei，不載入網路字型。
- **Logo：** 淺底用 light 版，不變形、不改色、不旋轉、不加陰影、不重繪。
- **版面克制：** 多留白，一個區塊只講一件事，一個畫面只有一個主要按鈕。不用彩色漸層、發光、毛玻璃、裝飾用插圖。

## 2. 顏色

<!-- tokens:start（由 scripts/gen-skill.mjs 產生，勿手改） -->
| 用途 | token | 色碼 | 備註 |
|---|---|---|---|
| 品牌橘：圖示、線條、直條、邊框、主要按鈕底 | `--color-primary` | #F06000 | 白底對比 3.29，不當文字色 |
| 主要按鈕滑過 | `--color-primary-hover` | #D45200 | 同上 |
| 主要文字、連結 | `--color-text` | #1E293B | 白底對比 14.63 |
| 次要文字 | `--color-text-muted` | #64748B | 白底 4.76，柔和底 4.55；不放淡橘底（4.48） |
| 底色 | `--color-bg` | #FFFFFF |  |
| 柔和底色 | `--color-bg-soft` | #F8FAFC |  |
| 淡橘底 | `--color-primary-soft-bg` | #FFF7ED | 上面的字用主要文字色 |
| 邊框與分隔線 | `--color-border` | #E2E8F0 |  |
| 深色區塊底 | `--color-surface-inverse` | #1E293B | 上面放白字 |
| 六種色塊 | `--doc-tint-*` | #FDE9D9、#EBF1DE、#DCE6F1、#DAEEF3、#E4DFEC、#F2F2F2 | 橘、綠、藍、青、紫、灰 |
<!-- tokens:end -->

用色規則：

- 一般文字對比至少 4.5:1；24px 以上，或 18.66px 以上的粗體，至少 3:1。圖示至少 3:1。
- 次要文字色只放在白底或柔和底色；淡橘底與六種色塊上的文字一律用主要文字色。
- 進度狀態用 `.status` 四態（圖示加文字），不用綠色表示完成。
- 檢查結果（有沒有、合不合）不是進度狀態，固定四值，用 `document.css` 的 `.doc-tag`，靠字元加文字區分，不靠顏色：`✓ 有`、`✕ 缺`（只有這個加 `.doc-tag--accent`）、`⊘ 不適用`、`○ 無資料`。一定帶文字，不單放符號；設備與系統的健康狀態用同一組字元，寫成 `✓ 正常`、`✕ 異常`；同一張表不和 `.status` 混用（`.status` 的 ✓、✕、○ 是已結案、取消、已收到）。公司與客戶都會看的畫面與報告照對外標準，檢查結果不用成功、警告、危險色。
- 成功、警告、危險、資訊四色只給內部工具的操作回饋（`tokens-app.css`），不用在對外產出；唯一例外是網站表單的驗證與送出結果，只上框線與淡底，文字仍用主要文字色。
- 六種色塊只當底色，用於報價單、報告與電子報的分類。

## 3. 字級與間距

- 螢幕內文 16px，小字 14px；任何文字不小於 12px。A4 文件內文 10pt，頁尾 7.5pt。
- 主要按鈕（`.btn--primary`）一律 19px 粗體（`--text-btn-primary`），高度至少 44px，手機寬度下文字不換行、不超出畫面（2026-12-27 三語改版交辦）。
- 行高：內文 1.6 到 1.7，標題 1.25 到 1.35。長文每行約 35 到 40 個中文字。
- 字重：螢幕內文 600、標題 700，由設計系統帶入。電子報例外，見該篇。
- 間距用 `--space-2/4/6/8/12`；圓角 4、8、16px；陰影三級，都用 token。

## 4. 圖示、圖片與動效

- 狀態圖示用 ○ ● ✓ ✕ ⊘ ◐ ⏸ 字元，不加圖示字型。
- 優先用實際照片與真實數字，不用看得出是 AI 產生的插圖。圖片要有替代文字。
- 動效只用 0.15 到 0.25 秒的淡入、變色與輕微上浮，並尊重「減少動態效果」設定。

## 5. 公司資訊的寫法

所有產出用同一組寫法，正本是 `src/content/company/*.json`。

| 項目 | 中文 | 英文 |
|---|---|---|
| 名稱 | 群兆資訊有限公司，簡稱群兆資訊 | Megapower Asia LLC，不用 Inc.、MegaPower 或其他全名 |
| 標語 | 企業資訊委外與電腦維護的專家 | IT Services, Solutions & Outsourcing，不用其他寫法 |
| 地址 | 104074 台北市中山區松江路 129 號 7 樓之 3 | 7F-3, No. 129, Songjiang Rd., Zhongshan Dist., Taipei City 104074, Taiwan |
| 電話 | (02)2517-0377 | +886 2 2517 0377 |
| 服務信箱與網站 | service@megapower.asia、www.megapower.asia | 同左 |

公司的 070 專線在 2027 年終止服務，任何地方都不再印出或顯示：名片、簽名檔、文件、範本、網頁與信件都只寫總機和分機（Aiken 2026-12-26）。

郵遞區號 104495 是舊址（松江路 87 號）的，不再使用（2026-12-26 以中華郵政「全國標準郵遞地址服務平臺」查證：129 號為 104074）。

## 6. 各種產出

| 產出 | 讀哪一份 | 套用方式 |
|---|---|---|
| 網站 | `channels/website.md` | 直接用 `src/styles` |
| 到達頁 | `channels/landing.md` | megaweb 內的頁面 |
| 電子報 | `channels/newsletter.md` | 表格排版加 inline 色碼 |
| 簽名檔、系統自動寄出的信 | `channels/mail.md` | 簽名檔純文字；系統信用表格排版加 inline 色碼 |
| 報告與 PDF | `channels/document.md` | `megapower.css` 加 `document.css` |
| 內部頁面、儀表板、claude.ai 頁面 | `channels/internal-page.md` | 引用 CDN，或內嵌 token |
| 報價單、合約 | `channels/office.md` | 沿用現有範本 |
| Word、Excel 範本與簡報 | `channels/office.md` | 照該篇的字級、頁首與佈景主題色 |
| 名片、DM、印刷品 | `channels/print.md` | 色票與 logo，另有出血與最小字級 |
| 廣告圖、社群圖、網站圖示 | `channels/image.md` | 色票與 logo |

完成後照 `CHECKLIST.md` 檢查。
