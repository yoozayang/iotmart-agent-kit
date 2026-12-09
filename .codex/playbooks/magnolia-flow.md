# Magnolia Flow

## Magnolia
- Repo:
  - base/light-modules
- deploy:
  - MR審核後手動deploy
  - 確認base/light-modules相依
  - 避免EU營運時段Prod deploy
- Git Flow:
  - feature基於`main`
  - 禁止直接改`main`
  - `_A`:開發分支
  - `_B`:`_A + new_develop`,使用於Dev環境部署
  - `_C`:`_A + new_uat`,使用於UAT環境部署

## GitLab存取
- Host:`gitlab.advantech.ap-southeast.magnolia-platform.asia`;git一律SSH(Port 9022,依`~/.ssh/config`)
- API(MR,pipeline,job):header`PRIVATE-TOKEN: $GITLAB_TOKEN`;macOS變數為空時`security find-generic-password -s gitlab-advantech -w`讀入記憶體
- 無token:SSH push可用`-o merge_request.create -o merge_request.target=main`建MR;查pipeline,merge,觸發job需請使用者建立`api` scope PAT
- 禁止輸出token或寫入檔案;有API可用時不改用browser;401/404不判定為網路故障
- MR head:`refs/merge-requests/<iid>/head`

## Branch Naming
- 命名依`.codex/playbooks/git-baseline.md`：`<名字>/<type>/<WI編號>_<簡述>`
- 例：`Matthew/bugfix/40780_PromotionFix`

## `_A` Workflow
### Initial development
- 從最新遠端`origin/main`切出`_A`開始開發
- `_A`只包含本次任務的修改

### Before MR
- 先`git fetch origin main`
- 建議從最新`origin/main`重新建立`_A`，再cherry-pick本次任務commit
- 若`_A`歷史只有自己使用，且rebase不會覆蓋他人內容，可改用rebase更新`_A`
- 若commit、歷史或是否會覆蓋他人內容不明確，停止並確認
- push前執行`git diff --name-only origin/main...<branch>_A`；出現非本次預期檔案即停止
- `_A`已存在時，未獲明確授權不得覆寫
- push`_A`並建立target為`main`的MR
- MR建立並填入資訊後停止，不merge、deploy、trigger pipeline或使用browser，除非使用者明確要求

## Merge前
- rebase目標環境

## 大量diff
- 重新確認base

## Deploy機制(light-modules)
- 以pipeline的commit為來源,用`devspace sync --path light-modules/:/mgnl-home/modules --initial-sync mirrorLocal --no-watch --upload-only`將整個`light-modules/`目錄同步至目標環境的所有app pods
- 無需import/bootstrap:
  - light module由檔案系統直接讀取,改完即生效
- 流程:
  - MR merge → 手動觸發對應`deploy:xxx:sync`(`when: manual`,需使用者授權)
  - Prod使用MR合併後`main`的pipeline。發版前比對各Prod目標最後成功同步的SHA與本次SHA,確認整個`light-modules/`目錄會併入的變更
  - 完整Prod發版從同一個`main` pipeline執行`deploy:prod:sync`與`deploy:prod-s01:sync`。確認兩個job都成功且SHA一致後,用正式網址多次發起新請求並驗收變更

## 新增Dialog注意事項
- 新增前:
  - 檢查本模組`dialogs/`下有無`!inherit:<第三方模組>:...`先例
- 無先例且該模組編譯後看不到原始碼:
  - 不貿然inherit
  - 採純`label:`+`form:`(參考`footer-new.yaml`)

## CSS/SCSS
- 編譯後`.css`與對應`.scss`一併commit進版控
- 非build產生後gitignore,改scss需手動同步.css

## Guardrails
- Magnolia task前先讀`.codex/knowledge/store-architecture.md`
- 若涉及Prod部署,同時讀`.codex/playbooks/prod-validate.md`
- UAT/Prod前台網址與對應SF org見`.codex/knowledge/environments.md`
- 若涉及跨系統資料責任邊界,同時讀`.codex/knowledge/system-landscape.md`
