# LINE 整合安全與唯讀邊界備忘（2026-12）

本文件彙整 2026-12 四路線 LINE 整合評估結果，說明 `SanHsien/line-desktop-mcp` 在整體生態中的唯讀邊界，以及與官方 Messaging API 方案（如 `SanHsien/gpt-ai-assistant`）的防線分工。

---

## 1. 本專案定位與四路線分工

| 路線 | 對應專案／做法 | 本專案界線 |
| --- | --- | --- |
| **桌面唯讀橋接（本專案）** | `SanHsien/line-desktop-mcp` | 僅提供既有聊天室之唯讀文字／圖片脈絡整理，**絕不自動外發訊息或靜默送出未授權內容** |
| **官方 Messaging API Webhook** | `SanHsien/gpt-ai-assistant` | 實查已內建 `X-Line-Signature` 常數時間驗簽（`validate-line-signature.js`／`timingSafeEqual`）、`webhookEventId` 重送去重（`repositories/webhook-events.js`）與 `replyToken` 流程 |
| **本機加密保存** | `SanHsien/line-vault` | 離線保存防過期媒體與 FTS5 搜尋；本機唯讀仍不等於資料不出境 |
| **NAT 後主機長輪詢等待層** | 社群 SSH `520s` 等待腳本思路 | 若採此模式，主機 `authorized_keys` 必設 `restrict,command="..."` 強制命令與獨立異質告警通道 |

---

## 2. 使用桌面截圖／OCR 橋接之必守防線

1. **截圖前後強制隱私檢查**：凡透過視窗擷取或 OCR 整理 LINE 脈絡前，應先檢視視窗標題與目標聊天室白名單；OCR 文本送往雲端模型前必經 `agent-safety-checks/tools/screen_privacy.py` 檢核，命中機密憑證、身分證字號或卡號即丟棄整張圖（`drop_image`）。
2. **本機唯讀不等於不出境**：即使僅以唯讀方式讀取聊天室，只要把內容送進雲端模型上下文即構成外送，不得未經確認就整理他人私密群組或醫療／帳務附件。
3. **數值與欄位不亂猜防呆**：對 LINE 內傳送的圖片或片段訊息做結構化擷取時，遇模糊字跡或缺少欄位一律標註「無法確認」，禁止靜默推猜補值。
