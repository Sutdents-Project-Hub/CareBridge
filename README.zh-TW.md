# CareBridge

CareBridge 是提供繁體中文、英文與印尼文的失智照護日常溝通助理，依使用者角色調整建議，協助照護者找到尊重長者的說法，並讓家屬整理事實交接。

[English](README.md) · [試用線上展示](https://carebridge-neon.vercel.app) · [WAICY 簡報（PDF）](docs/LLM_High_CareBridge.pdf) · [可編輯簡報原始檔與素材](docs/waicy-deck-source/)

## 專案概覽

選擇照護者角色、回覆語言與內容詳略，描述情境後即可查看溝通建議、可嘗試的句子，以及需要補充的問題或尋求真人協助的提醒。家屬摘要工具會把使用者輸入的事實整理成英文或繁體中文草稿，複製前須先檢視確認。

CareBridge 僅提供日常溝通建議，不是醫療、診斷、用藥或緊急服務。請勿輸入真實姓名或敏感照護細節；公開展示請使用虛構案例。

## 試用展示

- [開啟線上展示](https://carebridge-neon.vercel.app)，選擇角色與語言。
- [比較各角色的已保存回覆](https://carebridge-neon.vercel.app/compare)。這些是擷取保存的範例；按下「Try this role」會開啟可編輯草稿，按「Send」才會送出新的模型請求。
- 使用虛構資訊試填家屬摘要，確認草稿後再複製或匯出。

2026 年 11 月 27 日曾以匿名瀏覽器檢查公開展示，包含一段十輪虛構對話。這是由代理操作的展示紀錄，不代表實地研究或可靠度研究。詳見[證據登記表第 O 節](docs/evidence-log.md)。

![CareBridge 比較三種照護角色對同一個虛構情境的建議](docs/waicy-deck-source/assets/shot-roles.png)

## 核心功能

- 三種不同角色：新手照護者、資深照護者與家屬。
- 繁體中文、英文、印尼文對話，可選簡短或詳細回覆，並提供情境快捷入口。
- 釐清問題、尊重式溝通句型；遇到緊急情況或超出助理能力時，提醒聯絡適當專業人員或當地緊急服務。
- 在瀏覽器產生家屬摘要，分列事件、觀察、已採取行動、結果與待確認事項。摘要保留使用者輸入的內容，缺少的資訊會標示待確認。
- 使用者可自行匯出 JSON 或易讀 HTML 對話紀錄。
- 角色比較頁面展示已保存的模型回覆，並可用相同案例設定開啟互動草稿。

## 運作方式

Next.js 網站會從伺服器端路由將產生回覆所需的對話內容傳送至 OpenAI Responses API。API 金鑰只放在伺服器環境，請求使用 `store: false`；供應商仍會依其服務政策接收對話內容。聊天紀錄只存在瀏覽器工作階段，重新載入後會清除；CareBridge 沒有登入或照護紀錄資料庫。家屬摘要依照使用者填寫的欄位在瀏覽器產生，不會自動傳送或分享，且不需要模型連線即可使用。

角色設定會影響回覆方式，不會驗證身分或授予權限。模型回覆可能有誤；英文與印尼文內容尚未經母語者審查。此工具不能取代專業照護。詳見[隱私與安全](docs/security-and-privacy.md)及[系統架構](docs/architecture.md)。

## 快速開始

需求：Node.js 24、pnpm 10.33.0。在專案根目錄執行：

```bash
cd web
pnpm install --frozen-lockfile
pnpm dev --hostname 127.0.0.1 --port 3206
```

開啟 [http://127.0.0.1:3206](http://127.0.0.1:3206) 或[角色比較頁](http://127.0.0.1:3206/compare)。如需即時模型回覆，將 [`web/.env.example`](web/.env.example) 複製為 `web/.env.local`，在該伺服器端檔案設定 `OPENAI_API_KEY` 與 `OPENAI_MODEL`，然後重新啟動。`OPENAI_REASONING_EFFORT` 為選填。請勿將真實金鑰放入版控或客戶端設定。

以下檢查指令請在 `web/` 目錄執行：

```bash
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

## 驗證與限制

本機自動測試涵蓋請求驗證、模擬供應商回覆、固定安全提醒、逾時、速率限制與摘要欄位。已記錄的瀏覽器及即時模型檢查均使用虛構案例。這些檢查不能證明臨床安全、模型在廣泛情境下的可靠性、真實照護者成效或母語品質。臨床與印尼語母語審查、實體裝置測試及實地驗證仍待完成。目前公開 Vercel 專案使用 Node.js 26.x；本機開發基準為 Node.js 24.x。日期與細節請見[證據登記表](docs/evidence-log.md)及[部署說明](docs/deployment.md)。

## 文件索引

- [需求規格](docs/requirements.md) · [使用流程](docs/ux-flows.md) · [專案概覽](docs/project-overview.md)
- [系統架構](docs/architecture.md) · [OpenAI 整合](docs/integrations.md) · [資料與儲存](docs/data-and-storage.md) · [隱私與安全](docs/security-and-privacy.md)
- [評估計畫](docs/evaluation-plan.md) · [虛構評估案例](docs/evaluation-cases.md) · [迭代紀錄](docs/waicy-iteration-record.md) · [證據登記表](docs/evidence-log.md)
- [部署說明](docs/deployment.md) · [Web 元件指南](web/README.md)
- WAICY 資料：[公開專案報告](docs/LLM_High_CareBridge.pdf) · [英文報告編輯稿](docs/waicy-submission-draft.md) · [歷史報告草稿](docs/source/waicy-submission/LLM_High_CareBridge_DRAFT.pdf) · [簡報交接資料](docs/waicy-deck-handoff.md) · [展示指南](docs/competition.md) · [英文展示證據](docs/source/waicy-submission/english-evidence-2026-11-23/CareBridge-WAICY-English-Visual-Evidence.pdf) · [代理操作的英文逐字稿](docs/source/waicy-submission/english-evidence-2026-11-23/final-english-conversation.md) · [逐字稿原始 JSON](docs/source/waicy-submission/english-evidence-2026-11-23/final-english-conversation.json) · [照護參考來源](docs/knowledge-sources.md) · [研究紀錄](docs/waicy-research-notes.md) · [評分規準對照](docs/waicy-rubric-map.md) · [交件清單](docs/waicy-submission-todo.md)
