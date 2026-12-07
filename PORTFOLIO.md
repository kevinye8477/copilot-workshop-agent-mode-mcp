# 待辦清單 Web App

這個純前端待辦清單應用程式是在 GitHub Copilot 實戰工作坊中完成的練習作品。專案從基本的待辦管理開始，逐步加入篩選、主題切換與瀏覽器端資料保存。

## 線上展示

[開啟線上展示](https://kevinye8477.github.io/copilot-workshop-agent-mode-mcp/)

## 功能

- 新增待辦事項，並阻止空白內容送出。
- 勾選或取消勾選待辦事項；已完成事項會顯示刪除線與淡化樣式。
- 刪除單筆待辦事項。
- 即時顯示未完成事項數量。
- 依「全部」、「未完成」或「已完成」篩選清單，並在篩選結果為空時顯示提示。
- 切換深色與淺色模式；未手動選擇時依照作業系統的色彩偏好設定。
- 將待辦資料與手動選擇的主題保存在瀏覽器 `localStorage`，重新整理後仍可保留。
- 使用響應式版面，支援較窄的手機螢幕。

## 技術

- 使用 HTML、CSS 與原生 JavaScript 製作。
- 不使用前端框架、外部套件或 CDN。
- 使用 CSS 變數管理色彩，並以 `prefers-color-scheme` 支援系統深色模式偏好。
- 使用瀏覽器 `localStorage` 保存待辦資料與主題偏好。

## 開發方式

- 使用 GitHub Copilot Agent Mode 協助依需求建立與調整多個前端檔案。
- 在 `.vscode/mcp.json` 設定 Microsoft Learn 與 GitHub MCP Server，供工作坊練習連接文件與 GitHub 工具。
- 建立 `.github/copilot-instructions.md` 專案規範，以及 `.github/prompts/fix-issue.prompt.md` issue 修正流程提示，作為重複執行任務的工作流程範本。

## 我學到什麼

- 如何用明確需求引導 Agent Mode 協助完成跨檔案的前端工作。
- 如何將使用者偏好與應用資料保存在瀏覽器端。
- 如何透過 MCP 將 AI 工作流程連接到外部文件與 GitHub 工具。
- 如何把常用的專案規範與任務步驟整理成可重複使用的提示檔。
