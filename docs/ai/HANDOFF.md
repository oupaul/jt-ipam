# HANDOFF（目前狀態，每次覆寫成最新）

## 更新時間 / 使用工具
2027-01-02 / Claude Code

## 目前目標
維持 fork（oupaul/jt-ipam）與上游（jasoncheng7115/jt-ipam）同步，並保留 fork 自有功能。

## 已完成
- 2026-12-31 合併上游 v1.0.16 → v1.0.36（+74 commits），合併提交 `007b1fea`，已推送到 origin/main。
- 衝突 26 檔已解決；細節與取捨見 `DECISIONS.md`。
- 2027-01-02 再合併上游 v1.0.36 → v1.0.46（+19 commits），合併提交 `794ef898`。衝突 8 檔：金鑰顯示端點保留運維管理員閘門並加上上游的 `no_readonly_reveal`；`scripts/jt-ipam.sh` 取上游 `BACKEND_BIND_PORT`／`SVC_USER` 並保留 `local_front_url`；ja-JP、zh-TW 逐鍵三方合併（12,331 鍵）。遷移 head 為 `0288_rack_desk`。
- 靜態檢查通過：app 匯入、ruff F 規則、vue-tsc、eslint、alembic 單一 head（`0280_floor_layout`）。
- agent/ 目錄與上游完全一致（簽章可用，agent 為 v1.24.0）。

## 進行中（含檔案路徑）
- 無。

## 下一步（依優先順序）
1. 在 CI 或有 pgvector 的環境跑後端測試（`JTIPAM_TEST_DATABASE_URL`，庫名須以 `_test` 結尾）。本機 6,819 個測試全被略過，合併後的後端尚未經測試驗證，尤其是權限與遷移。
2. 在 Linux 上驗證 `scripts/jt-ipam.sh` 語法（macOS bash 3.2 對上游原檔也報錯）。
3. 部署主控端新版，確認 `agent.py.sig` 有提供，客戶端舊代理（1.8.0 只比對 sha256）才能自動升級。
4. 在前端執行 `pnpm install` 更新 node_modules（上游升了 vue-i18n 11、jsdom 29、axios），再跑 vitest。
5. 客戶端代理 401 問題：到主控台檢查該代理狀態或重設金鑰，再更新客戶端環境檔並重啟服務。結果尚未回報。

## 卡點與待確認問題
- `backend/tests/test_rbac_gaps.py`（上游）要求防火牆異動端點掛 `require_admin`，fork 用 `require_ops_admin`，合併前就會失敗，刻意不改上游測試。
- vitest 有 94 個失敗（14 個檔案），在純上游程式碼上結果相同，原因是本機 node_modules 過舊。

## 注意事項（踩過的坑、不可動的部分）
- fork 獨有的 `is_ops_admin`（運維管理員）上游不認得：每次合併都要檢查 `dependencies.py` 的 `require_global_read`、`dns_scope`、`firewall_scope`、`firewall_data_scope`、`virt_scope` 是否仍放行運維管理員，並確認上游新增的敏感端點沒有被 router 層的 `require_ops_admin` 意外放寬。
- fork 的 Alembic 遷移編號與上游不同（上游 0226–0231 在 fork 是 0229–0234）。合併後必須確認 `down_revision` 接得上，且只剩一個 head。
- SMTP：fork 舊欄位 `smtp_ssl_verify` 與上游 `smtp_verify_tls` 以 `services/email.py` 的 `smtp_verify_enabled()` 相容，逾時維持 60 秒。
- i18n 三個語系檔（en-US、ja-JP、zh-TW）不要用文字合併，改用逐鍵三方合併，合併後需確認鍵數一致。
- fork 保留功能：Zyxel 整合、Teams 通知、機房與機櫃 CSV 匯入、座標查詢。
- zsh：`$ref:path` 會被當成修飾子，要寫 `${ref}:path`。
- `frontend/package-lock.json` 是原本就未追蹤的檔案，專案用 pnpm，不要加入版本控制。
- 不要把代理金鑰、客戶 IP 或主機名稱寫進本目錄或任何會推上 GitHub 的檔案。
