# 工作區設定（ai-project.json）

`ai-project.json` 放在**你選進控制台的那個根目錄**。可選：沒有它時，控制台會掃描專案檔（`.csproj`、`package.json`、`pyproject.toml`、`go.mod`、`Cargo.toml`、`pom.xml` 等）與 `launchSettings.json` 推服務。下列情況請補清單：

- 根目錄本身幾乎沒有專案（薄工作區），真正的產品線在隔壁資料夾
- 掃描到的服務名稱、port、健康檢查不對
- 要固定啟動順序、預設前端，或宣告服務啟動相依（`dependsOn`）
- 資料庫跑在本機 Podman 虛擬機，希望測試或啟動前就知道機器沒開
- 要把 GitHub／部署設定跟倉一起走

完整範例：[`schema/ai-project.example.json`](../../schema/ai-project.example.json)。

```powershell
Copy-Item schema/ai-project.example.json .\ai-project.json
```

（在工作區根執行；範例檔在控制台倉庫裡，請依實際路徑調整。）

## 產品線（多倉）

薄工作區請加 `productLines`，控制台才會去掃隔壁目錄，並在「專案」頁依線分組：

```json
"productLines": [
  { "id": "ledger", "label": "Ledger", "root": "../FHIR-ProfileServer" },
  { "id": "weave", "label": "Weave", "root": "../AI_EZIE" }
]
```

`root` 相對於工作區根。也可用 `product_lines`、`scanRoots`。

未寫 `productLines` 時，若 `services[].project` 指向 `../某倉/...`，會推斷該倉為一條產品線。

## 服務

`services` 有內容時，**預設以清單為準**，不再只靠掃描結果當服務列。

若只要**多一個群組**（例如桌面控制台），掃描到的 API／Web 仍要留著，加 `"mergeScanServices": true`（也可用 `merge_scan_services`／`mergeScan`）。清單列會覆寫同路徑的掃描項（可改 `label`／`group`），其餘掃描結果照舊。

`scanProjects` 與 `services` **不是互斥**：不寫或 `true` 時專案頁仍掃專案檔。只有要關掉專案掃描時才設 `"scanProjects": false`（也可用 `scan_projects`／`scan`）；專案頁會變空，編譯過期項目也不再列那些專案。

| 欄位 | 必填 | 說明 |
|------|------|------|
| `project` | 是 | 相對路徑，指向專案目錄、`.csproj`（副檔名可省略）、`package.json` 所在目錄，或 Python 控制台腳本（`.py`；Windows 以 `py -3` 啟動） |
| `id` | 否 | 穩定識別；空白則由名稱產生 |
| `label` | 否 | 畫面上的名稱 |
| `description` | 否 | 服務列名稱旁的一句用途。沒寫則用該專案掃到的用途（見下方「專案用途」） |
| `port` | 否 | 顯示與推斷健康檢查用 |
| `health` | 否 | 健康檢查。HTTP URL；或桌面程式用 `mutex:Local\Name`、`tcp:17888`。空白且有 port 時預設 `http://127.0.0.1:{port}/health` |
| `openUrl` | 否 | 「開啟」用的瀏覽器網址 |
| `aspnetUrls` | 否 | 傳給 ASP.NET 的 `ASPNETCORE_URLS`（也可用 `urls`） |
| `group` | 否 | 左側分組標題。可用 `Lab/HL7` 表示次群組（`/` 分段，也接受 `\`）。未寫斜線則先當單層；若同一群組裡有兩種以上共用名稱開頭（例如兩個 HL7…、兩個 SFTP…），畫面會自動拆次群組。掃描預設取路徑第一層；尾端資料夾是 `Api`／`Client` 時改為 `第一層/API`、`第一層/Client`。要固定層級請寫路徑 |
| `hostedBy` | 否 | 掛在另一個服務的 id 上，不單獨啟動 |
| `preStart` | 否 | 相對工作區根的腳本；也可用 `ensure`。啟動該服務前先跑，失敗則不起行程。**禁止**用來啟動另一條產品線。依副檔名分流：`.py` 用 `py -3`／`python`／`python3`；`.ps1` 用 powershell／pwsh；`.sh` 用 bash |
| `dependsOn` | 否 | 另一個行程的啟動相依（見下方）。與 `hostedBy` 不同。**開啟**與**啟動**都會先起相依 |
| `ready` | 否 | 等就緒用的 URL；空白則用 `health`。跨線相依請用這個，不要只看 port 占用 |
| `readyTimeoutMs` | 否 | 等就緒逾時毫秒；空白預設 180000 |

## 群組說明（groups）

可選。頂層服務群組名稱旁顯示一句話，方便辨識（例如 Clinic vs Solution）：

```json
"groups": [
  { "id": "Clinic", "description": "第一線臨床畫面（櫃檯／個案工作區）" },
  { "id": "Solution", "description": "可換端點的工具與中介（含 EHR Launch／抽審）" }
]
```

也可用 `serviceGroups`／`service_groups`。`id`（或 `name`／`key`）對齊 `services[].group` 的頂層段或 `群組/次群組` 全路徑；`description`（或 `label`／`summary`）為短說明。未宣告的群組不顯示說明。

## 只改群組（groupOverrides）

掃描結果的 port、健康檢查與開啟網址要留著，只改左側群組時用這個，不要為了改群組再寫一筆會整列覆寫的 `services`。

```json
"groupOverrides": [
  { "path": "LongTermCare.NursingHome.Frontend", "group": "產品前端/護理之家" }
]
```

`path` 對齊專案相對路徑（`.csproj` 可省略）。也可用 `project`、`group_overrides`。路徑較長者優先。`group` 可用 `產品前端/護理之家` 做出次群組。尚未建立的產品不會出現在服務列。同路徑若 `services` 已寫 `group`，那一列仍以清單整筆為準。

## 專案用途（所有專案）

可啟動服務與函式庫、測試專案都要有一句產品功能描述。不必每個都寫進清單：掃描會從專案檔擷取。

| 來源（先寫的贏） | 欄位 |
|------------------|------|
| 工作區 `ai-project.json` 的 `projects` | `path`（或 `project`）＋ `description`。也可用物件：`"projects": { "src/Foo": "一句用途" }` |
| 專案檔 | .NET：`<Description>`，沒有則 `<PackageDescription>` |
| 套件清單 | `package.json`、`pyproject.toml`、`Cargo.toml`、`pom.xml` 的 description。沒有這個欄、或檔案超過 1MB，就留空，不繼續把檔讀完，也不讀 README |

```json
"projects": [
  { "path": "src/Demo.Core", "description": "核心領域模型" }
]
```

開啟或重新掃描工作區時，控制台把目前掃到的用途寫成 `.ai_project/product-purposes.md`。這份是給人眼與 Agent 對照的快照，下次會覆寫；要改用途請改上面的權威來源，不要手改這份檔。

## 啟動相依（dependsOn）

三層分工，不要混：

| 誰 | 做什麼 | 不做什麼 |
|----|--------|----------|
| **AI_Project 控制台**（0.6.6+） | 解析 `dependsOn`、先起相依、等 `ready`、循環檢查、略過可選相依 | 不把「先起誰」寫死在程式裡 |
| **工作區 `ai-project.json`** | 只宣告誰依誰 | 不改各倉應用程式碼 |
| **各應用** | 維持獨立可開；連不上就說清楚 | 不要在程式裡啟動其他服務（禁止 `dotnet run` 另一條產品線） |

相依是本機編排，不是編譯相依。寫在清單裡，由控制台先起、等到就緒，再起自己。

```json
"dependsOn": ["lab-api"]
```

字串＝硬相依：沒起來就不要起自己（例如 Lab Web → API）。

```json
"dependsOn": [{ "id": "fhir-host", "optional": true }]
```

`optional: true`＝軟相依：本機預設先起；使用者要接外部服務時可略過（服務列「啟動」或「開啟」按住 Alt 略過可選相依；「啟動」按住 Shift 只起自己）。

控制台會遞迴展開、偵測循環、把 `hostedBy` 別名解析成真正宿主。不要把這種跨線關係寫進 `startOrder` 或 `preStart`。

**開啟**（有 `openUrl`）：先對目標跑與啟動相同的相依展開與就緒等待，成功後再開瀏覽器；硬相依失敗則不開 URL。

## 執行環境（Podman 虛擬機）

資料庫若由本機 Podman 虛擬機提供，在清單宣告。控制台會查三層：`podman` 在不在、具名 machine 是否 Running、機器已開之後容器與埠。啟動列出現 **Podman** 按鈕（已啟動，或錯誤筆數與提示），摘要列與環境體會顯示同一句結果。**不會**在開啟工作區或輪詢時自動 `podman machine start`。

編譯（含「編譯過期項目」）不看這層。`requiredBy` 含 `test` 時，「跑測試」在進 `dotnet test` 之前就拒絕。`requiredBy` 裡的服務 id，啟動（含先展開的 `dependsOn`）、重啟與開啟會先拒絕。沒被點名的服務仍可啟動。

```json
"runtimes": [
  { "id": "podman", "kind": "podman-machine", "machine": "podman-machine-default" }
],
"datastores": [
  {
    "id": "company-db",
    "label": "公司工作區 PostgreSQL",
    "runtime": "podman",
    "container": "company-db",
    "port": 5432,
    "requiredBy": ["test", "company-web"]
  }
]
```

| 欄位 | 說明 |
|------|------|
| `runtimes[].id` | 穩定識別。`datastores[].runtime` 指這裡 |
| `kind` | 目前只探測 `podman-machine`（也接受 `podman_machine`）。空白時用這個 |
| `machine` | `podman machine list` 裡的名稱。也可用 `name`。空白時用 `podman-machine-default` |
| `datastores[].container` | `podman ps` 裡的容器名。機器已啟動才查 |
| `start` | 環境體檢裡這一列的指令（也可用 `command` 或 `ensure`）。空白時是 `podman start 容器名`。不要跟虛擬機那一列寫成同一句 `podman machine start` |
| `port` | 機器與容器都就緒後，再看 `127.0.0.1` 這個埠接不接受連線 |
| `requiredBy` | `test`（或 `tests`）擋跑測試；其餘字串是服務 id。也可用 `required_by`。空白則只顯示、不擋動作 |

虛擬機沒起來時，句子是「Podman 虛擬機未啟動：機器名」（命令不在、機器不存在、啟動中會各用不同句子）。那一列的指令是 `podman machine start 機器名`。資料庫列即使因為虛擬機沒開而還沒查容器，指令仍是啟動該資料庫（`start`／`ensure`／`command`，或 `podman start 容器名`），不會再抄一次虛擬機指令。虛擬機已啟動但容器或埠還沒好，才是「虛擬機已啟動，資料庫未就緒：標籤」。沒有這兩段宣告時，控制台不查 Podman。

## 啟動順序與前端

```json
"startOrder": ["hub-api", "hub-web", "platform-host"],
"frontend": "hub-web"
```

`startOrder` 裡的 id 要對得上 `services[].id`。`frontend` 是「開啟前端」的預設項。`startOrder` 只影響工具列「啟動全部」的偏好順序，不要拿來表達跨線相依（用 `dependsOn`）。

## GitHub 與部署

可與畫面「GitHub 設定」「部署設定」互相寫入。結構見範例檔的 `github`、`deploy`、`gcp`、`onprem`、`azure`、`machine`。`github.host`／`github.kind` 指定認證對象（公開 GitHub 或企業主機）。使用者操作見 [GitHub](../user/github.md)、[部署](../user/deploy.md)、[需求工作台](../user/intake.md)。

`deploy.target` 為 `machine` 時，服務留在這台電腦並對區網或網際網路開放。`machine.bind` 是監聽位址（`0.0.0.0` 或區網 IP），`machine.port` 可空白並沿用服務自己的埠，`machine.openUrl` 是別人連進來的網址。這三欄都不要填 localhost。

## 文件根目錄

文件頁與 MCP 的 `list_docs`／`read_doc` 預設讀專案根下的 `docs/`（也認 `Docs/`）。文件不在這個資料夾時，在 `ai-project.json` 加相對路徑：

```json
"docsRoot": "DocsLibrary"
```

也接受 `docs_root`。路徑必須在專案內，不能是絕對路徑或 `..`。空白或 `docs` 表示沿用預設。控制台 **文件 → 設定文件根目錄…**（或文件頁的 **設定根目錄**）會把這欄寫回 `ai-project.json`。這是改文件對應哪個資料夾，不是用檔案總管打開 `docs/`。

## 執行期目錄

選定專案根下會出現 `.ai_project/`：

| 子目錄／檔 | 用途 |
|------------|------|
| `logs/` | 各服務輸出 |
| `pids/` | 行程紀錄 |
| `build-reports/` | 編譯成功／失敗報告 |
| `uat-reports/` | UAT 截圖 |
| `agent-prompts/` | 求救提示備份 |
| `product-purposes.md` | 開啟／重掃時產生的各專案用途清單 |
| `mcp-audit.jsonl` | MCP 對帳 |
| `mcp-policy.json` | 專案級工具權限（可選） |

這些是本機執行期資料，通常不要提交（視團隊 `.gitignore` 而定）。`ai-project.json` 本身則適合進版控，作為團隊採用控制台的證據。

## 改完清單之後

工作區已開啟時，按專案列 **重新掃描**（不必關閉再開）。環境體檢會顯示 `manifest: ai-project.json 已載入` 與服務列表。
