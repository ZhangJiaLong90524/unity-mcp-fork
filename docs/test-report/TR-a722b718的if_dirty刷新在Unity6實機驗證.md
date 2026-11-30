---
uid: 54d7f578
date: 2026-11-30
status: in-progress
attention: 要你決定
verified-by: "代理（家用機）"
environment: "Windows 11 Pro、Unity 6000.4.3f1、Boss Room 範例專案、MCP for Unity 套件以 git 參照釘選在 fork 提交 a722b7182d9a00cd71f9717b9db3f520d0aa96a4（packages-lock.json 實際解析值）、MCP for Unity 伺服器（本機容器，從 a722b718 建置，HTTP 遠端傳輸）"
relations:
  - "被驗證的修正：提交 9e138153「fix(refresh_unity): import only changed assets when mode is if_dirty」，經 a722b718 合進 develop"
---

## a722b718 的 `if_dirty` 刷新在 Unity 6 的實機驗證 測試報告

> **修正本身通過，另有一項範圍外未通過。** a722b718 的套件在 Unity 6000.4.3f1 編譯沒有錯誤；預設 `if_dirty` 的 `refresh_unity` 不發出 `ForceUpdate`，改一個資產只匯入該檔，資產庫刷新 0.007–0.207 秒。這是這個修正第一次在 Unity 6 上編譯與執行。Editor 開啟後沒有自動連上 MCP 伺服器，要手動按 Connect；這不在 a722b718 的修正範圍內。
>
> **要你做的：** 看一眼下方日誌節錄能不能支持判定；決定「沒有自動連線」要不要登記缺陷另查。

| 驗收項 | 判定 | 依據 |
|------|------|------|
| `packages-lock.json` 解析到 a722b718 | 通過 | [端到端測試](#端到端測試unity-6-專案上的-scopeall-刷新) |
| 套件在 Unity 6000.4.3f1 編譯沒有錯誤 | 通過 | [端到端測試](#端到端測試unity-6-專案上的-scopeall-刷新) |
| `if_dirty` 不發出 `ForceUpdate`，只匯入變動的資產 | 通過 | 節錄一 |
| 正控制：`force` 發出 `ForceUpdate`，日誌分得出兩種模式 | 通過 | 節錄一 |
| Editor 連上伺服器（手動按 Connect 後） | 通過 | [端到端測試](#端到端測試unity-6-專案上的-scopeall-刷新) |
| Editor 開啟後自動連上伺服器 | 未通過 | 見下方「未通過項」 |

**殘餘風險：**

- 正控制只證明日誌分得出兩種模式，沒有證明成本差異。在這個專案與 Unity 版本上，`force` 也只匯入了改過的探針檔，耗時與 `if_dirty` 相當，所以「`if_dirty` 比 `force` 便宜」這一點在 Unity 6 上沒有量到。修正的判定依據是日誌的發起方式，不是耗時。
- 每種情況只跑一次，改動只有一個非腳本的文字資產。

---

以下是紀錄面：驗證範圍、證據與原始輸出。審查時不必讀，要查某一項的依據時再往下看。

### 驗證對象與範圍

- 被驗證的變更：develop 合併提交 a722b718。修正本體是提交 9e138153 的 `MCPForUnity/Editor/Tools/RefreshUnity.cs`：`if_dirty` 只傳 `ImportAssetOptions.ForceSynchronousImport`，`force` 另加 `ForceUpdate`。
- 驗收依據：fork 內沒有需求或設計文件。需求來自修正提交本身；Unity 2021.3 大型專案的同項驗證另有紀錄，不在本 repo。
- 選定的測試組合：在 Unity 6 專案上做端到端驗證，連同 `force` 正控制；使用者在交接時選定。測試做法沿用 Unity 2021.3 那次驗證。
- **未涵蓋**：
  - C# 單元測試：這個修正沒有 Unity EditMode 測試，使用者已決定驗證後另開工作補上。
  - `if_dirty` 與 `force` 的成本差異（見殘餘風險）。
  - 其他改動種類：新增或刪除 `.cs`、改 `.asmdef`、複製整包資料夾。
  - 帶 `compile='request'` 的組合。
  - 重複性：每種情況一次。
  - 伺服器端的兩項修正（提交 775123eb：沒有 plugin session 時重送一次；提交 bd364e38：`wait_for_ready=False` 不阻塞）：這次沒有刻意製造這兩種情況。
- 建議人工複驗：無。

### 證據

#### 端到端測試：Unity 6 專案上的 `scope='all'` 刷新

做法：Editor 經全機啟動閘門開啟。在 `Assets/` 新建一個暫用文字檔當探針，依下表順序呼叫 `refresh_unity(scope='all')`；除了 `force` 那一次，`mode` 都不帶，`compile` 都不帶。每次呼叫前改探針檔。以 Editor 日誌的 `Asset Pipeline Refresh` 行與匯入行判定。量完刪除探針檔與它的 `.meta`。

| 呼叫 | 日誌記錄的發起方式 | 資產庫刷新耗時 | 匯入的檔案 |
|------|------|------|------|
| `if_dirty`，新建探針檔後 | `RefreshV2(NoUpdateAssetOptions)` | 0.207 秒 | 探針檔 |
| `if_dirty`，沒有變更 | `RefreshV2(NoUpdateAssetOptions)` | 0.007 秒 | 無 |
| `if_dirty`，探針檔加一行後 | `RefreshV2(NoUpdateAssetOptions)` | 0.041 秒 | 探針檔 |
| `force`，探針檔再加一行後（正控制） | `RefreshV2(ForceUpdate)` | 0.036 秒 | 探針檔 |
| `if_dirty`，刪除探針檔後 | `RefreshV2(NoUpdateAssetOptions)` | 0.037 秒 | 無 |

節錄一（行號為日誌行號，只留判定所需的行，匯入行截短）：

```
$ Select-String Logs/Editor-20261130T202147.674+0800.log -Pattern 'Asset Pipeline Refresh|__a722b718_refresh_probe'
1085: Start importing Assets/__a722b718_refresh_probe.txt using Guid(a1848a4e...) (TextScriptImporter) ...
1086: Asset Pipeline Refresh (id=ee713320...): Total: 0.207 seconds - Initiated by RefreshV2(NoUpdateAssetOptions)
1093: Asset Pipeline Refresh (id=53f050a6...): Total: 0.007 seconds - Initiated by RefreshV2(NoUpdateAssetOptions)
1101: Start importing Assets/__a722b718_refresh_probe.txt using Guid(a1848a4e...) (TextScriptImporter) ...
1102: Asset Pipeline Refresh (id=90d4cc37...): Total: 0.041 seconds - Initiated by RefreshV2(NoUpdateAssetOptions)
1106: Start importing Assets/__a722b718_refresh_probe.txt using Guid(a1848a4e...) (TextScriptImporter) ...
1107: Asset Pipeline Refresh (id=42cd09c2...): Total: 0.036 seconds - Initiated by RefreshV2(ForceUpdate)
(刪除探針檔後) Asset Pipeline Refresh (id=6df22053...): Total: 0.037 seconds - Initiated by RefreshV2(NoUpdateAssetOptions)
```

整個會期 `RefreshV2(ForceUpdate)` 只有 1 筆，就是 `force` 那一次。

其他項的依據：

- 套件解析：開專案前 `packages-lock.json` 解析到 f9a3cb81，開啟後變成 `#a722b7182d9a00cd71f9717b9db3f520d0aa96a4`。
- 編譯：Editor 日誌 `error CS` 0 筆，`MCPForUnity.Runtime.dll` 與 `MCPForUnity.Editor.dll` 都有 `CopyFiles Library/ScriptAssemblies/...` 行。Console 錯誤 0 筆；先寫一筆 `Debug.LogError` 探針並讀回，確認錯誤等級讀得到，排除 Console 過濾器擋掉的可能。
- 連線：伺服器日誌 `Plugin registered: boss-room (65ffe94b160ae0bb) ... as session 18138813-...`、`Registered 37 tools`；實例清單出現該實例，`unity_version` 為 6000.4.3f1。

其他觀察：

- 每次 MCP 呼叫的往返約 2.4–2.7 秒，在工具呼叫兩側取時間戳量得，含工具本身的負擔。
- 開專案時套件從 f9a3cb81 換到 a722b718，觸發一次 `InitialRefreshV2(ForceSynchronousImport)`，66.0 秒。這是開專案時正常的初次匯入，不是 `refresh_unity` 發起的。
- 程式傳 `ForceSynchronousImport`，日誌記成 `NoUpdateAssetOptions`，與 Unity 2021.3 那次的觀察一致。
- 驗完以 `CloseMainWindow` 關閉 Editor。

### 未通過項與已登記缺陷

- Editor 開啟後自動連上伺服器：EditorPrefs 是 HTTP 遠端、`http://127.0.0.1:18080`、允許不安全 HTTP、`AutoStartOnLoad` 開啟，伺服器埠也有開放；但 Editor 就緒後超過 2 分鐘，實例清單一直是 0，伺服器與 Editor 日誌都沒有連線紀錄。使用者在 MCP for Unity 視窗按 Connect 後才連上。自動連線程式只在除錯等級記錄，這次除錯紀錄沒開，看不出是沒觸發還是失敗。尚未登記缺陷，等使用者決定。
