# Product and Architecture Decisions

## Decision 001 — Analyze by Thread

以 Gmail Thread 為主要分析單位，而不是把每一封 Message 當成互不相關的信件。

## Decision 002 — Conversation Sampling Strategy

預設讀取：

- 第一封 Message，用來理解原始背景
- 最後兩封 Message，用來理解最新狀態
- 具有重要事件的中間 Message

Thread 少於三封時讀取全部 Message。

## Decision 003 — Event Detection

第一版偵測：

- 新增附件或附件名稱改變
- 明確期限
- 會議邀請或時間變更
- 請確認、請回覆等行動要求
- 取消、更新、修正等狀態變更
- 重要收件人變更

## Decision 004 — Attachment Handling

MVP 只讀取附件的名稱、類型與所在 Message，不讀取附件內容。附件版本比較留待後續版本，並優先採使用者確認後才執行。

## Decision 005 — Restricted AI Classifier

AI 只輸出固定格式的分類建議。程式端驗證分類、信心分數與可執行動作；任何未知值都轉為待確認，不讓模型直接操作 Gmail。
