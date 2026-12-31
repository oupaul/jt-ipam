# DECISIONS（決策日誌，只追加、不改寫）

## 2026-12-31 合併上游 v1.0.36 時的取捨
- 決定：
  - 運維管理員（`is_ops_admin`）在上游新的範圍式權限檢查（DNS、防火牆、虛擬化、全域讀取）一律視同全域可讀；批次刪除與機櫃層板保留運維管理員通道。
  - 上游在 `system_settings` router 新增的 `/sbom`、`/version`、`/agent-auto-pin`（GET、PUT）、`/permissions/firewalls` 明確鎖成只有管理員可用；新整合頁（Sophos、VyOS、OpenWrt、DrayTek、K8s、Checkmk）與中繼節點從運維管理員選單隱藏。
  - 上游 `0232_circuit_detail` 的 `down_revision` 改接 fork 的 `0234_warroom_intel`。
  - SMTP 新增 `smtp_verify_enabled()` 相容舊的 `smtp_ssl_verify`，保留 fork 的 60 秒逾時。
  - 語系檔改用逐鍵三方合併。
  - 不修改上游測試檔；`agent/` 目錄完全沿用上游。
- 原因：
  - 不這麼做，運維管理員會在防火牆等清單得到 403，或意外取得原本沒有的系統設定權限。
  - 遷移不重接，升級會報找不到版本。
  - 舊設定的「略過憑證驗證」否則會失效。
  - 文字合併會弄壞 JSON 結構，且改上游測試會讓之後每次合併都衝突。
  - 簽署過的代理更新必須與上游位元組一致才驗得過。
- 被否決的方案：
  - 讓運維管理員直接沿用上游的範圍授權（會失去既有行為）。
  - 把 fork 的遷移改回上游編號（已部署資料庫會對不上）。
  - 為了讓測試通過而改 `test_rbac_gaps.py`。
- 使用工具：Claude Code
