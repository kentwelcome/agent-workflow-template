# 如何管理智慧體團隊

[English](agent-team-guide.md) | 繁體中文 · [回到 README](../README.zh-TW.md)

你負責目標、產品決策與授權；智慧體依專案準則處理操作細節。下面的例句是對話提示，不是 CLI 命令，也不會因為照著說就取得工具或權限。

## 1. 導入 template，再選擇是否使用團隊

在目標專案開啟智慧體對話。將下列位置換成智慧體實際可存取、且已獲准讀取的 template 本機 checkout 路徑或 repo URL；不要原樣貼上佔位文字。

```text
請將［可存取的 template 位置］的 template 導入目前專案。
閱讀它的導入指引，再問我要選擇不使用團隊、Agent Dev Team，還是 Spacedock。
```

智慧體應先讀取並保留既有指引、workflow、經驗紀錄及 README 語言，再問一次團隊選擇。你可以簡短回答：

| 選擇 | 回覆範例 | 導入結果 |
| --- | --- | --- |
| 不使用團隊 | 「不使用團隊。」 | 保留共用準則、`architecture.md` 與 tracker 設定；不新增團隊文件或綁定，也不安裝、啟動團隊。 |
| Agent Dev Team | 「只準備 Agent Dev Team。」 | 準備一位 Lead、最多一位同時工作的實作 Worker，以及由 Reviewer 進行 independent review 所需的指引。 |
| Spacedock | 「只準備 Spacedock。」 | 準備原生 workflow 文件，檢查已安裝版本的相容性與前提，不啟動 workflow。 |

選擇不使用團隊，不會默默移除專案既有的團隊；若有衝突，智慧體應提出遷移決策。選擇團隊也只授權準備，不授權安裝、啟動 worker、Git 初始化或遠端寫入。Tracker 尚未選定時，智慧體會詢問；建立遠端資源仍需另行授權。

智慧體應依 repo 證據完成可做的準備，再回報變更、缺少的前提與下一步。它只需詢問無法從專案取得的決策或權限，不應要求你重填所有設定。詳見[導入規則](../guidelines/agent-teams.md)。

來源 template 的版本記錄於 [VERSION](../VERSION)；目前的 `0.1.0` baseline 尚未建立 tag，也尚未 release。導入通過完整驗證後，智慧體才在目標 `AGENTS.md` 或其連結的導入紀錄中，記下來源 repo、來源版本、完整且不可變的 commit SHA、調整過的路徑或區段，以及刻意保留的差異。來源版本必須與該 SHA 下的 `VERSION` 相符。若有來源 tag，須解析成完整 SHA；不可替尚未 commit 的內容編造來源 revision。

智慧體最後才在目標根目錄 `.agent-workflow-template-version` 寫入純來源版本號及換行，不改動 app 的 `VERSION` 或 package 版本。若缺少來源證據或尚未完成驗證，導入仍未完成，須明確列出待處理事項。詳見 [template 更新準則](../guidelines/template-updates.md)。

## 2. 用 Task Garden 試一批小工作

**Task Garden** 是虛構的既有待辦事項 app。使用 scratch repo 與你選定的既有 GitHub Project 或 Linear project。以下是需求示例，不是已執行紀錄，也不是真正的 issue ID。

| Issue 名稱 | 驗收條件 | 準備狀態 |
| --- | --- | --- |
| Reject empty task titles | 空字串或只有空白的標題無法送出；顯示說明訊息；不建立事項；有效標題仍能使用。 | 可規劃。 |
| Filter completed tasks | 可切換是否顯示已完成事項；結果符合維護者決定的初始顯示方式，未完成事項不受影響。 | 初始是否顯示已完成事項尚未決定，維持 blocked。 |
| Document keyboard shortcuts | 文件列出 app 實際已有的快捷鍵與作用；不新增快捷鍵功能。 | 可獨立處理；先查實際行為，查不到就回報。 |

執行前，先將需求對應到 tracker 中符合內容的實際 issues；若需新建，先另外授權建立並加入所選 project。取得真正的 URL／ID，並確認目前需求與工作佇列後，才用它們規劃執行。Filter 等待決策，不必阻擋另外兩項；補上決策也不代表自動授權執行。

## 3. 先請 Agent Dev Team 提案，再批准有限範圍

> 請規劃［實際 issue 連結］的工作。Filter 維持 blocked。

Lead 應提出一份可供 review 的有限方案。方案要列出目的、選定工作與排除範圍、實際 host／repo／tracker，以及允許的操作與檢查，並說明 independent review 與人工驗收安排。也要列出預估總成本、試跑次數、具體額度、時間與重試限制、到期時間、控制方式及停止條件。Worker、reviewer 與付費資源都要計入；能力或成本無法確認時，先報告阻礙。你不必在提示中逐項重述 [Agent Dev Team runbook](../teams/agent-dev/README.md) 的欄位。

確認方案後，可以說：

> 只批准［剛才呈現的方案名稱／版本］，限［實際 issue 連結］及其中列出的操作、成本與額度。

這只批准眼前明確列出的方案，不涵蓋尚未解決的設定或未列出的效果。選團隊、可讀 tracker、工具可用或「做到好」都不能代替執行授權；方案變動或超出限制時，lead 必須停下相關動作，提出需要你決定的事項。

### 選用：透過 lead-development 委派

若專案已導入 [lead-development 入口](../guidelines/agent-teams.md#optional-lead-development-entry)，可以在一句要求中指明範圍。可攜的用法是請智慧體讀取導入後的 skill。只有在智慧體已記錄你的 host 註冊經過驗證時，才改用 `/lead-development`。

| 範圍 | 你可以說 |
| --- | --- |
| 單一 issue | 「請讀取［導入後的 skill 路徑］，主導［實際 issue 連結］的開發。不要 commit 或 push。」 |
| 明確的一組 issues | 「請讀取［導入後的 skill 路徑］，只主導［issue 連結 A］與［issue 連結 B］的開發。」 |
| Milestone | 「請讀取［導入後的 skill 路徑］，主導［tracker project］中［milestone 名稱］milestone 的開發。」 |
| 只討論 | 「請依［導入後的 skill 路徑］說明你會如何拆分［milestone 名稱］。不要開始工作，也不要修改 tracker。」 |

Lead 會先確認確切範圍。單一 issue 就只處理該 issue。明確列出的一組 issues 不會自動納入範圍外的 dependencies；這些 dependencies 會以阻礙的形式保持可見。Milestone 則要讀取完整的成員清單。名稱必須完全相符或唯一相符：`S7` 絕不會選到 `S70`；有多個符合項目時，lead 會先詢問，不會猜測。只討論的要求不會啟動 worker，也不會做任何變更。

使用 Agent Dev Team 時，這個入口沿用上述 runbook 與限制；使用 Spacedock 時，則改用第 6 節的原生入口程序。Lead 只沿用目前仍適用的批准；否則會在開始工作前詢問一次有限方案。每個交付動作仍須分別提出要求。每輪工作結束時，lead 依 [retrospective 準則](../guidelines/retrospectives.md)記錄 findings 與尚未完成的承諾；未經你批准，不會修改專案的治理政策。

## 4. 用短句管理團隊

透過已確認、能驗證你身分的對話或 host 控制管道，對目前的 lead 提出要求。這些是操作意圖，不是通用指令；智慧體依已綁定的 host 工具與 runbook 處理細節。

| 目的 | 你可以說 |
| --- | --- |
| 看狀態 | 「目前進度如何？有哪些證據、阻礙與剩餘額度？」 |
| 調整優先順序 | 「下一個先做快捷鍵文件，別中斷目前工作。」 |
| 暫停 | 「先暫停，不要再指派或交付新工作。」 |
| 停止 | 「停止目前工作，保留檔案，告訴我是否已確認停止。」 |
| 繼續 | 「先核對狀態，再在有效授權與剩餘額度內繼續。」 |
| 中斷後復原 | 「先核對上次中斷的工作，不要啟動替代 worker 或重送未確定的動作。」 |
| 要求 review | 「請對目前固定的 candidate 安排 independent review，列出驗收證據與缺口。」 |

Pause 不是即時 kill：送出要求、lead 確認、worker 真正停止是不同狀態。Resume 前要核對有效授權、ownership、sessions、candidate 與未確定的效果；換 session 不會重設費用或延長期限。舊 worker 是否停止仍不明時，不可啟動替代者。看板移卡也不會授予權限。

## 5. 先 review，再分別授權交付

Lead 應提供固定 candidate、驗收對照、實際檢查結果、independent review 結論與 findings 處理情形。沒有 commit 許可時，可用含相關未追蹤檔案的不可變 diff／snapshot 辨識 candidate，不必先 commit。

Task Garden 要有空白標題不會建立事項的證據，快捷鍵文件也必須符合現有 app。缺少 UI 或人工驗收時，應保留缺口；檢查通過、merge 或看板顯示 Done 都不等於驗收完成。

以下每句都是獨立示例。將佔位文字換成眼前已呈現、已確認的 candidate 與目標，只授權你現在要做的一步：

- Commit：「對［已 review 的 candidate］建立符合專案 DCO 規則、附有 DCO sign-off 的 commit，先不要 push。」
- Push：「將［已確認的 commit］push 到［實際 remote／branch］，不要建立 PR。」
- 建立 PR：「從［實際來源 branch／commit］向［實際目標 branch］建立 PR，不要 merge。」
- Merge：「先確認要求的 checks 與 review 仍有效，再 merge［實際 PR 及已 review 的 head revision］。」

「看起來不錯」、一般管理提示或 gate 通過，都不能取代交付授權。每一步前仍須重新核對需求、candidate、證據與有效授權；有變更就重新判斷受影響的檢查與 review。關閉 issues 仍需驗收證據或明確的取消決策，以及 tracker 寫入許可；release 與 deployment 不包含在以上示例中。

## 6. 改用 Spacedock 時

Spacedock 使用原生 first officer、workflow、階段報告與人工 gate，不套用 Agent Dev Team 的持續看板循環或執行紀錄。先核對沒有重疊的 active work；需要切換時，明確決定遷移方式。Tracker 目前只作人工規劃用途，自動整合仍是未來工作。

| 目的 | 你可以說 |
| --- | --- |
| 只準備 | 「請依 Spacedock 指引準備原生 workflow 文件，先不要啟動。」 |
| 執行前提案 | 「請針對［實際 issue 連結］提出原生 workflow 方案，filter 維持 blocked，先不要執行。」 |
| 看狀態 | 「請回報［實際 workflow］的原生狀態與目前 gate。」 |
| 要求修改 | 「這個 gate candidate 需要 rework：［要修正的內容］。」 |
| 批准 gate | 「批准剛才呈現的固定 gate candidate，只進入［明確的下一階段］。」 |
| 繼續 | 「先核對原生狀態與仍在執行的 worker，再在有效授權內繼續。」 |

智慧體應使用已安裝版本支援的實際入口，先說明並取得原生 state、Git、hooks、dispatch 或付費效果所需的授權。準備時不執行 commissioning 或 pilot；不要把「commission，但不要跑」當作準備模式，也不要發明通用 launcher。Gate 批准不等於 commit／push／PR／merge 許可；原生行為若與權限衝突，先解決再繼續。

## 7. 更新已導入的 template

使用實際可存取的來源 revision：

```text
請規劃將智慧體工作流程更新到［可存取的 template 版本或 revision］。
從該 template 讀取更新指引，不是從目前專案讀取。
先列出變更與衝突供 review，不要直接套用。
```

智慧體應比對新舊來源的確切 revision，以及專案本身的調整。版本標記記錄的是 baseline，不代表內容與來源逐位元組相同。缺少 baseline 證據時應先釐清，不可猜測。更新須保留專案指引、架構、經驗紀錄、語言、權限，以及選定的團隊或不使用團隊的決定；不會默默切換團隊，也不會因為上游沒有某段專案程式碼就將其刪除。

只在專案權限內套用已 review 的範圍。通過完整驗證後才更新來源紀錄，並最後寫入版本標記。若驗證失敗，保留舊標記並回報待處理事項。[更新準則](../guidelines/template-updates.md)留在 template repo，不要複製到你的專案；需要更新時，智慧體再從選定的新 template 讀取。這不是自動更新器，也不授予 commit、push、release、安裝或啟動團隊的權限。
