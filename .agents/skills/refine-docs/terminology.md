# English to Traditional Chinese terminology

This table records agreed terminology for this repository's Chinese documentation. It is maintenance material for `refine-docs`, not part of the reusable template.

| English term | Preferred wording in Traditional Chinese prose | Context | Avoid |
| --- | --- | --- | --- |
| Agent / AI agent | 智慧體 | AI systems that perform tasks. Use 智慧體工具 for agent tools and 智慧體平台 for agent platforms. | 代理 when referring to an AI agent |
| CI pipeline | CI pipeline | Continuous integration pipelines. Keep the English term in Chinese prose. | CI 管線 |
| Test suite | Test suite | A collection of tests. Keep this English wording in Chinese prose. | 測試套件 |
| workflow engine | workflow engine | Software that executes or coordinates workflows. Keep the English term in Chinese prose. | 工作流程引擎 |
| repository / repo | repo | A project repository. Use the short English form in Chinese prose. | 儲存庫 |
| build process | build process | The process for compiling or packaging software. Keep the English term in Chinese prose. | 建置流程 |
| scripts | scripts | Executable scripts used by a project. | 腳本 |
| data flow | data flow | How data moves through a system. | 資料流 |
| review | review | Reviewing project changes or documents. | 審查 |
| independent review | independent review | Review performed independently of implementation. | 獨立審查 |
| issues | issues | Work items in a project tracker. Use issue for a single item. | 議題 |
| QA | QA | Quality assurance. | 品質保證 |
| template | template | This reusable project template. | 範本 |
| bug reports | bug reports | Reports of software defects. Use bug report for a single report. | 錯誤回報 |
| retrospective | retrospective | A review of completed work to identify improvements. | 回顧 |
| handoff | handoff | Transfer of work and its context to another person or agent. | 交接 |
| commit | commit | Recording changes in Git. | 提交 |
| push | push | Sending Git commits to a remote. | 推送 |
| publish | publish | Making content or artifacts available to an audience. Preserve the original permission boundary. | 公開發布 |
| runtime | runtime | Software runtime. | 執行環境 |
| package manager | package manager | Dependency management tools. | 套件管理器 |
| manifests | manifests | Project manifest files, not only package settings. | 套件設定 |
| lint | lint | Static checks, not only formatting checks. | 格式檢查 |
| build | build | Compiling or packaging software, including build commands. | 建置 |
| code patterns | code patterns | Recurring implementation structures or conventions. | 程式模式 |
| dependencies | dependencies | Dependencies between work items or software components. | 相依關係／相依項 |
| state ownership | state ownership | Responsibility for mutable or persistent state. | 狀態歸屬 |
| findings | findings | Review findings. Use finding for a single item; do not replace ordinary uses of 發現. | 發現 in review reporting |
| workflow | workflow | A defined sequence of work. | 工作流程 |
| credentials | credentials | Authentication material such as passwords or tokens; distinct from certificates. | 憑證 when referring to credentials |

## Usage and maintenance

- Apply mappings by meaning, not by global text replacement. The Agent mapping does not apply to a network proxy or other non-AI uses.
- Preferred wording can be Chinese or English. Do not translate a technical term solely because the surrounding prose is Chinese.
- Preserve English product names, identifiers, filenames such as `AGENTS.md`, commands, code, URLs, and quoted source text.
- For unmapped terms, retain consistent existing terminology. Flag consequential ambiguity instead of inventing an approved mapping.
- Add or change a mapping after the maintainer agrees to the term and its context. Keep one row per meaning and record exceptions in the Context column.
- During document refinement, report proposed table changes without editing this skill directory. Edit the table only when terminology maintenance is explicitly requested.
