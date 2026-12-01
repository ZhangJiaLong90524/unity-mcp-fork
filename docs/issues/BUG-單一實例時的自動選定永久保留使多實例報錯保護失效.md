---
uid: 5a01da50
type: bug
severity: major
priority: P2
reporter: "代理（家用機）"
date: 2026-12-01
status: open
environment: "fork develop（a4a51ddb），MCP for Unity 伺服器 HTTP 傳輸"
upstream-ref: []
parent: ""
blocked-by: []
done-by:
  - "decision: 改法三選一（只在當次使用不寫入會話、保留選定但在回應附註另有實例、只在 HTTP Remote 範圍停用自動選定）"
relations:
  - "[ADR-HTTP遠端以機器識別區分實例並分欄呈現主機與專案](../adr/ADR-HTTP遠端以機器識別區分實例並分欄呈現主機與專案.md)（uid: 3fc04572）：ADR 只處理路由鍵碰撞，沒涵蓋選實例的流程"
---

## [伺服器實例選擇] 單一實例時的自動選定永久保留，後連上的實例不觸發多實例報錯

### Steps to Reproduce／重現步驟

由程式碼推得，尚未實機重現：

1. 伺服器以 HTTP 傳輸啟動（非遠端託管模式），只有 Editor A 連上。
2. MCP 客戶端開新會話，呼叫任一工具，或只列工具清單。
3. Editor B（另一台主機或另一個專案）連上同一台伺服器。
4. 不帶 `unity_instance`、不呼叫 `set_active_instance`，再呼叫任一工具。

### Expected／預期行為

伺服器給代理的說明寫「The server will error if multiple are connected and no active instance is set.」（文件，`Server/src/main.py` instructions）。第 4 步應回報需要選擇實例，並列出 A 與 B。

### Actual／實際行為

第 2 步時 `_maybe_autoselect_instance` 看到只有一個實例，就呼叫 `set_active_instance` 寫進會話狀態（`Server/src/transport/unity_instance_middleware.py:239-246`）。觸發點不只工具呼叫，也包括讀 resource 與列工具清單（同檔 `on_read_resource`、`on_list_tools`，`:405-413`）。寫入後沒有任何路徑清除：`clear_active_instance`（`:87-95`）在 `Server/src` 內沒有呼叫者。第 4 步不報錯，指令靜默送到 A。代理會把「沒報錯」當成目標唯一、選對了。

### 已排除的假設

無可列。

### Additional Context／補充資訊

- 遠端託管模式已停用自動選定（`:226-227`），註解寫明多使用者時危險；本機 HTTP 與 HTTP Remote 範圍沒有同樣保護。
- 需實機確認：FastMCP 在 `on_list_tools` 的上下文呼叫 `set_state` 是否真的寫進會話狀態。若不寫入，觸發點只剩工具呼叫與讀 resource，問題仍在但較少發生。
- 新 Editor 註冊工具時伺服器會通知客戶端重新列工具（`Server/src/transport/plugin_hub.py:569`）；重新列工具時若還沒選定，也會觸發自動選定。
