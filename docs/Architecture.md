# Architecture

本文件說明系統如何分工、資料如何流動，以及安全邊界在哪裡。需求見 [PRD](PRD.md)，決策理由見 [Decisions](Decisions.md)。

> 標示「提案」的內容尚未定案，確認後應補進 Decisions。

## 核心原則

1. **AI 只提出建議**：AI 層拿不到 Gmail 憑證，也不能選擇任意 Gmail 操作。
2. **先驗證，再執行**：AI 輸出必須通過 Schema 與白名單驗證，才能影響 Gmail。
3. **不確定就不動作**：不合法或未知的結果一律轉為「待確認」。
4. **信件內容都不可信**：包含主旨、內文、寄件者名稱與附件名稱。

## 資料流程

```text
              Gmail API
                  ↓
 1. 讀取 Thread，略過已完成的          gmail/
                  ↓
 2. 清理文字、偵測事件                 sampling/
                  ↓
 3. 取樣：第一封＋最後兩封＋重要事件   sampling/
                  ↓
═══════════ 不可信內容送往 AI ═══════════
                  ↓
 4. 產生結構化分類建議                 ai/
                  ↓
═══════════ AI 輸出視為不可信 ═══════════
                  ↓
 5. 驗證 Schema、白名單與信心分數      security/
         ↓                  ↓
       通過               未通過
         ↓                  ↓
 6. 套用標籤 gmail/     標記為待確認
         ↓                  ↓
         └────────┬─────────┘
                  ↓
 7. 產生每週摘要                       summary/
```

- 事件偵測在取樣之前，且會檢查 Thread 中的所有 Message，否則會漏掉中間的重要事件。
- 每個步驟都寫入稽核紀錄。
- 待確認的 Thread 不套用正式分類，但仍會列入摘要供人工檢查。

## 模組分工

```text
src/
├── index.ts     程式進入點
├── pipeline/    串接各步驟、處理單一 Thread 的失敗（提案）
├── gmail/       登入、讀取信件、套用標籤
├── sampling/    文字清理、事件偵測、取樣
├── ai/          AI 供應商介面與結構化分類
├── security/    Schema 驗證、白名單、不可信輸入處理
├── summary/     每週摘要
├── audit/       錯誤與稽核紀錄（提案）
├── config/      執行設定
└── types/       模組共用的資料型別（提案）
```

### 相依規則（提案）

- 只有 `pipeline/` 可以串接其他功能模組，功能模組之間不直接互相呼叫。
- 只有 `gmail/` 可以接觸 Gmail 憑證與 Gmail API。
- `ai/` 只接收取樣後的內容，只回傳分類建議。
- `gmail/` 的寫入功能只接受 `security/` 驗證過的結果。
- `sampling/`、`security/` 與 `summary/` 不連線外部服務，可直接用假資料測試。

資料夾在對應的 Roadmap 階段才建立，不預先放空資料夾。

## 模組間的資料（提案）

| 資料 | 產生者 | 使用者 | 主要內容 |
| --- | --- | --- | --- |
| `MailThread` | `gmail/` | `sampling/` | Thread ID、Message、附件名稱與類型 |
| `ThreadContext` | `sampling/` | `ai/` | 取樣後的 Message、偵測到的事件 |
| `ClassificationProposal` | `ai/` | `security/` | 分類、優先程度、待處理狀態、期限、信心分數 |
| `ValidatedResult` | `security/` | `gmail/`、`summary/` | 通過的分類，或待確認與原因 |

`ClassificationProposal` 與 `ValidatedResult` 使用不同型別，讓未驗證的結果無法直接傳給 Gmail 寫入功能。

## 安全邊界

| 風險 | 防護 |
| --- | --- |
| 信件夾帶指令，試圖操縱 AI | 內容標示為不可信資料；AI 沒有工具與憑證；輸出須通過驗證 |
| AI 回傳未知分類或動作 | 白名單比對，未知值轉為待確認 |
| 程式誤寄或誤刪信件 | `gmail/` 不實作寄信、轉寄、刪除與封存功能 |
| 密鑰外洩 | 憑證只存在本機，並由 `.gitignore` 排除 |
| 紀錄洩漏信件內容 | 稽核紀錄只存 ID、結果與錯誤原因，不存內文（提案） |

### Gmail 權限的限制

為 Thread 套用標籤需要 `gmail.modify`，而這個權限**同時允許寄信**。因此「不自動寄信」無法靠 Google 權限保證，必須由程式確保：

- `gmail/` 對外只提供「讀取 Thread」與「套用白名單標籤」。
- 以測試確認沒有呼叫寄信或刪除的 API。
- 開發到 Phase 4 為止只需讀取信件，先使用 `gmail.readonly`；Phase 5 再申請 `gmail.modify`（提案）。

參考：[Gmail API scopes](https://developers.google.com/workspace/gmail/api/auth/scopes)、[threads.modify](https://developers.google.com/workspace/gmail/api/reference/rest/v1/users.threads/modify)

## 失敗處理（提案）

| 情況 | 處理方式 |
| --- | --- |
| 單一 Thread 讀取失敗 | 記錄後略過，繼續處理其他 Thread |
| AI 逾時或無回應 | 有限次數重試，仍失敗則轉為待確認 |
| AI 輸出不合法 | 不重試，直接轉為待確認 |
| 套用標籤失敗 | 不視為已完成，下次執行再處理 |
| Gmail 登入失效 | 停止執行，提示重新登入 |

## 待決定

1. **如何記錄「已完成」**：用 Gmail 標籤，或存在本機檔案？標籤較簡單，換電腦也有效；本機檔案能保存更多資訊。
2. **已完成的 Thread 收到新信時**：是否重新分析？若不處理，可能漏掉後續的重要回覆。
3. **AI 供應商**：信件內容會送到哪個服務？對方如何保存資料？
4. **信心分數門檻**：低於多少要轉為待確認？
