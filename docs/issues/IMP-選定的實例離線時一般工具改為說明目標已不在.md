---
uid: 8889b72e
type: improvement
priority: P2
reporter: "代理（家用機）"
date: 2026-12-01
status: open
upstream-ref: []
parent: ""
blocked-by: []
done-by:
  - "decision: 找不到目標且有其他實例在線時立即回報並列出可用實例（保留短暫等待避開網域重載），或等待逾時後清除選定"
relations:
  - "[ADR-HTTP遠端以機器識別區分實例並分欄呈現主機與專案](../adr/ADR-HTTP遠端以機器識別區分實例並分欄呈現主機與專案.md)（uid: 3fc04572）：Neutral 段只提到硬體更換會改識別，沒提改電腦名與切換範圍"
---

## [伺服器實例選擇] 選定的實例離線時，一般工具改為說明目標已不在

### Current Behavior／目前行為

會話選定的實例不在線時，一般工具帶著目標雜湊等待最多 20 秒（`Server/src/transport/plugin_hub.py:916-1016`），之後只回「Unity session not available; please retry」與 `hint: retry`（`:869-875, 1044-1050`）。回覆不說是哪個實例、不說它已經不在，也不列其他在線實例；選定不會被清除。代理會一直重試。

會讓選定目標「消失」的情況不只關閉 Editor：

- 改電腦名：HTTP Remote 範圍的機器識別含電腦名（`MCPForUnity/Editor/Helpers/ProjectIdentityUtility.cs:241-243`），路由鍵跟著變，舊的 `Name@hash` 失效。
- 切換 Local／Remote 範圍：只有 Remote 範圍混入機器識別（同檔 `:96-99`），切換就換 id。
- 升級到改變識別算法的套件版本。

### Desired Behavior／期望行為

目標不在線時，回覆講出目標 id，說明它目前不在，並列出在線的實例，讓代理能改選或回報使用者。網域重載期間實例會短暫離線，仍要保留短暫等待避免誤判。

### Motivation／動機

`refresh_unity` 已修過同一個問題（`Server/src/services/tools/refresh_unity.py:244-258`），其他工具還是舊行為。代理照 `hint: retry` 重試只會浪費時間，而且看不出要換實例。
