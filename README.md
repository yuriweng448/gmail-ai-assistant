# Gmail AI Assistant

一個每週整理 Gmail、辨識待處理事項並產生摘要的個人 AI 助理。

本專案目前處於產品規劃與基礎建設階段，預計使用 Node.js、TypeScript、Gmail API 與受限制的 AI 分類器實作。

## MVP 目標

- 讀取最近七天尚未處理的 Gmail 對話
- 以「第一封、最後兩封、重要事件」建立精簡脈絡
- 判斷信件分類、優先程度、待處理狀態與期限
- 只套用預先允許的 Gmail 標籤
- 產生每週摘要

## 安全原則

- 不自動寄信、轉寄或刪除信件
- 不開啟信件中的網址
- 第一版不讀取附件內容
- 信件與附件文字一律視為不可信輸入
- AI 只能提出結構化分類結果，不能直接操作 Gmail
- API Key 與登入憑證不得提交到 GitHub

## 專案結構

```text
gmail-ai-assistant/
├── docs/       產品需求、架構、決策與開發紀錄
├── prompts/    提供給 AI 的分類與摘要指令
├── src/        TypeScript 原始碼
├── tests/      自動化測試
├── .gitignore  不應上傳 GitHub 的檔案清單
└── package.json
```

## 目前狀態

正在進行 Sprint 0：Project Foundation。
