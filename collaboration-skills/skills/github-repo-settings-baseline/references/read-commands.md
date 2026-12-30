Read-only commands for one repository. Run them for the reference and for the target, then compare. `<o/r>` is `owner/repo`.

```bash
r=<o/r>

# Your permission first: without admin, much of the rest reads as null, 403 or 404
gh api repos/$r -q '.permissions'

# Repository options
gh api repos/$r -q '{default:.default_branch,visibility,wiki:.has_wiki,projects:.has_projects,issues:.has_issues,squash:.allow_squash_merge,merge:.allow_merge_commit,rebase:.allow_rebase_merge,auto:.allow_auto_merge,delbranch:.delete_branch_on_merge,updbranch:.allow_update_branch,forking:.allow_forking}'

# Rulesets. The list has no rules, conditions or bypass_actors: fetch each one by id.
gh api "repos/$r/rulesets" --paginate -q '.[]|[.id,.source_type,.name]|@tsv'   # includes inherited ones
for id in $(gh api "repos/$r/rulesets?includes_parents=false" --paginate -q '.[].id'); do
  gh api repos/$r/rulesets/$id -q '{name,target,enforcement,include:.conditions.ref_name.include,exclude:.conditions.ref_name.exclude,bypass:[.bypass_actors[]?|"\(.actor_type):\(.actor_id):\(.bypass_mode)"],rules:[.rules[]?.type]}'
done

# Classic branch protection, if any is left
gh api repos/$r/branches/<branch> -q .protected            # needs read access only
gh api repos/$r/branches/<branch>/protection -q 'keys'     # needs admin

# Access
gh api repos/$r/teams --paginate -q '.[]|"\(.slug):\(.permission)"'
gh api repos/$r/collaborators --paginate -q '.[]|"\(.login):\(.role_name)"'

# CI and release parts: names only
gh api repos/$r/environments --paginate -q '.environments[].name'
gh api repos/$r/actions/variables --paginate -q '.variables[].name'
gh api repos/$r/actions/secrets --paginate -q '.secrets[].name'
gh api repos/$r/actions/organization-secrets --paginate -q '.secrets[].name'
gh api repos/$r/actions/organization-variables --paginate -q '.variables[].name'
gh api repos/$r/environments/<env>/secrets --paginate -q '.secrets[].name'
gh api repos/$r/environments/<env>/variables --paginate -q '.variables[].name'
gh api repos/$r/dependabot/secrets --paginate -q '.secrets[].name'
gh api repos/$r/actions/permissions
gh api repos/$r/actions/permissions/workflow
gh api repos/$r/hooks --paginate -q '.[]|{host:(.config.url|split("/")[2]),events,active}'
gh api repos/$r/labels --paginate -q '.[].name'
gh api repos/$r/contents/.github -q '.[].name'
```

Notes:

- **Permissions.** The merge, auto-merge, delete-branch and update-branch fields are `null` without admin or push access: that is missing permission, not `false`. Teams, branch protection, Actions permissions and webhooks need admin (webhooks also need a token with the `admin:repo_hook` scope). Collaborators need write access. Secrets and variables need collaborator access. A 403 or 404 on any of these means missing permission, not "none".
- **Classic protection.** On `.../protection`, a 404 with the message `Branch not protected` means none; a plain `Not Found` means you lack admin access.
- **Rulesets.** The list returns organization-level rulesets too unless `includes_parents=false`; `source_type` tells them apart. `bypass_actors` is returned only to a caller with write access to the ruleset: a missing key is not an empty list.
- **Targets.** `conditions.ref_name.include` can hold `~DEFAULT_BRANCH` (the default branch) and `~ALL` (all branches, or all tags in a tag ruleset) besides `refs/heads/...` and `refs/tags/...` patterns.
- **Bypass actors.** `actor_type` is one of `RepositoryRole`, `Team`, `Integration` (a GitHub App), `OrganizationAdmin`, `DeployKey`, `User`. `OrganizationAdmin` does not apply to a personal repository; a `DeployKey` actor has no id. Copy ids from a reference of the same owner only; do not invent them.
- **Personal repositories.** The `organization-secrets` and `organization-variables` calls fail with 422 on a repository that no organization owns, and `teams` is empty there.
- **Pagination.** List endpoints return one page by default (10 items for Actions variables, 30 for most others), so every list call above uses `--paginate`.
- **Webhooks.** A webhook's URL can carry a token, and its `name` is always `web`. Read the host and the events only; never print the full `config.url`.
