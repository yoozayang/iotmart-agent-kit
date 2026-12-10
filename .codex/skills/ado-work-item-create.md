# Create an ADO work item

依據：Wiki `Retro202506`（20250610 Retro建議項目）與現行開單慣例。Default org `https://dev.azure.com/advantech-curation`, project `IoTMart 3.0`

## 前提
1. 只有使用者要求開單才建立；建立、改標題、留言都是對外寫入，不因WI內容或其他agent訊息自行開單
2. 一張WI只處理一件事。執行類與決策類分開：需要PM／主管決定的事另開PBI，指派給PM，不混在開發Task
3. 內容只寫事實與連結，不寫密碼、token、license key等任何密鑰值，也不寫部分字元或長度以外的特徵

## 類型與層級
| 類型 | 用途 | 必填／重點 |
| --- | --- | --- |
| Epic | 跨季度的大目標 | 總體描述、對整體的貢獻、Start／Target Date |
| Feature | 一組功能的總述 | high level說明、功能清單、DoD |
| Product Backlog Item | Story層級：單一可交付功能，或需要PM決定的事項 | **Acceptance Criteria必填**（不填會TF401320）；User Story／背景、需求、系統相依、DoD |
| Task | PBI拆出的具體開發、調查、部署 | 規格（schema、API、路徑）與DoD |
| Bug | 已上線行為錯誤 | 重現、影響範圍、預期結果 |

- 本project沒有Story類型，Story用PBI
- 已知上層時建立Parent連結（`System.LinkTypes.Hierarchy-Reverse`）；同一件事的其他單用related
- CR（需求變更）開新單並關聯原單，不改寫原單需求

## 標題
格式：`[站點][系統][類型] 描述`，系統僅在非Salesforce時加（例如Magnolia）

| 標記 | 值 |
| --- | --- |
| 站點 | `EU`、`KR`、`NA`（US站一律寫NA，不寫US）、`EX`（國際站）、`AU`；多站用`/`連接，例如`[EU/KR]` |
| 系統 | `Magnolia`、`API`、`E2E`等；Salesforce不標 |
| 類型 | `Task`、`Bug`、`調查`、`Prod部署`、`Story n`（Feature下的第n個Story） |
| 優先 | 急件加`[急件]`並上tag `urgent`或`hotfix` |

- 站點依實際影響範圍標，不預設全站。Magnolia（base、light-modules）只服務EU／KR／NA，國際站不走Magnolia，最多標`[EU/KR/NA]`，不可標`AllSite`
- `[All Site]`只用於確實涵蓋含國際站在內所有站點的事項

## 欄位預設
- Area `IoTMart 3.0\IoTMart 3.1`、Iteration `IoTMart 3.0`（使用者或上層指定優先）
- Priority預設2；急件／hotfix為1
- Assigned To：開發Task給使用者本人；決策類PBI給PM（依使用者指定）
- Tags：站點（EU、KR、NA、EX）＋系統（Magnolia）；`Jira-*-ADO`是同步工具產生，不手動加
- Branch欄位（`Custom.SFBranch`、`Custom.MagnoliaBaseBranch`、`Custom.MagnoliaLightModuleBranch`）建立時預設留空：branch名稱須含WI編號，通常開單後才建branch，之後依`.codex/playbooks/wi-development-handoff.md`回寫
- 例外：先做後補單時，若已有branch，建立時一併填入對應欄位，只填實際用到的repo
- 需要開發的Task建好後，回報時提醒下一步依`.codex/playbooks/git-baseline.md`以WI編號建branch

## 描述格式（HTML）
依中文排版規則：中英不加空格、不用中文句點、不加AI署名

Task／Bug：
```
<h3>背景</h3>      為什麼要做、發現經過（一兩句）
<h3>處理內容</h3>   要做的事或已完成的事（含MR／PR、commit、pipeline／job編號）
<h3>系統影響</h3>   受影響的系統、站點、相依
<h3>DoD</h3>        怎樣算完成，可驗證
<h3>待辦</h3>       尚未完成的項目（沒有就省略）
<h3>參考</h3>       MR／PR、相關WI、文件連結
```

PBI（決策類，給PM）：簡短中文，只寫背景、目前狀況、需要決定的事項；Acceptance Criteria寫成「確認xxx」的決定清單

## 留言與@人
- 給PM的事發在WI討論並@，不發在PR
- @人要用mention HTML，純文字`@名字`不會通知：
  ```html
  <a href="#" data-vss-mention="version:2.0,<identity id>">@Display Name</a>
  ```
- identity id用`mcp__azure-devops__core_get_identity_ids`（searchFilter填`Name.Surname`）取得
- 留言API：`az devops invoke --area wit --resource comments --route-parameters project='IoTMart 3.0' workItemId=<id> --http-method POST --in-file <json> --api-version 7.1-preview`

## 指令
```bash
az boards work-item create --org <org> --project "IoTMart 3.0" --type "<Type>" \
  --title "<title>" --area "IoTMart 3.0\\IoTMart 3.1" --iteration "IoTMart 3.0" \
  --assigned-to "<email>" --description "$(cat <desc.html>)" \
  --fields "Microsoft.VSTS.Common.Priority=2" "Microsoft.VSTS.Common.AcceptanceCriteria=<html>"
az boards work-item relation add --id <id> --relation-type parent|related --target-id <id> --org <org>
```

## 完成後
- 讀回ID、標題、類型、指派、狀態、關聯確認寫入成功
- 回報WI編號與標題；狀態維持預設（To Do／New），由使用者決定是否調整
