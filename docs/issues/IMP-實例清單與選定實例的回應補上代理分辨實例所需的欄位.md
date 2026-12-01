---
uid: 5f4dfc27
type: improvement
priority: P2
reporter: "代理（家用機）"
date: 2026-12-01
status: open
upstream-ref: []
parent: ""
blocked-by: []
done-by:
  - "decision: 只補說明文字與回應欄位，或另讓 set_active_instance 接受主機加路徑作為選擇條件"
relations:
  - "[ADR-HTTP遠端以機器識別區分實例並分欄呈現主機與專案](../adr/ADR-HTTP遠端以機器識別區分實例並分欄呈現主機與專案.md)（uid: 3fc04572）：ADR 已把主機、路徑、專案 GUID 分欄，但欄位語意沒有傳到代理看得到的地方"
---

## [伺服器實例選擇] 實例清單與選定實例的回應補上代理分辨實例所需的欄位

### Current Behavior／目前行為

- 實例清單 resource 對代理的描述只有「Lists all running Unity Editor instances with their details.」（`Server/src/services/resources/unity_instances.py:13-17`）。欄位說明寫在函式 docstring，不會傳給代理。代理不知道 HTTP Remote 範圍下 `hash` 不是專案雜湊，也不知道 `project_guid`、`same_project` 的意思。
- `connected_at` 會被心跳更新，實際上是最後一次心跳時間；registry 另有 `registered_at`（`Server/src/transport/plugin_registry.py:22`）沒有外露。
- `set_active_instance` 成功時只回「Active instance set to <Name@hash>」，不回主機與路徑（`Server/src/services/tools/set_active_instance.py:150-157`），代理無法回頭核對選到的是哪台、哪個資料夾。
- 需要選擇實例的錯誤只列 `Name@hash`（`Server/src/transport/plugin_hub.py:96-114`）。同名實例（例如多棵 worktree，或兩台主機同名專案）時，代理容易照字面挑一個。
- 伺服器說明的範例 `unity_instance="abc" for a hash prefix` 鼓勵用極短前綴；說明也沒叫代理用 `host` 與 `path` 分辨同名實例。
- `session_id` 出現在清單裡卻沒說明；網域重載後它會變，代理可能拿它當識別。

### Desired Behavior／期望行為

代理只讀實例清單、選定回應與錯誤訊息，就能分辨同名實例並核對選對了沒有：欄位語意寫進 resource 描述；選定成功與錯誤訊息附上主機與路徑；`connected_at` 改名或補上真正的註冊時間。

### Motivation／動機

ADR 把主機、路徑分欄是為了讓代理不再打錯機器；欄位語意沒有傳到代理看得到的地方，分欄的效果就打了折扣。對照組：`refresh_unity` 的錯誤訊息（`Server/src/services/tools/refresh_unity.py:244-258`）已附上可用實例與「可能連到別台伺服器」的提示。描述變長會佔代理上下文，補多少要權衡。
