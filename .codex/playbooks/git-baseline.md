# Git Baseline

## Branch命名
- 格式:`<名字>/<type>/<WI編號>_<簡述>`,例:`Matthew/bugfix/47151_MailControllerRecipient`
- `<名字>`:使用者的名字(first name),取`git config user.name`的名字部分(如`MatthewYang`→`Matthew`);無法判斷時詢問一次並沿用
- `<type>`:Bug用`bugfix`,Feature/User Story用`feature`;其他WI類型先確認
- `<簡述>`:英文,不含空白
- 建立branch前必須有WI編號;缺少時先詢問並停止

## 開發分支自動建立
- 開始實作IoTMart專案repo的ADO WI時,若目前branch不屬於該WI,Agent直接建立開發分支,不需另外詢問
- 建立前先`git fetch`;本機或遠端已有含該WI編號的branch時沿用,不重複建立
- 基準:Salesforce從`origin/Dev`切出;Magnolia依`.codex/playbooks/magnolia-flow.md`從`origin/main`切出
- 工作目錄有未提交變更時停止並詢問,不得把其他工作帶進新分支
- 分支push到遠端後依`.codex/playbooks/wi-development-handoff.md`把開發分支填入對應ADO自訂欄位（SF：`Custom.SFBranch`、Magnolia base：`Custom.MagnoliaBaseBranch`、Magnolia light-modules：`Custom.MagnoliaLightModuleBranch`；僅填入本次開發有產生的分支，非上述三repo才寫進WI Description）並更新Development Handoff

## 推送時機
- Salesforce開發分支在部署任何sandbox、通知他人驗證或改WI狀態前，先commit並以`git push -u origin <branch>`推到同名遠端分支；Magnolia依`.codex/playbooks/magnolia-flow.md`
- 本規則即授權push本次WI的開發分支，不需另外詢問；不授權建立PR、合併，或push`Dev`、`main`等共用分支
- push前執行`git diff --name-only origin/Dev...<branch>`，出現非本次預期檔案即停止
- 之後的修正同樣先commit、push，再重新部署；遠端分支head須等於最後部署的commit
