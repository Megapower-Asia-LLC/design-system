<!-- 由 megaweb/design/MAINTENANCE.md 同步，勿手改 -->
# 群兆設計系統維護 SOP

> 這份給「**維護品牌**」的人。正本在 megaweb 的 `design/MAINTENANCE.md`，design-system repo 的同名檔是同步副本，勿手改。只想「用品牌」看 design-system 的 README；想懂元件慣例看 `CONVENTIONS.md`；視覺原則看 `BRAND-GUIDELINES.md`（正本 `design/MASTER.md`）。
> 適用範圍：公司專案與對外產出必須使用本系統；Aiken 個人專案改用 veva-design。

## 1. 系統怎麼運作（先讀這個）

**單一權威來源（SoT）**：`megaweb` repo。數值與元件在 `src/styles/*.css`，原則、各種產出的差異、檢查清單與規則庫在 `design/`（檔案分工見 `design/README.md`）。所有東西都從它衍生，四條管道服務不同用途：

| 管道 | 形式 | 給誰用 |
|---|---|---|
| CDN CSS | `https://www.megapower.asia/ds/megapower.css` | 純靜態頁、HTML 模板（一行 `<link>`） |
| npm 套件 | `@megapower/design-tokens`（本 repo，git 依賴） | React / Tailwind 等會 build 的前端 |
| Claude Design | 「群兆視覺設計系統」專案 | 用 AI 生成 UI 時 |
| skill | `megapower-design`（由 `gen-skill.mjs` 產生） | 三台電腦的 agent 與 claude.ai |

品牌資產（logo / QR）：`https://www.megapower.asia/ds/logo/`（規範見 [BRAND-ASSETS](ds-bundle/BRAND-ASSETS.md)）

**鐵則：改品牌只改 SoT，其他專案「引用」不「複製」。各專案自己寫死顏色＝必然走鐘。**

## 2. 改品牌色（或任何 token）— 核心流程

### Step 1 — 改來源
編輯 `megaweb/src/styles/tokens.css`（例如換 `--color-primary`）。
> 同源檔：`base.css`（reset/typography）、`components.css`（`.btn`/`.section`/`.card`）。改元件樣式才需動這兩個。

### Step 2 — 一鍵重產 + 同步 + 驗證（在 `megaweb/` 根目錄）
```bash
node scripts/sync-ds.mjs
```
一個指令完成：重產發布物（`gen-ds.mjs`：ds-bundle、`public/ds/megapower.css` 含 content sha256 指紋、旁路 hash 檔 `megapower.<hash12>.css`——累積保留勿刪、不同步）→ megaweb 模式守門（紅燈即停）→ 同步 design-system 四樣（megapower.css / ds-bundle / CONVENTIONS.md / check-brand 副本）→ design-system 端 `tokens.js` 重生成 + 全套驗證 → 印變更摘要與下一步 git 指令。冪等；**刻意不做 git 操作**（commit/push 是人的煞車點）。design-system 路徑預設取 megaweb 的同層目錄 `../design-system`，可用 `DS_REPO=…` 覆寫。
> 只想單跑：`npm run gen:ds`（重產）、`npm run check:brand`（守門）。tokens-app.css 為 opt-in 語意色，刻意不串進門面。

### Step 3 — 部署 megaweb（會過品牌 gate）
```bash
git add src/styles public/ds ds-bundle
git commit -m "chore(brand): 更新品牌 token"
git push        # Cloudflare Pages 自動部署
```
→ **部署必經品牌 gate**：Pages build command 是 `npm run build`，其中前置 `check-brand.mjs`——衍生檔不一致、WCAG 不達標、走鐘色、ds-bundle 損毀都會讓 build 失敗、**不更新 CDN**（PR/push 另有 GitHub Actions `brand-check` 先行提示）。gate 綠、部署完成後，純靜態頁 / 任何 link CDN 的即生效。

### Step 4 — design-system 發版（檔案同步已由 Step 2 的 sync-ds 完成）
`cd ../design-system`（home 工作正本在 `~/projects/_Megapower/` 下）。檔案（megapower.css / ds-bundle / CONVENTIONS.md / check-brand 副本 / `tokens.js`）已由 sync-ds 同步、重生成並全套驗證；`tokens.js` 為生成物勿手改，語意色刻意不進 `tokens.js`（opt-in、CSS-only）。`package.json` 的 `exports` 為一次性設定，新增子路徑時才動。手動單跑驗證：`node scripts/check-brand.mjs && node scripts/build-tokens.mjs --check`。

**接著發版（semver，勿跳過）**——下游靠 tag 釘版與回滾。⚠ main 強制 PR：**一律在分支上操作**（在 main 直接照打會被 ruleset 拒 push、留下待清理的本地 commit/tag）；`npm version` 用 `--no-git-tag-version`、tag 手動打並**單獨推**（lightweight tag 不會被 `--follow-tags` 帶上）：
```bash
git checkout -b chore/sync-brand && git add -A && git commit -m "chore(brand): sync tokens"
npm version patch --no-git-tag-version   # token 微調 patch；改色/新元件/視覺變更 minor
git add package.json && git commit -m "chore(release): v$(node -p "require('./package.json').version")"
V=v$(node -p "require('./package.json').version") && git tag "$V"
git push -u origin HEAD && git push origin "$V"
gh pr create --fill && gh pr merge --admin --merge --delete-branch   # CI（check job）須綠
# 發 Release 前先確認 CDN 已上線同一指紋（Pages 部署非同步，別搶跑）：
HASH=$(sed -n '1s/.*content sha256:\([0-9a-f]*\).*/\1/p' megapower.css)
curl -s https://www.megapower.asia/ds/megapower.css | head -1 | grep -q "$HASH" && echo "CDN 已同步 ✓" || echo "⚠ CDN 尚未同步，等 Pages 部署完成再發 Release"
gh release create "$V" --generate-notes --notes "CDN 內容指紋：content sha256:${HASH}（對應 www.megapower.asia/ds/megapower.css 檔頭與旁路檔 megapower.${HASH}.css）"
```
→ 各 node 前端跑 `npm update @megapower/design-tokens` + 重 build → 跟上；緊急回滾＝下游把依賴改成 `#semver:0.x.y` 釘舊版。
⚠ **0.x 的 caret 只涵蓋 patch**（`^0.2` = ≥0.2.0 <0.3.0）：發 **minor**（如 v0.3.0）後 npm 下游的 `#semver:^0.3` **不會自動升**——發 minor 時要順手把各 npm 下游 range 升成 `^0.3`（bun 下游本來就是手動改 tag）。這是 semver 對 0.x 的刻意語意（0.x minor 視同可能 breaking），不是 bug。

**下游 npm 消費專案治理範本（一次性設定，寫進各專案）**：
- npm 專案依賴字串用 semver range：`"@megapower/design-tokens": "github:Megapower-Asia-LLC/design-system#semver:^0.3"`（`npm update` 只升相容版，不再直接吃 main HEAD）
- **bun 專案不支援 `#semver:` 協定**（實測 404）——改嚴格 tag 釘版 `github:Megapower-Asia-LLC/design-system#v0.3.0`，升級時手動改 tag
- **lockfile 必須 commit**、CI/部署一律 `npm ci`（bun 用 `bun install --frozen-lockfile`），否則釘版治理破功
- 現況：目前沒有 npm／bun 下游（2026-12-03 查證）。⚠ 日後有 npm／bun 下游時，發 minor 要把本清單、README 安裝示例、全域 ~/.claude/CLAUDE.md 快速指引三處版本字串一併更新

### Step 5 — inline 專案半自動跟上
inline 專案與報價單模板（PDF/DOCX 無法引用外部），用批次替換（`sd`）：
```bash
fd -e html -e css -e py . <專案目錄> -E .venv -x sd '#F06000' '#新色'
```
改完各自 commit + push（commit email 見 §5）。

### Step 6 — skill（每次改規範或 token 都要做）
```bash
npm run gen:skill                      # 重產 design/skill/megapower-design
npm run check:design                   # 副本一致、網站沒有新增違規
node scripts/install-skill.mjs         # 合併後在 home、PC、Mac 各跑一次；會先備份
node scripts/install-skill.mjs --check # 核對這台是不是最新版
```
claude.ai 的 `megapower-design` 用同一份 `SKILL.md` 更新，內文的「規範版本」要和 megaweb 相同。`megapower-newsletter` 只留流程與元件，配色跟著 `design/channels/newsletter.md` 改。

### Step 7 — Claude Design（選用）
要讓 AI 生成的設計也用新色，重新上傳 `ds-bundle`（`/design-sync` 或 DesignSync 工具，專案 `f9256f87-2fed-42dc-98be-166f8606f34d`）。

## 3. 加新品牌資產（logo / 圖）
1. 放進 `megaweb/public/ds/logo/`（公開 URL）+ `ds-bundle/logo/`
2. 更新 `ds-bundle/BRAND-ASSETS.md` 規範
3. 在 `tokens.js` 的 `logo` 物件加 URL
4. push megaweb + 同步 design-system repo（Step 4）

## 4. 已納管專案

| 專案 | 接入方式 | repo（分支） |
|---|---|---|
| megaweb | 來源本身 | `Megapower-Asia-LLC/megaweb` (master) |
| servicejdc-fixreq | 引用官網 CDN（Aiken 2026-06-26 拍板：megapower.asia 為自家官網、token 走 fragment 已保證安全，自託管理由弱化） | `Megapower-Asia-LLC/servicejdc-fixreq` |
| PrismSGA | 預計 vendoring 到它的 `static/vendor/megapower/`（尚未完成；Aiken 2026-12-26 指示使用群兆規範） | PrismSGA |

> **§7 vendoring 適用對象**：真正不能連外者——PDF/DOCX/XLSX（離線文件）；程式專案中只有 PrismSGA 預計以 vendoring 接入（尚未完成）。servicejdc 雖含敏感 token 但因 megapower.asia 屬自家網域、改採引用官網，非 vendoring 消費者。
>
> **移出下游**：linedb 自 2026-12-03 起歸為個人專案，應改用 veva-design；其程式尚未遷移。PrismSGA 曾於同日一併移出，2026-12-26 起依 Aiken 指示改回使用群兆規範。
>
> **已退役**：MegaQ 與 MegaQuotr（原 quotr-py）已於 2026-12-03 封存退役（Forgejo `aiken/MegaQ`、`aiken/MegaQuotr`，唯讀），不再是下游；原列於此的兩者語意色待收編事項隨之取消。AidRadar 已改用 veva-design，不再是本系統的下游（2026-12-03 查證）。

## 5. 重要約定
- **誠信**：品牌主色 `#F06000` 是官方 logo 色（2026-05 拍板）。不是 Tailwind 的 `#F97316`。
- **字體**：system font stack，不要加回 web font（PSI 效能）。
- **PSI 敏感頁面不 link 外部 CSS**：外部 request 會傷 PSI 分數（例如以 PSI 評分為產品的網站），這類頁面維持 inline。
- **GitHub push**：commit email 用 `191950007+aiken884@users.noreply.github.com`（帳號開了 email privacy，用真實 email 會被拒 push）。
- **一律淺色**：群兆產出固定 `data-theme="light"`（Aiken 2026-12-24）。CDN 版的 CSS 沒有釘 light 時會跟著裝置變深色，所以每個引用的頁面都要自己加。
- **`tokens.js` 是生成物**：由 `build-tokens.mjs` 從 `tokens.css` 產生，不手改。
- **狀態語言**：狀態進度（處理中/已結案/取消）一律用 `.status` + `--color-status-*`（橘+灰+icon）；品牌橘對白 3.29:1（小字 fail AA），橘只進 icon，文字走深灰。
- **語意色 opt-in**：success/warning/danger 在獨立 `tokens-app.css`（muted 版），只給內部工具功能回饋，**不進品牌門面 megapower.css**，不進 `tokens.js`。

## 6. 檔案地圖
- **來源**：`megaweb/src/styles/{tokens,base,components,global,tokens-app}.css`（`tokens-app.css` = opt-in 語意色，獨立不串入門面）
- **產生/守門/同步**：`megaweb/scripts/gen-ds.mjs`（產發布物+指紋+旁路檔）、`megaweb/scripts/check-brand.mjs`（品牌 gate；Pages build 與 GitHub Actions 皆跑；本 repo `scripts/check-brand.mjs` 為同步副本）、`megaweb/scripts/sync-ds.mjs`（一鍵重產+同步+驗證，Step 2）、本 repo `scripts/build-tokens.mjs`（tokens.js 生成器）
- **發布**：`megaweb/public/ds/megapower.css`（含指紋 header）+ `megapower.<hash12>.css`（旁路）+ `/logo/`
- **套件**：本 repo（`tokens.js` / `index.js` / `package.json` / `megapower.css` / `ds-bundle/` / `scripts/vendor-brand.mjs`）
- **規範與 skill**：`megaweb/design/`（總則、各產出差異、檢查清單、規則庫、決策紀錄、本檔）、`scripts/gen-skill.mjs`、`install-skill.mjs`、`design-check.mjs`、`ux-rules.mjs`
- **文件**：`CONVENTIONS.md`（給 design agent）、`ds-bundle/BRAND-ASSETS.md`（logo 規範）、`README.md`（使用指南）
- **下游檢查**：`ds-guard.mjs` 正本在 `megaweb/scripts/`，design-system 的是同步副本

## 7. 自託管 Vendoring SOP（隱私頁 / 嚴格 CSP / 離線專案）

含敏感資料（如客戶追蹤頁 URL 帶 token）、需 CSP `self-only`、或不能連外的專案，**不引用** CDN，改「釘版 vendoring」——複製整份 megapower.css + logo 進自家 `public/assets/`，但受控：有版本戳、可一鍵更新、不走鐘。比舊 `sd` 只替換色碼安全（`sd` 會丟別名、留被廢字體）。

> **為何不算違反「勿複製」**：鐵則目的是**防走鐘**。vendoring 複製的是「整檔 + 版本鎖 + 一鍵更新」，比手寫 inline 更不走鐘。隱私自託管是「治理偏好讓位於個資保護」，做法是技術自託管 + 標註來源版本，非無視。

### 一次性接入
```bash
cd <消費專案>
npm install github:Megapower-Asia-LLC/design-system
cp <design-system>/scripts/vendor-brand.mjs scripts/   # 官方範本，依需要調 LOGOS 清單
node scripts/vendor-brand.mjs                            # 產 public/assets/megapower.css + logos/ + vendor.lock.json
git add public/assets vendor.lock.json scripts/vendor-brand.mjs && git commit -m "chore: vendor 群兆設計系統"
```
PrismSGA 的目的地是 `static/vendor/megapower/`，除了 `megapower.css` 還需要 `document.css`（尚未接入）。

頁面以相對路徑引用 `/assets/megapower.css`、`/assets/logos/...`，CSP 維持 `self-only`。

### 品牌更新後同步
```bash
npm update @megapower/design-tokens && node scripts/vendor-brand.mjs   # 重新釘版
git commit -am "chore(brand): re-vendor 設計系統"
```

### 飄移檢查（Phase 2：第二個 vendored 專案、或首次改色後才接 CI）
```bash
node scripts/vendor-brand.mjs --check   # vendored 副本與套件不一致則 exit 1
```

注意：`@megapower/design-tokens` 是 git 依賴、會卡在某 commit，更新務必 `npm update` 才跟得上最新 push。

## 8. 規範怎麼演進

1. **收教訓**：交件、Aiken 修正或檢查腳本漏抓後，把教訓寫回 `design/`，不寫在 skill 副本或各專案。寫到哪一份，見 skill 的「自我進化」一節。
2. **分級**：只影響一種產出的寫 `channels/`；影響兩種以上的寫 `MASTER.md`；能用腳本檢查的做進 `design-check.mjs` 或 `check-brand.mjs`。
3. **改寫，不堆疊**：和舊規則重疊就改寫舊規則，過期的刪掉；推翻舊決定時在 `DECISIONS.md` 記一筆。
4. **既有違規只准變少**：`design/site-baseline.json` 記錄網站現有的違規。修掉後跑 `node scripts/design-check.mjs --site --write-baseline` 更新；新增違規會讓 `check:design` 失敗。
5. **外部參考**：看到新的設計 repo 或規則庫時，只挑適合群兆的條目，改寫後放進 `rules/ux-rules.csv` 並在 `NOTICE.md` 註明來源與授權，不整套安裝。
6. **要 Aiken 同意的事**：改品牌色、字型、logo、「不變的規則」，以及推送 `master`（等於正式上線）。
