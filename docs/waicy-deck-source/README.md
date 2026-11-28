# CareBridge WAICY 簡報原始檔

這是 CareBridge WAICY 2026 英文簡報的公開可編輯版本，保留 39 張投影片、Lesson Plan 版型與合成案例的展示素材。可搭配 [公開 PDF](../LLM_High_CareBridge.pdf) 檢查頁面與內容。

| 位置 | 內容 |
| --- | --- |
| [project/deck.json](project/deck.json) | 頁序、章節與字型設定 |
| [project/deck.css](project/deck.css) | 共用主題樣式 |
| [project/slides/](project/slides/) | 39 張投影片的 HTML，可按頁編輯 |
| [assets/](assets/) | 站點 QR code、角色比較、英文手機版、回覆及家屬交接的截圖 |

依 `project/deck.json` 的 `order` 組裝各頁，並套用 `project/deck.css`。圖片路徑相對於各頁 HTML，搬移到其他工具時請一併帶入 `assets/`。簡報使用 Fredoka 與 Andika。原簡報的圖示標籤 `<x-icon>` 由簡報工具渲染，移植到一般 HTML 時可依需要提供圖示。

團隊頁使用 Student A–E 代稱，只保留工作分工。截圖中的照護情境為虛構案例。內容來源、各頁用途與驗證證據見 [簡報交接](../waicy-deck-handoff.md)。
