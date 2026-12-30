---
name: github-repo-settings-baseline
description: Bring a GitHub repository's settings to the baseline its sibling repositories already use — merge-button options, branch and tag rulesets (the `gh api` rulesets endpoints), branch protection, required status checks, team access, and the CI and release parts a repo needs. Use right after `gh repo create`; when changing an existing repo's merge options, rulesets or access; when asked "did you set up the repo settings", "protect main", "set it up like the other repos", or to compare a repo's settings with a reference repo's. Does NOT cover the pull request loop (github-contribution-workflow) or secret-leak prevention and Secret Scanning (apple-dev-skills:apple-public-repo-security).
---

# GitHub Repo Settings Baseline

Set up a new repository, or change an existing one, so that its settings match what
the owner's other repositories already use. The baseline is not a list in this file:
it is whatever the reference repositories have today, read with `gh api`. This skill
gives the order, the parts to compare, and the traps. Commands are `gh` + `jq` syntax.

## When to invoke

- Right after `gh repo create`, before anyone else pushes: a new repository has
  GitHub's defaults, not the owner's.
- Before changing merge options, a ruleset, branch protection, or access on an
  existing repository.
- The user asks whether a repository "was set up", or asks for "the same settings as
  the other repos".
- Auditing: compare one repository's settings with a reference and report the
  differences.

## Scope

What this skill does NOT own, and where to route it:

- **Opening, checking and merging a pull request; setting a secret's value** →
  `github-contribution-workflow`.
- **Secret Scanning, push protection, gitleaks, `.gitignore` baseline** →
  `apple-dev-skills:apple-public-repo-security`.
- **CI workflows themselves** (what the jobs run) → the repository's own CI
  documentation. This skill only checks that the parts exist.

## Workflow

**One named setting on an existing repository** ("turn on auto-merge here", "add this
person"): read the current value, change it, read it back, report both values. No
reference is needed. Everything in "Rulesets" and "Access" below still applies.

**A whole repository** (new, or "like the others"):

1. **Find the baseline.** Ask the user whether a baseline note exists and where. If
   there is none, ask which existing repository is the model for this kind of
   repository (table below). Do not guess from names.
2. **Read both** repositories with the commands in `references/read-commands.md` and
   list the differences. Read-only: nothing changes yet. Check your own permission
   first: without admin access many values read as `null` or 404.
3. **New repository: push the first commits to the default branch first.** After the
   rulesets exist, the default branch refuses a force-push from everyone and takes a
   direct push only from a bypass actor.
4. **Apply in this order**: repository options → rulesets → (only on the user's word)
   access. On an existing repository, record each value before you change it, and
   change one part at a time.
5. **Read back** the changed parts and report: what was set, what was left out and
   why, and who has access.
6. **Offer to write or update the baseline note**, at a place the user names: the
   date, the reference per kind of repository, and the differences between
   references that the user says are intended. A difference listed there is not an
   error. The note can name teams, checks and secrets, so it belongs in a private
   place, not in a public file or one shared outside the owner.

Example kinds (an owner may have others):

| Kind of repository | What it needs |
|---|---|
| App with a working branch and a release branch | options, branch rulesets on both branches, tag rulesets, access, CI and release parts |
| Library released with version tags | options, branch rulesets, tag rulesets, access |
| Tooling with a floating major branch (`v1`, `v2`) | options, branch rulesets, rulesets for the `v*` branches and tags, access |
| Docs or skills, no CI, no releases | options, branch rulesets without a status check, access |

## Repository options

Copy the values from the reference. These are the fields that most often differ from
GitHub's defaults:

| Option | API field | GitHub default |
|---|---|---|
| Wiki | `has_wiki` | on |
| Projects | `has_projects` | on; off where the organization disabled repository projects (a PATCH to `true` then fails) |
| Merge methods | `allow_squash_merge`, `allow_merge_commit`, `allow_rebase_merge` | all on |
| Auto-merge | `allow_auto_merge` | off |
| Delete head branch on merge | `delete_branch_on_merge` | off |
| Always suggest updating the branch | `allow_update_branch` | off |
| Forking of a private repository | `allow_forking` | off |

```bash
gh api -X PATCH repos/<o/r> -F has_wiki=false -F allow_auto_merge=true   # one -F per field
```

Leave visibility, forking and the security features as they are unless the user asks.

## Rulesets

Use rulesets, not classic branch protection, for anything new. An example set:

| Ruleset | Refs | Rules | Bypass |
|---|---|---|---|
| Restrict deletions | default branch, release branch | `deletion`, `non_fast_forward` | none |
| Branch rules | the same branches | `deletion`, `non_fast_forward`, `pull_request`, `required_status_checks` | repository admins; the release bot if there is one |
| Protected version tags | the version tag pattern | `creation`, `update`, `deletion` | the same |
| Tag format | all tags except the allowed patterns | `creation` | the same |

```bash
f=$(mktemp)   # the JSON holds team and App ids: keep it out of the working tree
gh api "repos/<o>/<reference>/rulesets?includes_parents=false" -q '.[]|[.id,.name]|@tsv'
gh api repos/<o>/<reference>/rulesets/<id> \
  -q '{name,target,enforcement,conditions,rules,bypass_actors}' > "$f"
gh api -X POST repos/<o/r>/rulesets --input "$f"        # new
gh api -X PUT  repos/<o/r>/rulesets/<id> --input "$f"   # change an existing one
rm "$f"
```

- **Copy only the repository's own rulesets.** Without `includes_parents=false` the
  list also returns rulesets inherited from the organization; copying one would
  duplicate it as a repository ruleset. Report inherited ones separately.
- **Remove what the target lacks** before you create the ruleset. A required status
  check that never reports leaves every pull request waiting, so a repository without
  CI gets no `required_status_checks` rule. Check that a GitHub App in the bypass list
  is installed on the target. Team, App and custom-role ids are valid only under the
  same owner: for another owner, look the ids up there.
- **No `bypass_actors` key in a response** means you lack write access to that
  ruleset. It does not mean the bypass list is empty.
- **Two limits apply to merge methods**: the repository options and the
  `allowed_merge_methods` of a `pull_request` rule. A method must be allowed by both.
- **A `pull_request` rule with 0 required approvals still forces a pull request.** It
  blocks direct pushes from everyone outside the bypass list.
- **A ruleset without bypass binds admins too**, by design. With `non_fast_forward`
  and no bypass, nobody can force-push, and nobody can change or rename the default
  branch. The ways out are to disable the ruleset, add a bypass actor, or delete it.
  Ask the user before you do any of the three.
- **Classic protection and rulesets add up**: when both cover a branch, both apply and
  the stricter rule wins. When you move a repository to rulesets, create the ruleset
  first, confirm it with a read-back, then remove the classic rule.

## Access

Do not add a team or a person by yourself: it shows the repository to more people.
Report who has access now and what the reference has, then ask.

## CI and release parts

Check that none is missing. Each is set up by the repository's own CI onboarding.

- Environments, and Actions variables and secrets at three levels (repository,
  environment, organization secrets shared with the repository): compare the
  **names** only. Never read or print a value. A secret is set only when the user
  provides the value by a safe route, not through the conversation →
  `github-contribution-workflow`.
- Webhooks: compare the host and the events.
- GitHub Apps: a user token cannot list the Apps installed on one repository. Infer
  them from `Integration` bypass actors and from the Apps that report checks, or ask
  the user to look in the web UI.
- `.github/` files (dependency updates, labeler, release notes, workflows) and the
  labels they rely on.
- Actions settings: allowed actions, and the workflow token's default permission.

Say in the report which of these you could not read.

## Rationale

A hand-kept list of "our settings" goes stale the day someone changes a repository in
the web UI. Reading a live reference keeps the baseline true, and a diff against it
shows exactly what a new repository lacks. Rulesets replace classic protection here
because several can cover one branch, they cover tags, and each one names its own
bypass list, which a release bot needs.

## Deviation considerations

- **No sibling repository exists** (the first one under an owner): there is nothing to
  copy. Propose the "Restrict deletions" ruleset and the merge options the user
  prefers, and treat the result as the reference from then on.
- **A private repository on GitHub Free** has neither rulesets nor classic branch
  protection. Say so in the report and ask the user (make it public, or upgrade). Do
  not report the branch as protected.
- **The references disagree with each other**: do not pick one silently and do not
  "fix" the odd one. List the difference and ask whether it is intended.
- **The repository documents its own settings** (a private repository's contributing
  guide that names its teams and checks): follow that document, and treat the live
  reference as the check on it.

## Common Mistakes

1. **Never comparing a `gh repo create` repository with the reference** — its merge
   options and default-branch rules stay on GitHub's defaults.
2. **Copying a `required_status_checks` rule into a repository that has no such
   check** — every pull request waits for a check that never reports.
3. **Creating "Restrict deletions" before the history is final** — the force-push
   that would clean it up is now refused for everyone.
4. **Adding a team to match the reference without asking** — it exposes the
   repository to people the owner did not choose.
5. **Reporting `null`, 403 or 404 as "off" or "none"** — without admin access the
   merge fields read `null` and several endpoints return 404.
6. **Copying an organization ruleset into a repository** because the list endpoint
   returned it.
7. **Treating a known difference between two references as an error** and changing a
   repository nobody asked about.
8. **Reading a ruleset with the list endpoint only** — the list has no `rules`,
   `conditions` or `bypass_actors`; fetch each ruleset by id.
9. **Leaving the copied ruleset JSON in the working tree** — it holds team and App
   ids and can be committed by accident.

## Review Checklist

- [ ] The user named the reference repository or the baseline note; both
      repositories were read before any change, with admin access confirmed.
- [ ] New repository: first commits were on the default branch before the rulesets.
- [ ] Repository options match the reference, or each difference is reported.
- [ ] Each ruleset was fetched by id from the reference's own rulesets and trimmed to
      what the target has (status checks, GitHub Apps, ids of the same owner).
- [ ] No ruleset was disabled, loosened or deleted, and no access was added, without
      the user's word in this conversation.
- [ ] Existing repository: the earlier values were recorded before each change.
- [ ] Secrets and variables were compared by name only, at every level that was read.
- [ ] Changed parts were read back; the report says what was set, what was not, and
      what could not be read.
- [ ] No temporary ruleset file is left behind; names of teams, checks or secrets did
      not enter a public file.

## References

- Read commands for options, rulesets, access and CI parts: `references/read-commands.md`.
- Official sources: when verifying or updating a factual or version-sensitive claim,
  read `references/official-docs.md`.

## Related skills

- `github-contribution-workflow` — the pull request loop, `gh secret set`, merge.
- `apple-dev-skills:apple-public-repo-security` — Secret Scanning, push protection,
  leak response.
- `pr-diff-verification` — check the diff before the push that opens the PR.
