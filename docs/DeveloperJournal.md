# Developer Journal

## Sprint 0 — Project Foundation

### Goal

建立可攜、可維護且不會意外提交密鑰的專案基礎。

### Decisions

- 使用個人的 private GitHub Repository 保存專案
- 使用 Node.js 與 TypeScript
- 將產品需求、架構與決策和程式碼一起版本管理
- 在連接 Gmail 前先定義最小權限與安全邊界

### Next

安裝開發工具，建立第一個可執行的 TypeScript 程式。

### Environment note

- 公司電腦的 PowerShell 不允許直接執行 `npm.ps1`，因此使用等效的 `npm.cmd`，不修改系統安全設定。
- Codex 執行環境無法連線 npm registry，且本機沒有 TypeScript 套件快取，因此尚未產生 `package-lock.json`。
- Node.js 22 可以直接執行目前使用基本型別語法的 `.ts` 入口檔；`npm run start` 與 runtime syntax check 已可使用。
- Node.js 的直接執行不等於完整 TypeScript 型別檢查。待 npm 套件可安裝後，仍需執行 `npm install` 與 `npm run check`。

### Verification

- `src/index.ts` 可被 Node.js 解析。
- 執行後輸出 `Gmail AI Assistant project foundation is ready.`
