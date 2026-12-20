# 花卉電商 × Issue 驅動的 AI 開發流程

為花卉電商網站建立一套「開 Issue → AI 實作 → 測試與審查 → 人工合併」的開發流程，並用它實際交付功能。

**我做的事**

- 建立 4 個 SubAgent、`/work-issue` skill 與 Loop 規則，讓 AI 依 Issue 開發，並限制它能做的事
- 用這套流程完成結帳優惠碼、訂單篩選與分頁
- 用 SubAgent 審查原有程式碼，修正 5 個問題並補上回歸測試
- 每個 PR 都由我確認後才合併

程式碼與文件由 [Claude Code](https://claude.com/claude-code) 協助實作。

**技術**：Node.js、Express、SQLite、EJS、Tailwind CSS、Vitest、Playwright、GitHub Actions、Claude Code

## 開發流程

```mermaid
flowchart LR
  A["開 Issue<br/>標上 ready"] --> B["AI 開分支實作<br/>並補測試"]
  B --> C["test-runner<br/>跑測試"]
  C -- 失敗 --> B
  C -- 通過 --> D["開 PR<br/>兩個 reviewer 審查"]
  D -- 嚴重問題 --> B
  D --> E["標成 in-review<br/>人工確認後合併"]
```

Issue 用標籤記錄進度：`ready` → `in-progress` → `in-review`。規格有矛盾、同一個測試修 3 次還是失敗，或需要新的金鑰或套件時，AI 會改標 `needs-human` 並停下來。

### 4 個 SubAgent

定義在 [`.claude/agents/`](./.claude/agents)，每個都有固定的回報格式。

| SubAgent | 負責什麼 | 限制 |
|------|------|------|
| `code-reviewer` | 檢查商業邏輯、邊界值、測試漏洞 | 只讀，不改檔案 |
| `security-reviewer` | 檢查越權存取、付款驗證、輸入驗證 | 只讀，不改檔案 |
| `test-runner` | 跑測試，分析失敗原因 | 可執行指令，不改程式碼 |
| `e2e-tester` | 用 Playwright MCP 操作瀏覽器，驗證結帳與綠界測試環境付款 | 會寫入開發資料庫，有明確要求才執行 |

### `/work-issue <編號>`

[`work-issue` skill](./.claude/skills/work-issue/SKILL.md) 一次處理一個 Issue：確認標籤與作者 → 開分支 → 實作並補測試 → 派 `test-runner` → 更新文件與 `openapi.json` → 開 PR → 派兩個 reviewer → 標成 `in-review` 後停下。

### Loop

執行 `/loop` 後，每輪依 [`.claude/loop.md`](./.claude/loop.md) 做一件事：

1. 有處理到一半的 Issue：代表上一輪異常中斷，改標 `needs-human`
2. 有等待合併的 PR：檢查 CI，失敗就修正後再推；通過就等人工合併，不領新的 Issue
3. 有 `ready` 的 Issue：取最早建立的一個，執行 `/work-issue`

每輪的動作與 CI 狀態會留言在 Issue 上，例如 [Issue #3](https://github.com/viccjiang/AI_advanced_SubAgent/issues/3)。修正超過 3 輪就交給人處理。

### 給 AI 的限制

- 不合併 PR、不推到 `main`，寫在 skill 與 Loop 規則裡
- 不改驗收測試：[`settings.json`](./.claude/settings.json) 擋下編輯，reviewer 再檢查一次 diff
- 只處理我自己開的 Issue，避免陌生人透過公開的 Issue 指揮 AI

## 交付的內容

| PR | 內容 | 怎麼完成 |
|------|------|------|
| [#2 結帳優惠碼](https://github.com/viccjiang/AI_advanced_SubAgent/pull/2) | 滿額折抵與打折兩種優惠碼；無效、失效、未達門檻會回不同錯誤，而且不會建立訂單或扣庫存 | 第一個 Issue，做完後把流程整理成 `/work-issue` |
| [#4 我的訂單篩選與分頁](https://github.com/viccjiang/AI_advanced_SubAgent/pull/4) | `GET /api/orders` 可依狀態篩選與分頁，前台改成「載入更多訂單」 | Loop 領取 Issue 後完成 |
| [#6 開發流程文件](https://github.com/viccjiang/AI_advanced_SubAgent/pull/6) | 把 Issue 流程、Loop 規則與邊界寫進[開發文件](./docs/DEVELOPMENT.md#issue-驅動開發與-loop) | Loop 領取 Issue 後完成 |

開始做功能之前，先讓 SubAgent 審查過原有程式碼。當時測試沒有任何失敗，但仍找出 5 個問題，例如會員可以看到別人的訂單、付款查詢缺少簽章時仍被當成已付款。修正後都補上了回歸測試，過程記錄在[審查報告](./docs/ai-review.md)。

## 測試

[GitHub Actions](./.github/workflows/test.yml) 在每次 push 與 PR 時執行前兩項：

| 指令 | 內容 | CI |
|------|------|------|
| `npm run test:unit` | 單元與 API 測試，113 項 | ✓ |
| `npm run test:integration` | 結帳、庫存、交易回滾、綠界查詢（模擬回應），18 項 | ✓ |
| `npm run test:acceptance` | 依 Issue 規格驗收功能 | |
| `npm run test:e2e` | 瀏覽器實際走完綠界測試環境付款，需先啟動網站 | |

「取消訂單」功能還沒做，所以 `test:acceptance` 目前會有 3 項失敗，都在 `cancel-order`。

## 本機執行

需要 Node.js 22 以上（CI 使用 24）。

```bash
git clone https://github.com/viccjiang/AI_advanced_SubAgent.git
cd AI_advanced_SubAgent
npm install
cp .env.example .env   # 把 JWT_SECRET 換成自己的值
npm start              # http://localhost:3001
```

第一次啟動會自動建立 SQLite 資料庫、範例商品，以及 `.env` 裡設定的管理員帳號。

## 文件

- [專案文件總覽](./docs/README.md)：電商功能、指令與文件索引
- [架構](./docs/ARCHITECTURE.md)、[功能規格](./docs/FEATURES.md)、[開發規範](./docs/DEVELOPMENT.md)、[測試](./docs/TESTING.md)

## 專案起點

商品、購物車、結帳、後台等電商基礎功能，以及驗收測試，沿用 [starter 專案](https://github.com/Wcc723/2026-ai-adv-course-hw4-starter)。上面列出的開發流程、新功能與修正是在這個基礎上加入的。
