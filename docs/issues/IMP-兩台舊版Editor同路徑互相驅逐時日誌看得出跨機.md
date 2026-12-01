---
uid: f95b4d5b
type: improvement
priority: P3
reporter: "代理（家用機）"
date: 2026-12-01
status: open
upstream-ref: []
parent: ""
blocked-by: []
done-by:
  - "decision: ADR 原本接受記成 INFO，是否改判；改的話選雙方標籤都缺時改記 WARNING，或比對專案路徑與連線來源輔助判斷"
relations:
  - "[ADR-HTTP遠端以機器識別區分實例並分欄呈現主機與專案](../adr/ADR-HTTP遠端以機器識別區分實例並分欄呈現主機與專案.md)（uid: 3fc04572）：本項是該 ADR 刻意接受的取捨"
---

## [伺服器實例註冊] 兩台舊版 Editor 同路徑互相驅逐時，日誌看得出可能是跨機

### Current Behavior／目前行為

舊版套件不送主機標籤，路由鍵只有路徑雜湊。兩台舊版 Editor 的專案路徑相同時仍會互相驅逐；因為雙方標籤都是 None，伺服器記成 INFO 的「reconnect」（`Server/src/transport/plugin_hub.py:499-505`），和同一台網域重載後重新註冊無法區分。代理選定的 id 會跟著輪流指到不同機器，這正是 ADR 原本要解的打錯機器問題。

### Desired Behavior／期望行為

雙方都沒有主機標籤、無法判定是否同一台時，日誌讓人看得出「可能是不同機器互相驅逐」，例如改記 WARNING 並附說明。

### Motivation／動機

只要還有舊版套件在跑，跨機互逐就會發生，而目前日誌把它偽裝成正常重連。用連線來源位址判斷在容器內不可靠（ADR 已提過），所以只靠日誌等級與說明也許就夠。
