Official pages backing this skill's claims; read when verifying or updating a factual or version-sensitive claim.

| Page | URL | Backs |
|---|---|---|
| REST API endpoints for repositories | https://docs.github.com/en/rest/repos/repos#update-a-repository | Repository options: `has_wiki`, `has_projects` (default `false` where the organization disabled repository projects), `allow_squash_merge`, `allow_merge_commit`, `allow_rebase_merge`, `allow_auto_merge`, `delete_branch_on_merge`, `allow_update_branch`, `allow_forking` and their defaults |
| REST API endpoints for rules | https://docs.github.com/en/rest/repos/rules | Rulesets: list (`includes_parents`, default `true`), get by id, create (`POST`), update (`PUT`); `target`, `enforcement`, `conditions.ref_name` with `~DEFAULT_BRANCH` and `~ALL`, `bypass_actors` (actor types; returned only with write access to the ruleset), rule types `creation`, `update`, `deletion`, `non_fast_forward`, `pull_request`, `required_status_checks`. That the list omits `rules`, `conditions` and `bypass_actors` was verified by call, not from the schema |
| About rulesets | https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets | Rulesets and classic protection rules both apply and the most restrictive wins; several rulesets per branch; plan availability (in the page's "Who can use this feature?" box) |
| Available rules for rulesets | https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets | What each rule blocks; a required pull request need not be approved but must be opened; allowed merge methods combine with the repository's; blocked force pushes also block changing or renaming the default branch; required status checks |
| Creating rulesets for a repository | https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository | Granting bypass permissions; target patterns |
| REST API endpoints for protected branches | https://docs.github.com/en/rest/branches/branch-protection | Classic protection read and removal; plan availability of protected branches |
| REST API endpoints for repositories (teams) | https://docs.github.com/en/rest/repos/repos#list-repository-teams | Access read: teams and their permission |
| REST API endpoints for collaborators | https://docs.github.com/en/rest/collaborators/collaborators#list-repository-collaborators | Access read: collaborators and `role_name`; the access it needs |
| REST API endpoints for deployment environments | https://docs.github.com/en/rest/deployments/environments | Environment names |
| REST API endpoints for GitHub Actions variables | https://docs.github.com/en/rest/actions/variables | Variable names at repository, environment and organization level; `per_page` default 10 |
| REST API endpoints for GitHub Actions secrets | https://docs.github.com/en/rest/actions/secrets | Secret names at repository, environment and organization level |
| REST API endpoints for GitHub Actions permissions | https://docs.github.com/en/rest/actions/permissions | Allowed actions; default workflow token permission |
| REST API endpoints for repository webhooks | https://docs.github.com/en/rest/repos/webhooks | Webhook `name` is `web`; `config.url`, `events`, `active` |
| gh api | https://cli.github.com/manual/gh_api | `-X`, `-F`, `--input`, `-q` (jq), `--paginate` |

Not in the official pages, observed only: a required status check that never reports leaves a pull request waiting; a GitHub App in a bypass list must be installed on the repository to act there.
