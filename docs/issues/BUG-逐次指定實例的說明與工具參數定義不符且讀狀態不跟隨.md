---
uid: 274ebbb6
type: bug
severity: major
priority: P2
reporter: "代理（家用機）"
date: 2026-12-01
status: open
environment: "fork develop（a4a51ddb），MCP for Unity 伺服器 HTTP 傳輸，客戶端 Claude Code"
upstream-ref: []
parent: ""
blocked-by: []
done-by:
  - "decision: 保留逐次指定（工具參數定義補上 unity_instance、resource 改成可帶實例的 URI 模板）或刪掉逐次指定的說法、只留 set_active_instance"
  - "operation: 在 Claude Code 實測帶未宣告的 unity_instance 參數時，客戶端是擋下、剔除還是照送"
relations:
  - "[ADR-HTTP遠端以機器識別區分實例並分欄呈現主機與專案](../adr/ADR-HTTP遠端以機器識別區分實例並分欄呈現主機與專案.md)（uid: 3fc04572）"
---

## [伺服器實例選擇] 逐次指定實例的說明與工具參數定義不符，讀狀態也不跟著逐次指定

兩個症狀共用同一個決策：要不要保留逐次指定實例。保留就兩處都要補，刪掉就兩處都改說明，所以合成一張。

### Steps to Reproduce／重現步驟

1. 兩個 Editor（A、B）連上同一台伺服器，會話已選定 A。
2. 讀 `unity-local` 任一工具的參數定義，例如 `read_console`。
3. 呼叫工具時帶 `unity_instance="B 的 Name@hash"`。
4. 接著讀 `mcpforunity://editor/state`。

### Expected／預期行為

伺服器給代理的說明寫「pass unity_instance as a parameter on any individual tool call to route just that call」（文件，`Server/src/main.py` instructions）。第 2 步應看得到 `unity_instance` 參數；第 4 步讀到的狀態應能對應到第 3 步打的那台，或說明明寫 resource 只看會話選定的實例。

### Actual／實際行為

- 第 2 步：工具參數定義沒有 `unity_instance`，而且 `additionalProperties: false`（本對話載入的 `read_console`、`set_active_instance` 定義實際觀察）。伺服器端靠中介層在參數驗證前把它拿掉（`Server/src/transport/unity_instance_middleware.py:337-350`），但客戶端或模型可能根本不送，或被客戶端擋下。
- 第 4 步：resource 讀取沒有參數，逐次指定對它不生效（同檔 `:338-339` 註解寫明）。讀到的是 A 的狀態，代理可能拿 A 的就緒狀態判斷 B。說明沒有提到這個限制。

### 已排除的假設

無可列。

### Additional Context／補充資訊

- resource 註冊程式已支援 URI 模板（`Server/src/services/resources/__init__.py:75`），改成 `{?unity_instance}` 在技術上可行，但所有 resource URI 都要改。
- 在每個工具參數定義加 `unity_instance` 會擴大每個工具的參數面，要和專案「Keep Tools Focused」原則權衡。
