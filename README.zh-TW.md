# Agent Workflow Template

[English](README.md) | 繁體中文

供智慧體使用的 AI 輔助軟體開發準則。

## 用途與目前範圍

這個 template 提供新專案可採用的協作準則，包含 [Repository Guidelines](AGENTS.md)，以及分別成篇、供智慧體使用的準則。

這個 template 只包含文件，不含應用程式碼或 workflow engine。閱讀這些文件不需要 runtime、package manager 或智慧體平台。這個 repo 也未設定 build process、Test suite 或 CI pipeline。

目前的文件結構與責任邊界請見 [architecture.md](architecture.md)。

目前的 template 版本記錄於 [VERSION](VERSION)，變更記錄見 [CHANGELOG.md](CHANGELOG.md)。目前的 `0.3.0` baseline 尚未建立 tag，也尚未 release。版本檔案不代表已有 release 或 tag。

## 準則文件

| 工作類型 | Guide | 適用範圍 |
| --- | --- | --- |
| Planning | [Planning guidelines](guidelines/planning.md) | 任務拆解、dependencies、需求涵蓋範圍與驗證計畫 |
| Development | [Development guidelines](guidelines/development.md) | 範圍、架構、code patterns、QA、權限與 handoff |
| 技術決策 | [Architecture decision records](guidelines/architecture-decisions.md) | 研究、設計與實作階段的重要選擇、理由、核准依據及決策歷史 |
| Review | [Review guidelines](guidelines/review.md) | independent review、具體 findings 與處理方式 |
| Issues | [Issue guidelines](guidelines/issues.md) | 功能、bug reports、驗收條件與阻礙 |
| Retrospectives | [Retrospective guidelines](guidelines/retrospectives.md) | 以證據支持改善，並整理供日後工作使用的經驗 |
| Learning | [Project learning](LEARNING.md) | 可重用的經驗，以及每次 retrospective 的紀錄 |
| Agent teams | [Team adoption](guidelines/agent-teams.md) | 選擇不使用團隊、Agent Dev Team 或 Spacedock；選用團隊只會準備，不會啟動 |
| Template updates | [Template update guidelines](guidelines/template-updates.md) | 記錄導入來源，review 後續變更，不覆寫專案調整 |

## 工作原則

- 定義可觀察的成果，實作能完整解決問題的最小變更。
- 明確說明模組邊界、data flow、dependencies 與 state ownership。
- 驗證改動的行為，回報驗證證據及其限制。
- 區分阻擋交付的缺陷與非必要的建議，逐項記錄處理結果。
- 付費或使用模型的檢查由專案主動選用，與日常可重現的 CI 檢查分開。
- 每個交付步驟及每項對外操作都須取得授權；review 通過不等於可以 publish。
- 根據 retrospective 證據整理具體的經驗，並說明適用情境。

各專案可以調整這些預設原則。文件本身不會強制執行檢查或關卡，也不規定固定的 review 參與人數或覆蓋率門檻。

## 智慧體團隊操作指引

第一次管理智慧體團隊？請從[使用者操作指南](docs/agent-team-guide.zh-TW.md)開始，以待辦事項 app 為例，走過設定、review 到交付的流程。另有[英文版](docs/agent-team-guide.md)。

智慧體團隊是選用功能。選擇不使用團隊，仍可採用專案準則，不會新增團隊檔案或設定要求。

選擇 [Agent Dev Team](teams/agent-dev/README.md)，使用我們的 Lead／Worker／Reviewer 流程與 GitHub Projects 或 Linear 操作程序；或選擇 [Spacedock](teams/spacedock/README.md)，準備原生 workflow。這些是可重用的指引，不是已安裝的 orchestration engine。目標 host 上的運作與 provider 整合，仍須執行經授權的驗收情境，才能視為已驗證。

Spacedock 的 continuous execution 與自動化 board 整合仍屬未來工作。兩種團隊都適用專案層級的追蹤工具選擇規則。前置條件、專案設定與驗證邊界請依[導入準則](guidelines/agent-teams.md)處理。

已選定團隊的專案，也可以另外選用 [lead-development 入口](guidelines/agent-teams.md#optional-lead-development-entry)，依選定團隊的規則委派單一 issue、明確列出的一組 issues，或指定名稱的 milestone。可攜的用法是請智慧體讀取導入後的 skill。只有在已驗證 host 的註冊時，才使用 `/lead-development`。此 template 不會安裝任何指令。示例：

```text
請讀取［導入後的 skill 路徑］，主導［實際 issue 連結］的開發。不要 commit 或 push。
請讀取［導入後的 skill 路徑］，只主導［issue 連結 A］與［issue 連結 B］的開發。
請讀取［導入後的 skill 路徑］，主導［tracker project］中［milestone 名稱］milestone 的開發。
請依［導入後的 skill 路徑］說明你會如何拆分［milestone 名稱］。不要開始工作，也不要修改 tracker。
```

最後一句只是討論：不會啟動 worker，也不會做任何變更。呼叫入口不會略過團隊的前置條件，也不授予 commit、push、PR、merge、付費執行或 tracker 寫入的權限。

## 導入新專案

1. 檢查目標專案，並閱讀使用者提供的背景與需求。查閱既有指引、產品文件、原始碼、manifests 與 scripts，區分已實作的行為與規劃中的工作。
2. 以英文產生目標專案專屬的 `AGENTS.md`。不要複製此 template 的 `AGENTS.md`；其中描述的是這個 repo 的實際情況，不是目標專案的預設值。若目標專案已有該檔案，應保留既有指引，依目標專案與使用者需求更新內容。
3. 複製或整合專案適用的準則與 `LEARNING.md`，不可覆寫既有政策或經驗紀錄。排除 `guidelines/template-updates.md`：它保留在此 template repo，更新專案時再從選定的 template 來源 revision 讀取。不要複製 `.git`、本機設定、私人證據或 credentials。新專案的經驗區段應從空白開始，不要匯入其他專案的歷史紀錄。
4. 在專案自己的 README 加入準則連結，保留既有產品文件。依專案需求保留或調整政策，並在對應的準則中記錄政策變更。

   兩種語言的 README 只用來介紹此 template。導入時不要將它們複製到目標專案，也不要因此新增 README 翻譯。保留目標專案既有的 README 語言；若需建立 README，使用該專案選定的語言。
5. 與維護者確認權限邊界及 review 要求。不可沿用其他專案對 push、publish 或付費操作的授權。
6. 依[架構維護規則](guidelines/development.md#maintain-architecturemd)，建立或更新專案根目錄的 `architecture.md`，並從專案 README 與 `AGENTS.md` 加入連結。導入 [ADR 準則](guidelines/architecture-decisions.md#adoption-and-document-ownership)，保留既有決策紀錄與決策權限，並從 `AGENTS.md` 連結實際或預定的決策紀錄位置。只有出現符合條件的決策時才建立紀錄；不要複製其他專案的決策。
7. 依[追蹤工具設定規則](guidelines/issues.md#set-up-issue-tracking)設定 issue 追蹤：詢問要使用哪個 Linear project，或是否建立 GitHub Project board。保留既有追蹤工具，建立遠端 board 前須取得授權。
8. 依[團隊導入準則](guidelines/agent-teams.md)選擇不使用團隊、Agent Dev Team 或 Spacedock。若選用團隊，只調整選定團隊的檔案、修正搬移後的連結，並記錄缺少的前置條件；只有維護者也選用 lead-development 入口時，才加入該入口。否則不新增團隊，直接完成導入。準備階段不啟動團隊，也不安裝工具。
9. 在預期環境驗證文件中的每項指令、預覽 Markdown，並開啟相對連結。
10. 導入通過完整驗證後，才在目標 `AGENTS.md` 或其連結的導入紀錄中，記下來源 repo、來源版本、完整且不可變的 commit SHA、調整過的路徑或區段，以及刻意保留的差異。來源版本必須與該 SHA 下的 `VERSION` 相符。若有來源 tag，須解析成完整 SHA；不可替尚未 commit 的內容編造 tag 或 commit。最後在目標根目錄 `.agent-workflow-template-version` 寫入該純版本號及換行，不可覆寫應用程式的 `VERSION` 或 package 版本。若驗證未完成或無法確認來源，回報待處理事項，不要標記導入完成。詳見 [template 更新準則](guidelines/template-updates.md)。

產生的 `AGENTS.md` 必須說明專案用途、架構、data flow、目錄、指令、code patterns、重要檔案、runtime 與 QA。以連結引用 `architecture.md`、選定的 issue 追蹤工具、各份準則與 `LEARNING.md`。架構摘要保持簡短，不要重複整份政策。

也在產生的 `AGENTS.md` 加入以下簡短的回饋指引，沿用既有的 template 來源紀錄。寫入目標檔案時使用英文，對應內容如下：

> 當使用者要求將 workflow 改善回饋至上游時，從已記錄的 template 來源讀取貢獻指南。準備可重用的 diff 與 PR 說明供 review。未經授權，不得 publish。

`CONTRIBUTING.md` 與 `.github/pull_request_template.md` 保留在 template repo；不要複製到目標專案，也不要取代目標專案的貢獻指南或 PR template。這條回饋途徑不需要在目標專案新增 metadata 檔案、scripts、服務、CI 或智慧體團隊。

若專案仍是空的，依使用者提供的背景撰寫，並指出尚未決定的事項。不要編造原始碼目錄、工具或指令。若未決事項會阻礙專案設定，應向使用者詢問。若 repo 證據與使用者提供的背景不一致，應先說明衝突，再依專案的決策與授權規則處理。

保留分別成篇、供智慧體使用的英文準則。`AGENTS.md` 是閱讀入口，不取代其他準則。每次 retrospective 都必須依 [retrospective 準則](guidelines/retrospectives.md)更新 `LEARNING.md`，並以英文撰寫。

導入要求範例：

```text
依目標專案的檔案與我提供的背景，導入此 template。
產生專案專屬的 AGENTS.md，不要複製 template 的 AGENTS.md。
保留既有專案指引，區分目前事實與未來計畫。
保留各份獨立英文準則與 LEARNING.md。
沿用目標專案的 README 語言，不要新增翻譯。
驗證文件中的指令與連結，回報未決事項及驗證缺口。
不要 commit、push、publish，或執行其他未授權的對外操作。
```

若智慧體工具不會自動載入 `AGENTS.md`，應明確要求它讀取。複製 Markdown 不會安裝工具整合，也不會強制執行 workflow。

## 更新已導入的專案

從選定的新 template revision 讀取 [template 更新準則](guidelines/template-updates.md)，不要從導入後的專案讀取；專案不需要保留這份檔案。比對新舊來源的確切 revision，以及目標專案的調整；不要整份取代調整過的檔案。保留專案指引、架構、經驗紀錄、語言、權限，以及選定的團隊或不使用團隊的決定。版本紀錄只用來識別導入的 baseline，不代表內容與來源逐位元組相同。

先請智慧體提出方案：

```text
請規劃從已記錄的 template baseline 更新到［可存取的來源 revision］。
從該 template revision 讀取更新指引，先列出變更與衝突供 review，不要直接套用。
```

不要猜測缺少的 baseline，也不要默默切換團隊。只在專案權限內套用已 review 的範圍。通過完整驗證後才更新來源紀錄，並最後寫入版本標記；失敗時保留舊標記，明確列出待處理事項。這是文件化的流程，不是自動更新器。

## 回饋改善

若已改善導入後的 workflow，可以請智慧體：

```text
請將我們對準則的改善整理成給 workflow template 的回饋。
```

智慧體依上游的[貢獻指南](CONTRIBUTING.md)，以上游目前的版本為基準，準備範圍明確的修改，並填寫 [PR template](.github/pull_request_template.md) 供 review。內容須排除私人專案資訊，並說明驗證限制。Commit、push 與建立 PR 都需要明確授權。回饋不會更新專案已導入的版本。

## 維護 template

publish 版本前，請遵循僅適用於此 template 的 [release process](RELEASING.md)。先 review 準則的一致性並修整措辭，再更新版本與 changelog；內容修改和版本、changelog 更新必須分開 commit。

每項政策只保留一份英文準則。此 template 的 README 提供中文翻譯，這兩個版本應一起更新，保持意思一致；採用 template 的專案不需遵循這項雙語要求。檔名、範例、權限邊界與要求強度必須一致。兩種 README 語言沒有優先順序；若內容意思不同，應由維護者決定如何調整。

這個 repo 只有文件，品質檢查涵蓋顯示效果、連結與內容一致性，也要檢查範例是否含有私人資訊，以及工具相關敘述是否正確。目前沒有提供 build、測試或 lint 指令。文件檢查通過不能證明智慧體會遵守規則，仍須另外評估智慧體的實際行為。
