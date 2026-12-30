# 維護決策

## 2026-09-12：建立 Windows-first 維護型 fork

**決定**：fork `bensonmaxai/line-desktop-mcp`，保留 MIT License 與完整歷史。本線預設分支用 `main`。本線聚焦繁中文件、Windows 開發 gate、Windows CI，以及逐筆審查的上游追蹤。

**理由**：`line-desktop-mcp` 為結合 Codex 與 LINE Desktop 本機 MCP 整合工具，支援讀取聊天室、搜尋訊息、管理草稿與匯出對話。本 fork 補足 Windows 11 原生開發／驗收骨架、繁體中文維護入口，以及可審計的上游追蹤機制。

**限制**：

- 不把 fork 包裝成原創專案，不移除原作者 Geoffrey Wang、bensonmaxai 與官方連結。
- 維護 gate 不預設安裝重型套件。
- 上游更新必須逐筆審查。

## 2026-09-12：依賴新鮮度追蹤

**決定**：`tools/check_dependency_freshness.py` 納管 `requirements-dev.txt` 與 `requirements.txt`。

**理由**：本 repo 的產品依賴（`cryptography`, `Pillow`）與維護依賴（`pytest`, `ruff`）清單簡潔，納入每月新鮮度檢查以確保相容性。

## 2026-09-12：上游檢查涵蓋 Commit、PR 與 Issue 三面向

**決定**：`check_upstream_updates.py` 以 `--state all` 收集上游 PR 與 Issue，並追蹤 Commit SHA。`--strict` 下 `gh` 查詢失敗時 fail closed（exit 1，與有新變更同為紅燈）。

**理由**：未合併即關閉的 PR 與待處理的 Issue 同樣可能揭露重要缺陷或需求。排程報告必須確保「未檢查」與「沒有新變更」截然分明。

## 2026-09-12：日常直接推 main

**決定**：日常維護修改在本機跑 `tools\dev_check.ps1` 後直接推 `origin/main`。Dependabot 與外部貢獻仍走 PR，合併前讀 diff。

**理由**：對齊 SanHsien 體系其他維護 fork 的治理規範。

## 2026-09-12：上游分支、PR 與 Issue 首次盤點結論

**決定**：
1. **上游分支**：僅 `upstream/main` 一個分支，刪除 origin 過期分支 `codex/windows-line-extensions`。
2. **上游 PR（共 0 筆）**：當前無 PR，水位設為 `0`。
3. **上游 Issue（共 1 筆）**：
   - `#1` OPEN：SOURCE_TOO_LARGE: 256MB hard cap on whole .edb file blocks all local-history reads for large accounts。確認為 `line_encrypted_snapshot.py` 之 256MB 靜態限制，納入已知限制與後續優化清單。
4. **水位鎖定**：`tools/upstream_baseline.json` 鎖定 Commit `b66fad4ac837240e8fc5ac3225bd04188dc7812c`、PR 水位 `0`、Issue 水位 `1`。

**理由**：
- 確立乾淨的審查基準線，增量檢查未來僅需處理大於 `#1` 的新項目或 `b66fad4` 之後的新 Commit。

## 2026-09-12：Python 3.14+ 深度巢狀 JSON 堆疊安全與 Fail-Closed 防禦硬化

**決定**：
在 `src/extensions/python/line_scoped_core.py` 的 `object_metadata()` 函式中引入非遞迴的迭代式深度檢查 `_within_depth(obj, max_depth=100)`。

**理由**：
- Python 3.14 重新設計了內部堆疊與 C 呼叫架構，標準庫 `json.loads()` 在解析達 4000 層之深度巢狀結構時不再必然觸發 Python 原生的 `RecursionError`，而會解析成功並耗用可觀記憶體。
- 原代碼僅依賴 `json.loads` 拋出 `RecursionError` 來觸發 fail-closed（回傳 `None`），導致在 Python 3.14 環境下 `test_scoped_read_keeps_valid_row_beside_deep_malformed_metadata` 等 5 項單元測試因物件被當作正常字典解析而斷言失敗。
- 引入明確的深度檢查後，任何超過 100 層之畸形或攻擊性資料結構一律在常數堆疊內被判定為不合法並安全降級回傳 `None`，徹底確保跨 Python 3.10 至 3.14 各版本的極致安全性與一貫行為。全庫 102 項 Python 測試 100% 通過。

## 2026-09-12：上游 Issue #1 解決方案——支援可配置 `LINE_MCP_MAX_SOURCE_BYTES`

**決定**：
在 `src/extensions/python/line_encrypted_snapshot.py` 中提供 `get_max_file_bytes()` 函式與 `max_bytes` 引數，支援從環境變數 `LINE_MCP_MAX_SOURCE_BYTES` 讀取自訂上限；未設定或數值不合法時預設維持 256MB。

**理由**：
- 上游 Issue #1 反映活躍帳號的 `.edb` 及 WAL 檔案容量極易突破 256MB，寫死的常數會使整個本機讀取流程丟出 `SOURCE_TOO_LARGE` 異常並中斷。
- 透過環境變數配置，既保證一般使用者的安全邊界與資源保護預設值（256MB）不變，又賦予大型帳號使用者自主調高上限之能力。
- 於 `test/python/test_line_encrypted_snapshot.py` 增加完整驗證（含預設值、非法輸入退回、有效配置與超出上限防護）。

## 2026-09-12：Win32 記憶體探測安全強化

**決定**：
在 `src/extensions/python/line-schema-probe.py` 中，呼叫 `kernel.ReadProcessMemory` 後嚴格比對回傳布林 `ok` 是否為真，方讀取 `received.value` 與處理緩衝區。

**理由**：
- 依 Win32 API 規範，若 `ReadProcessMemory` 失敗（回傳非非零值），緩衝區與 `received` 數值為未定義狀態。
- 增加 `ok and ...` 防禦性判斷，防止讀取失敗時使用未初始化記憶體。

## 2026-09-30：上游 v3.0.1 之後 13 個 commit（v3.1.0–v3.3.5）與 PR #2 審查

**決定**：全部列為 **adoption pending**，不合併；`reviewed_through` 推進至 `555c7c7`（已審查，不代表已合併）。

**範圍**（`b66fad4..555c7c7`）：13 個 commit、134 檔、+18,538／−718；其中 `src/` 34 檔 +7,400／−391，主要新增 `line-forward-*`（轉發交易與 UI 驗證）、`line-group-*`／`line-direct-proof`（群組與單聊搜尋驗證）、`line-plain-send`、`line-scoped-ocr`，並大改 `line-ui.mjs`（+707）、`line_encrypted_snapshot.py`（+774）、`line-local-reader.mjs`、`line_scoped_core.py`。

| 範圍 | 結論 | 理由 |
| --- | --- | --- |
| `d63279e`（v3.1.0）、`9514c7a`（v3.2.0） | adoption pending | 新增唯讀 CLI、簡化送出與 scoped read；屬功能擴充 |
| `ee2a293`（v3.3.0）、`89e7189`（v3.3.1） | adoption pending | 收件者綁定、轉發驗證、送出前群組候選驗證，屬安全性改進，優先度高；但橫跨 UI 自動化，需真實 LINE Desktop 驗證 |
| `7796922`、`282f092`、`bcda0de`、`b6513b3`、`5e441aa`、`0011314`、`555c7c7`（v3.3.2–v3.3.5） | adoption pending | OCR／搜尋分類與最近聊天選單修正，全部建立在 v3.3.0 的新模組上，無法脫離該鏈單獨採用 |
| `3f812b7`、`423ed13`（v3.0.1 後續發行說明） | 不適用 | 文件與發行說明 |
| PR #2（closed，未合併，+74／−1，4 檔）「多個 LINE 資料庫與無名單聊」 | adoption pending | 上游關閉未合併；其涉及的 `line_encrypted_snapshot.py`／`line-reader.py` 在 v3.x 已大幅重寫，隨 v3.x 一併評估 |
| Issue（高於 #1 的新項目） | 無 | 上游 issue 數仍為 1（已於 2026-09-12 處理） |

**不合併的理由**：(1) 兩邊歷史無共同祖先（本 fork 已壓縮為單一根 commit），只能以補丁方式引入，7,400 行 `src/` 變動無法逐筆 `cherry-pick`；(2) 本 fork 修改過其中 4 個共有的核心檔（`line-extensions.mjs`、`line_encrypted_snapshot.py`、`line_scoped_core.py`、`line-reader.py`），會產生大規模衝突；(3) 本機 gate（`dev_check.ps1`）只跑 ruff 與維護契約測試，不跑 Node 測試，也無真實 LINE Desktop 可驗證 UI／OCR 行為，無法證明採用後行為正確。

**觸發條件**：維護者要求升級到 v3.x 時，以 `git diff b66fad4 555c7c7` 為基礎另立分段工作（先 v3.3.0／v3.3.1 的送出前驗證，再 OCR 修正），每段附 Node 測試與 LINE Desktop 實機驗證。

## 2026-10-03：整棵採用上游 v3.3.5（`555c7c7`）

**決定**：採用 2026-09-30 列為 adoption pending 的 `b66fad4..555c7c7` 全部 13 個 commit（v3.0.1–v3.3.5），以整棵樹方式進 `main`，壓成單一 commit；上游歷史不帶回 `main`。觸發條件由維護者 2026-10-02 指示「上游待採用全部處理」成立。

**做法**：兩邊沒有共同祖先，所以在本機暫時分支上先 `git merge -s ours --allow-unrelated-histories b66fad4`（不改樹，只給三方合併一個 base），再 `git merge v3.3.5`，解完衝突後把結果樹提交成 `main` 上的一個 commit。暫時分支不推送。

**衝突與取捨**：

| 檔案 | 解法 |
| --- | --- |
| `src/extensions/python/line_encrypted_snapshot.py` | 採上游。fork 2026-09-12 為上游 issue #1 加的 `get_max_file_bytes()`／`max_bytes` 已被上游 v3.0.1 的串流快照取代：同一個 `LINE_MCP_MAX_SOURCE_BYTES`，預設 2 GiB、硬上限 8 GiB，無效值改為 `SOURCE_LIMIT_INVALID` 拒絕而不是退回預設 |
| `test/python/test_line_encrypted_snapshot.py` | fork 的上限測試保留，改寫成新介面（`capture_snapshot_to`、`load_snapshot_limits`、`SnapshotLimits`），驗同樣的性質：無效值拒絕、過小上限回 `SOURCE_TOO_LARGE`、足夠上限可通過、明確上限優先於環境變數 |
| `src/extensions/line-extensions.mjs` | 採上游；匯出寫入已搬到 `src/extensions/line-export.mjs` |
| `src/extensions/line-export.mjs` | 疊回 fork 的修正：匯出內容改從建立檔案的同一個描述子回讀（`wx+`），不再用路徑重讀，避免建立後被換掉的路徑冒充寫入內容 |
| `test/line-export.test.mjs` | 上游「回讀不符」測試原本模擬 `readFile`；fork 不走路徑重讀，改在描述子的 `read` 注入不符內容，斷言不變 |
| `test/line-ocr.test.mjs` | 上游新增的 padding 斷言寫死中文「測試」；GitHub Windows runner 只有英文 OCR。比照 fork 既有做法依 `language` 分流（zh-Hant 驗「測試」、其他驗 `LINEOCRDEMO`） |
| `test/python/test_line_scoped_core.py` | 上游測試用 `set_authorizer(None)` 清除授權函式，Python 3.11 起才有效；fork 支援 3.10，改用全允許的 callback |
| `README.md` | 採上游 v3.3.5 內容，只疊回 fork 開頭（語言列、fork 說明、初始化指令） |
| `README.en.md` | fork 自己的版本；更新版本、工具數（33＋5 個舊別名）並補 v3.x 摘要 |
| `.gitignore` | 兩邊合併 |

**驗證**：`npm test` 381 pass／0 fail；`python -B -m unittest discover -s test/python -p "test_*.py"` 140 tests OK（8 skipped）；`tools\dev_check.ps1` 綠。

**CodeQL**：上游新檔 `src/extensions/line-forward-transaction.mjs` 第 182 行被標 `js/file-system-race`（alert #4），以誤報關閉。該段先 `lstat` 擋連結（Windows 上 `O_NOFOLLOW` 為 0），再以開啟後的 `fstat` 比對 `dev`／`ino`，檢查與開啟之間被換檔會直接拒絕；拿掉 `lstat` 反而會失去 Windows 上的連結檢查。

**未驗證**：送出、轉發與 OCR 的實機行為（需要已登入的 LINE Desktop 與真實聊天），本輪只有合成測試。實際使用送出／轉發前，先在測試聊天室確認一次。

**既存、非本輪引入**：`npm audit --omit=dev` 的 2 個 moderate（`fast-uri`、`ip-address`，皆為傳遞依賴），採用前的 `main` 就有，由 Dependabot 處理。

**PR #2**（上游關閉未合併，多個 LINE 資料庫與無名單聊）：不採用。它改的 `line_encrypted_snapshot.py`／`line-reader.py` 在 v3.x 已重寫，原補丁無法套用；上游若重新提出再審。

### 2026-10-03 補記：合併後的獨立審查（2026-10-06）

對 `fa08f4f..33ac221` 做 fresh-context 審查，結論 `fix-first`：`main` 保留，不回退。送出、轉發、檔案處理、本機 DB 讀取、外部程序啟動沒有發現會送錯人、自動重送或繞過確認的缺陷。

**本次修正**：

- `docs/quickstart-windows.md`：fork 2026-09-12 的上限說明（「超過 256MB 可設 512MB 提高上限」）在上游預設改為 2 GiB 後會讓人把上限調低，改為「預設 2 GiB，超過才設，最多 8 GiB」。
- `docs/UPSTREAM.md`：PR 盤點與 issue #1 狀態改成與本條一致。

**衝突表漏列的 fork 差異**（合併時 PR 分支上另有追加提交，一併記下，避免下次同步被蓋掉）：

| 檔案 | 差異 |
| --- | --- |
| `docs/MIGRATING.md`、`docs/README.en.md`、`docs/README.id.md`、`docs/README.ja.md`、`docs/README.th.md`、`docs/quickstart-windows.md` | 安裝與支援來源改指本 fork 的 `main` |
| `test/line-local-reader.test.mjs` | 子程序清理測試的 `timeoutMs` 1000 → 5000，GitHub Windows runner 在矩陣負載下排程較慢 |
| `src/automation/line-operation-lock.mjs` | `HELPER_STARTUP_TIMEOUT_MS` 5000 → 15000，同一原因；不影響忙碌鎖判定，也不接管既有的鎖 |
| `src/automation/line-operation-lock.mjs`、`src/automation/hold-line-operation-lock.ps1`、`test/line-operation-lock.test.mjs` | **跨程序操作鎖兩邊都有，但實作不同**：上游是純 Node 的檔案鎖；fork 改成由 PowerShell helper（`hold-line-operation-lock.ps1`）持鎖，`.mjs` 與測試也大幅改寫（相對上游 +353／−128），上游沒有 helper 與 `HELPER_STARTUP_TIMEOUT_MS`。上游從 `b66fad4` 到 `555c7c7` 沒改這兩個檔，所以三方合併時自動沿用 fork 版；`.ps1` 只有 fork 有，也自動保留。**同步上游時要確認三個檔仍是 fork 版，不能只確認檔案還在**：上游若改了 `.mjs` 或測試會產生衝突，要手動合；若直接拿上游樹覆蓋，`.ps1` 會被刪掉，`.mjs` 與測試會悄悄換回上游的純 Node 鎖。`.ps1` 以 `FileMode.CreateNew` 取鎖，鎖已存在就回 exit 75（`LINE_BUSY`），不接管他人的鎖 |

**上游問題（低風險，記錄追蹤，未修）**：

- `src/extensions/line-plain-send.mjs` 的送出 journal 防護比轉發 journal 弱：`mkdir` 未檢查連結或 reparse point、讀紀錄不限大小也不驗格式、找不到 `LOCALAPPDATA` 時退回 `homedir()`。需要同一使用者的寫入權才能利用；格式錯誤時在 GUI 動作前就拋錯，結果是不送出。比照 `line-forward-transaction.mjs` 的 `ensureSafeRoot`／`readRecord` 補強。
- `src/extensions/line-forward-transaction.mjs`：任一損毀的轉發 journal 會讓所有轉發的 `prepare`／`confirm` 失敗；方向是安全的，但沒有復原說明。
- `src/extensions/line-forward-ui.mjs`：最後一次就緒檢查與點擊之間隔著寫 journal；期間若對話框變動不會重驗。journal 已先寫入，結果一律標 `UNCERTAIN`，不會自動重送。

審查未涵蓋：實機 LINE Desktop 送出、轉發與 OCR；約 18.6k 行中未逐行讀完的部分（逐行讀過送出／轉發交易、匯出、reader 啟動與清理，其餘定向抽查）。

## 2026-10-24：修補 Dependabot 安全警示（npm）

**決定**：`@modelcontextprotocol/sdk` 由 1.29.0 升到 1.32.0（精確釘版，與 Dependabot PR #3 同一版本），並以 `npm audit fix --package-lock-only` 一併更新 `npm-shrinkwrap.json` 內有修補版的傳遞依賴。未改任何產品程式碼。

| 套件 | 舊 → 新 | 對應 |
| --- | --- | --- |
| `@modelcontextprotocol/sdk` | 1.29.0 → 1.32.0 | Dependabot #1（high）、#2、#3（medium）、#4（high） |
| `zod` | 4.6.2 → 4.6.7 | `npm audit` high（GHSA-mrhx-c7xc-m3w5），無 Dependabot 警示 |
| `proxy-addr` | 2.0.7 → 2.0.8 | `npm audit` critical（GHSA-jqcg-44mw-7w3h） |
| `hono`、`ip-address`、`body-parser`、`qs`、`fast-uri` | 見 lock diff | `npm audit` 中度以上，同批修補版 |

**驗證**：`npm ci --ignore-scripts` 後 `npm audit` 為 0 個弱點；`npm test` 381 項全過。lock diff 無新增套件、無新增 install script、所有 `resolved` 皆為 `registry.npmjs.org`。

**未涵蓋**：`requirements.txt`／`requirements-dev.txt` 是下限而非釘版，沒有 Python 弱點掃描工具（`pip-audit`）可用，所以 Python 端未做弱點掃描；Dependabot 也沒有 pip 警示。

## 2026-10-24：採用上游 v3.3.6–v3.3.8（`555c7c7..097324e`）

**決定**：採用上游 3 個 commit（`feeaa16`、`0ba37bd`、`097324e`，v3.3.6–v3.3.8，上游最後提交 2026-10-14），以 `git diff 555c7c7 097324e | git apply --3way` 套進 fork，壓成單一 commit；`reviewed_through` 推進至 `097324e`。比照 2026-10-03 維護者「上游待採用全部處理」的指示。

**內容**（41 檔，+1,263／−116；`src/` 15 檔）：

- 新工具 `list_line_chat_candidates`（唯讀，同名候選最多 20 筆，含未開啟聯絡人與不透明 chat／account ref）。
- 新工具 `confirm_line_send_context`：`prepare_line_send_target` 在 OCR 不完整時回 `PENDING_VISUAL_CONTEXT`＋一次性 token（90 秒），呼叫端看圖回報日期與最新兩則訊息後才 `READY`；送出前仍重驗本機頁面、視窗、像素與空白輸入框，並消耗該確認。
- `open_line_chat` 可帶成對 chat／account ref 開啟唯一既有直聊；多行草稿撐高輸入框時允許同一垂直平移的上下文重驗；收回訊息的 guided UI 指引補強。
- 新檔 `line-date-capsule.mjs`／`locate-line-date-capsule.ps1`（日期膠囊像素判定，只寫自建 `mkdtemp` 目錄）、`line-ui-metrics.mjs`；支援 LINE 26.5 client build。
- 版本 3.3.5 → 3.3.8；啟用擴充時工具數 33 → 35、capability 38 → 39。

**衝突**：只有 `README.md` 開頭的版本列（fork 的語言列已在上方），保留 fork 開頭、採上游 v3.3.8 段落。fork 自訂的跨程序操作鎖（`line-operation-lock.mjs`、`hold-line-operation-lock.ps1`、`test/line-operation-lock.test.mjs`）上游未改，仍為 fork 版。兩邊都改過的 `line_scoped_core.py`、`test/line-extensions.test.mjs` 自動合併成功。

**fork 自有文件同步**：`README.en.md`、`docs/README.en.md`、`docs/MIGRATING.md`、`docs/README.{ja,th,id}.md` 的「fork 帶有上游 vX 內容」與工具數改為 v3.3.8／35。上游翻譯版（ja／th／id）的發行說明連結仍停在 v3.3.5，屬上游內容，不另行翻譯。

**審查**：逐行讀過 `line-bound-direct.mjs`、`line-plain-send.mjs`、`line-extensions.mjs`、`line-capabilities.mjs`、`line-date-capsule.mjs`、`locate-line-date-capsule.ps1`。送出路徑只增加檢查（確認後的範圍若被改動回 `LINE_BOUND_CONTEXT_CHANGED`、過期回 `LINE_VISUAL_CONTEXT_EXPIRED`、token 不論成敗一律先消耗），沒有放寬既有身分、草稿或冪等檢查。

**驗證**：雲端 Linux 容器（Node 22、Python 3.13）只能跑非 Windows 部分：`npm test` 409 項中 382 pass／20 fail，失敗的 20 項與採用前完全相同（PowerShell 操作鎖 helper 與 reader 子程序清理，Linux 無法執行），上游新增 28 項全過；Python 測試的錯誤全是 `ctypes.WinDLL`／`LOCALAPPDATA` 缺失。完整驗證以 Windows CI 為準。

**fork 差異（同步上游時要保留）**：`src/extensions/line-date-capsule.mjs` 的 `locateLineDateCapsule()` 多一個 `{timeoutMs}` 選項（預設仍為上游的 5000），`test/line-date-capsule.test.mjs` 傳 30000。PR CI 的 py3.11 矩陣上，Windows PowerShell 冷啟動加逐像素 `GetPixel` 在 5038 ms 被殺；同一 commit 其他矩陣通過。產品預設值不變；若實機也常逾時（`LINE_BOUND_CONTEXT_UNVERIFIED` 後找不到日期列），再評估調高預設或改用 `LockBits`。

**未驗證**：視覺上下文確認、帶 ref 開啟聊天室、多行草稿重驗的實機行為（需已登入的 LINE Desktop）。

**PR／Issue**：上游 PR 水位 #2、issue 水位 #1，無新項目。

## 2026-10-24：`ruff` 0.17.2 新鮮度紅燈以延後處理

**決定**：`requirements-dev.txt` 維持 `ruff>=0.16`，在 `.github/dependency-deferrals.json` 記 `ruff` 延後至 `0.17.2`。

**理由**：宣告是相容性承諾；`ruff>=0.16` 已會安裝 0.17.x，維護 gate（`ruff check --select E9,F --target-version py310 tools`）在 0.17.2 為綠，沒有需要排除 0.16 的理由，所以不調高下限。PyPI 出現比 0.17.2 更新的版本時會再次報紅。

## 2026-11-05：重評 `ruff` 0.17.3 新鮮度

**決定**：延續 2026-10-24 的裁決，將 `.github/dependency-deferrals.json` 的 `ruff.deferredLatest` 從 `0.17.2` 更新為 `0.17.3`，維持 `requirements-dev.txt` 的 `ruff>=0.16`。

**理由**：`ruff>=0.16` 已允許安裝現行版 `0.17.3`，沒有需要排除 `0.16` 的相容性證據；這次延後的是宣告下限調整，不是阻擋新版安裝。下一個 PyPI 新版會再次觸發審查；若維護工具實際需要新版規則或修正，再以重現與相容性測試決定是否提高下限。

**驗證**：Python 3.14.10、Ruff 0.17.3、Node 26.12.1；新鮮度 checker 為 exit 0，GitHub 公開 API 查無未結 Dependabot PR。Windows `tools/dev_check.ps1` 通過（21 項維護測試），`npm test` 通過（409 項）；Python unittest 完成 144 項、0 失敗、8 項跳過。初次 gate 的 pytest 暫存路徑存取遭拒，產品測試另有 2 項 locator 測試因預設 LOCALAPPDATA 路徑檢查拒絕而失敗；僅將程序的 TEMP／TMP、pytest basetemp 與 Python 測試的 LOCALAPPDATA 指向工作樹內 `.cache/` 後重驗通過，未更動程式與斷言。這是隔離測試證據，不代表真實 LINE Desktop 或既有使用者資料目錄已驗證。

## 2026-11-22：上游 v3.3.9（`097324e..9dc73bf`）、PR #3 與 issue #4 審查

**決定**：6 項採用、1 項不採用、1 項延後；`reviewed_through` 推進至 `9dc73bf`，PR 水位 `#3`、issue 水位 `#4`。做法同 2026-10-24：`git diff 097324e 9dc73bf | git apply --3way`，排除 `.github/workflows/windows-ci.yml`，壓成單一 commit。

| 項目 | 結論 | 理由 |
| --- | --- | --- |
| `0579416` CUA Driver 0.46.1 | 採用 | Windows 上以 `mcp --direct` 啟動 driver；`get_window_state` 只在 live schema 的 enum 有 `elements` 時才帶 `tree_format`；0.46.1 的 `right_click` 比照 0.28.2 改走 `click(button:right)`，保留同一視窗、目標與 `delivery_mode`，缺 `click` 時拒絕。沒有新端點、沒有放寬確認 |
| `d5b3af3` 開啟 Keep筆記 | 採用 | 只開窗不送出：`open_line_chat` 對確切 `Keep筆記` 只接受未綁定的 `direct`／`auto`，GUI 前先跑私有 `keepOpenIdentity` 模式（只讀 `_profile._mid`、對應 `_chat` 列、名稱清冊，不讀訊息），同名衝突回 `CHAT_AMBIGUOUS`；側欄按鈕與「以個別視窗開啟」都要唯一、可 invoke、座標落在視窗內才點；結果不回 chat ref，也不能當送出證據 |
| `cf3c98d` LINE 26.6.0.4004 | 採用 | 允許清單新增一筆釘住 bytes 與 SHA-256 的 build，未知 build 仍回 `LINE_BUILD_UNVERIFIED` |
| `48cc90a` v3.3.9 發行 | 部分採用 | 版本號、CHANGELOG、發行說明、README 採用；`docs/quickstart-windows.md` 保留 fork 的 `main` 安裝路徑，只採需求表與 CUA 0.46.1 下載／雜湊，SDK 釘版照實寫 fork 的 1.32.0 |
| `48cc90a`／`70042c4` `windows-ci.yml` | 不採用 | fork 的 `ci.yml` 已在 Windows 跑 py3.10–3.14 矩陣、`dev_check.ps1` 與 `test_product.ps1`；再加一份只跑 PR 的 workflow 是重複。上游版會下載 SQLite3MC 並驗兩層 SHA-256，不是未驗證的下載執行。**觸發**：若要在 CI 跑需要 `LINE_MCP_SQLITE3MC_DLL` 的 reader 測試，再把那一步併進 `ci.yml` |
| `a59939e` 日期膠囊逾時 | 採用 | 上游補上 fork 2026-10-24 已有的 `{timeoutMs}` 選項並加界限（1–20000 ms，超出回 `LINE_BOUND_CONTEXT_UNVERIFIED`）。fork 測試原本傳 30000，會被新界限拒絕，改採上游的 20000；**fork 差異就此收斂，不再需要保留** |
| `9dc73bf`／PR #3 | 採用 | 上面幾項的合併 commit（PR #3 已合併，head `a59939e`） |
| Issue #4（open）：直聊名稱改存在 JSON 欄位 | 延後 | 報告者稱 LINE 26.6.0.4004 上部分直聊的現名只在 `_friendDetail`／`_targetProfileDetail` JSON 欄位，依名稱查會 `CHAT_NOT_FOUND`。目前方向是拒絕而不是讀錯聊天室，安全；修正要擴大 `restrict_reads` 允許的欄位，應等上游的實作再審，不自行改。同一 issue 提到全 NULL 的 `_contact` 列會讓新的 Keep 身分檢查回 `GUI_IDENTITY_ID_INVALID`，也是拒絕方向。**觸發**：上游出現對應 PR 或 commit；或維護者實機遇到 `CHAT_NOT_FOUND` |

**審查**：逐行讀過 `src/` 的全部差異（`cua-line-client.mjs`、`line-keep-open.mjs`、`line-ui.mjs`、`line-local-reader.mjs`、`line_scoped_core.py`、`line-date-capsule.mjs`、`line_client_builds.json`）。沒有混淆、遠端文字 eval、長 base64、`curl|sh`／`iwr|iex`、新網路端點或遙測，也沒有放寬送出確認或讀取範圍。

**紅→綠**：上游新測試放在採用前的樹上跑：Node 15 項中 3 項失敗（`line-keep-open.test.mjs` 無法載入、`snapshot` 未帶 `tree_format`），Python 12 項中 7 失敗 1 錯誤（Keep 身分模式不存在、允許清單少 26.6.0.4004）。採用後 `npm test` 414 pass／0 fail；`python -B -m unittest discover -s test/python` 148 項 OK（8 skipped）。

**fork 自有文件同步**：`README.en.md`、`docs/README.en.md`、`docs/MIGRATING.md` 改為 v3.3.9；`MIGRATING.md` 範例的 CUA 路徑改 0.46.1。工具數不變（Keep 是 `open_line_chat` 的分支）。

**未驗證**：Keep筆記開窗、CUA 0.46.1 與 LINE 26.6.0.4004 在本 fork 的實機行為（上游自述有一次授權實測，本 fork 沒有）。仍在用 CUA 0.23.2／0.28.2 的安裝是否接受 `mcp --direct` 也未驗證；若 driver 啟動失敗，先升到 0.46.1。

## 2026-12-25：issue #5–#7 審查、npm 相依漏洞

上游 `main` 沒有新 commit。議題水位推進至 `#7`。

| 項目 | 結論 | 理由 |
| --- | --- | --- |
| Issue #5：獨立視窗的輸入框標籤是「輸入訊息」，送訊息被拒 | 採用 | LINE 26.6.0.4004 的空白輸入框會帶提示文字當標籤、沒有值，`findDetachedComposerFallback` 把它當成未證實的草稿。改成標籤**完全等於**「輸入訊息」才視為空白，其他標籤照舊拒絕。做法參考回報者的修正，另外補上兩項測試。只收實機看過的繁中字樣；其他語言介面沒有證據，不猜 |
| Issue #6：發行版的 npm 相依漏洞 | 採用 | `npm audit --omit=dev` 在本 fork 報 1 critical、2 moderate。更新 `cross-spawn` 7.1.2、`hono` 4.13.28、`@hono/node-server` 2.2.0，重跑為 0。Dependabot 對 `npm-shrinkwrap.json` 沒有開警示，所以 Dependency freshness 工作流程加上 `npm audit` |
| Issue #7 | 不處理 | 沒有內容 |

**未驗證**：沒有在真的 LINE 視窗上送訊息；上述行為由測試快照確認，實機證據來自上游回報者。

## 2026-12-29：上游 issue #8

LINE Desktop 更新到 26.7.0.4043 後，因為不在 `line_client_builds.json` 的已驗證清單，本機讀取會停用。上游還沒有修正。

- **影響本版**：維護者的電腦目前就是 26.7.0.4043，會遇到同樣的 `LINE_BUILD_UNVERIFIED`。這是刻意的保護：沒驗證過的版本寧可停用，也不讀錯資料。
- **不自行加進清單**：加入前要在已登入的 LINE 上實際讀取並核對，會碰到真實聊天資料，需要維護者先指定測試聊天室。併入 `ROADMAP.md`「驗證新版聊天室定位與唯讀上下文」一起做。

**重審條件**：上游加入這個版本，或維護者指定了測試聊天室。

## 2026-12-30：減少不必要的 Actions 執行

維護者有 fork 因為推送時執行太多流程而被 GitHub 停用 Actions。本 fork 改為：只改維護紀錄的推送不跑 CI，只改文件的推送不跑 CodeQL。PR、排程與手動執行不變，所以必過檢查不受影響。維護紀錄的連結由推送前的本機檢查把關。

**重審條件**：文件類修改弄壞檢查卻沒被發現時。
