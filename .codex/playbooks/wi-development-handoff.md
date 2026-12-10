# WI development handoff

For an authorized WI handoff update:
1. Read `.codex/playbooks/ado-work-item.md`, then fetch the current branch fields, Description, acceptance criteria, and revision.
2. Write development branches to the dedicated ADO custom fields whenever development creates/uses a branch in those repos (populate only touched repos; leave untouched repos empty). Write a branch only after `git ls-remote --heads origin <branch>` confirms it exists on the remote; if it does not, push it first per `.codex/playbooks/git-baseline.md` or report it as pending, and do not write the name:
   - Salesforce (`IoTMart 3.0`): `Custom.SFBranch` (`SF Branch`)
   - Magnolia base (`magnolia/base`): `Custom.MagnoliaBaseBranch` (`Magnolia Base Branch`)
   - Magnolia light-modules (`magnolia/light-modules`): `Custom.MagnoliaLightModuleBranch` (`Magnolia Light Module Branch`)
   ```bash
   az boards work-item update --id <id> --org <org> --fields "Custom.SFBranch=<branch>"
   ```
3. In `System.Description`, add/update only the delimited `Development Handoff` section; preserve all original requirement and user text exactly. Keep `Branch` in Description only for repositories outside the three fields above.

```text
Development Handoff
- Repository: <canonical URL>
- Branch: <only for non-SF/Magnolia repos; SF/Magnolia branches go to Custom.*Branch fields>
- Pull Request: <URL, when created>
- Head Commit: <SHA, when known>
```

4. Include only confirmed values; update when branch/PR changes. A base branch is not the implementation branch. Dedicated `Custom.*Branch` fields are primary for SF/Magnolia branches; Description `Development Handoff` carries PR/Head Commit (and other repos); PR relations/comments are fallback evidence.
5. Use authenticated ADO tooling and required write authorization. Re-fetch before/after, use revision-aware updates when supported, and stop on concurrent changes. If writing is unavailable, report it and provide the exact field values/block to paste; do not claim persistence without read-back.
6. Before moving a WI to a verification state (for example `Waiting for confirmation`) or asking PM/requesters to verify, check every touched repo: the branch exists on the remote, it has no uncommitted task changes, and its head equals the commit deployed to the test environment. If any check fails, stop and report it instead of changing the state or sending the request.
