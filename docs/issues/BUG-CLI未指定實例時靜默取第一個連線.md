---
uid: 22097b01
type: bug
severity: minor
priority: P3
reporter: "代理（家用機）"
date: 2026-12-01
status: open
environment: "fork develop（a4a51ddb），MCP for Unity 伺服器 HTTP 傳輸，unity-mcp CLI"
upstream-ref: []
parent: ""
blocked-by: []
done-by:
  - "decision: 多實例且未指定時回報歧義（既有腳本可能壞掉），或維持取第一個但回應附上實際用了哪個實例並改正說明"
relations:
  - "[ADR-HTTP遠端以機器識別區分實例並分欄呈現主機與專案](../adr/ADR-HTTP遠端以機器識別區分實例並分欄呈現主機與專案.md)（uid: 3fc04572）：ADR 修了 CLI 有給實例名稱時的比對，沒涵蓋沒給的情況"
---

## [CLI] 未指定實例時靜默取第一個連線，與說明的「auto-select single instance」不符

### Steps to Reproduce／重現步驟

由程式碼推得，尚未實機重現：

1. 兩個 Editor 連上同一台伺服器。
2. 不帶 `--instance`、不設 `UNITY_MCP_INSTANCE`，執行任一 CLI 指令。

### Expected／預期行為

CLI 的說明寫「No instance explicitly set. Using default (auto-select single instance).」（文件，`Server/src/cli/commands/instance.py:68-72`）。依字面，只有一個實例時才自動選；多個時應要求指定。

### Actual／實際行為

`/api/command` 沒有指定實例時取 `sessions.sessions` 的第一個（`Server/src/main.py:479-484`，註解寫「use first available session」）；`/api/custom-tools` 也一樣（`:602-604`）。多實例時靜默挑一台，回應也不說用了哪一台。

### 已排除的假設

無可列。
