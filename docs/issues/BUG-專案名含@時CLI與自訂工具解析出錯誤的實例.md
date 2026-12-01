---
uid: a9ce52ac
type: bug
severity: minor
priority: P3
reporter: "代理（家用機）"
date: 2026-12-01
status: open
environment: "fork develop（a4a51ddb），MCP for Unity 伺服器"
upstream-ref: []
parent: ""
blocked-by: []
done-by: agent
relations: []
---

## [伺服器實例選擇] 專案名含 @ 時，CLI 與自訂工具解析出錯誤的實例

### Steps to Reproduce／重現步驟

由程式碼推得，尚未實機重現：

1. 開一個資料夾名含 `@` 的 Unity 專案（例如 `game@v2`），連上伺服器。實例 id 會是 `game@v2@<hash>`。
2. 以 CLI `--instance game@v2@<hash>` 執行指令，或呼叫帶這個 `unity_instance` 的自訂工具。

### Expected／預期行為

和中介層、hub 一樣，取最後一個 `@` 之後的部分當雜湊，找到該實例。

### Actual／實際行為

各處切分方式不一致：

- 取最後一個 `@`（`rpartition`）：`Server/src/transport/plugin_hub.py:927`、`Server/src/transport/unity_instance_middleware.py:612`、`Server/src/services/tools/run_tests.py:75, 124`。
- 取第一個 `@`（`partition` 或 `split("@", 1)`）：`Server/src/main.py:371`（CLI）、`Server/src/services/custom_tool_service.py:507, 540`、`Server/src/transport/legacy/unity_connection.py:639`。

後一組會把 `v2@<hash>` 當雜湊，CLI 找不到實例，自訂工具解析出錯誤的 project id。

### 已排除的假設

無可列。

### Additional Context／補充資訊

統一改成取最後一個 `@` 改動最小。另一個做法是禁止或跳脫名稱中的 `@`，但專案名來自資料夾名，使用者可自訂顯示名稱，限制較難落實。
