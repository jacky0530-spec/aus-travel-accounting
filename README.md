# 澳洲旅遊管理系統 V6.1.0

## 更新內容
- 新增僅 `jacky0530@gmail.com` + admin 可見的「備份／移轉」中心。
- 可下載 PostgreSQL application logical backup (.sql)。
- 可下載 Auth 使用者移轉對照 (.json，不含密碼/密碼Hash)。
- 顯示備份歷史與 Migration 歷史，可下載已登錄 Migration SQL。
- Core / 主標題 / HTML title 統一更新為 V6.1.0。
- 新增代理時先查重，同名代理直接選取。

## 資料庫
正式資料庫需為 DB V6.1.0 / API 6.1。資料庫端已先完成升級。

## 維護規則
任何正式資料庫變更：先備份 -> 登錄Migration SQL -> 執行 -> 驗證 -> 更新版本。
