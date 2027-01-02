# .github-workflows

Shared GitHub Actions workflows for my personal repositories.

Repositories that participate in shared workflows and deploy cloud resources follow the [cloud deployment standard](docs/cloud-deployment.md).

## claude-review.yml

A reusable workflow that runs an automatic Claude code review on pull requests, using my Claude Pro subscription (`CLAUDE_CODE_OAUTH_TOKEN`). Claude only comments; it never approves or requests changes.

It reviews in two ways, both with `claude-opus-5-5`:

- **PR that Claude has not commented on** (`opened`, `ready_for_review`): the official [code-review plugin](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-review), as the [Claude Code GitHub Actions docs](https://code.claude.com/docs/en/github-actions) show. The plugin stops on a PR that Claude already commented on, so it cannot review later commits.
- **New commits** on a PR: a prompt that reviews only those commits in the context of the whole PR, and checks whether they complete the fixes earlier comments asked for. For a push to an open PR (`synchronize`) that is the push (`before..after`). For a PR that leaves draft again (`ready_for_review`) it is everything since the last reviewed commit, or the whole PR if that commit is unknown. This follows the official [`pr-review-comprehensive.yml`](https://github.com/anthropics/claude-code-action/blob/main/examples/pr-review-comprehensive.yml) example.

Both share one set of rules (`REVIEW_RULES` in the review job). It covers every changed file and treats Markdown skills, module definitions and `AGENTS.md` files as code. It checks contracts across files. Like [nominal-io/nominal-client](https://github.com/nominal-io/nominal-client/blob/main/.github/workflows/claude-review.yml), it tells the reviewers not to drop an input- or state-dependent bug only because the plugin filters speculative issues. It also tells them never to repeat a point that an earlier reviewer, such as Codex, already made.

After the review, a check fails the job unless `claude[bot]` posted a PR comment or an inline comment during the run. The action reports success even when Claude ends without posting, for example when its reviewers are cut off.

Each completed review is remembered as a small Actions cache entry in the calling repository, `claude-review-<PR>-<commit>`. A PR that leaves draft on a commit that already has one is not reviewed again: the job passes and its notice says so. A push review is only remembered when the commit before the push was reviewed too, so a failed review is made up for the next time the PR leaves draft. GitHub removes entries unused for 7 days or when the cache is full; that only costs one more review. To have the same commit reviewed again, delete its entry with `gh cache delete` and rerun the job.

Reviews of one PR run one after another. A review that already started or is waiting when the PR goes back to draft still finishes, and counts for that commit.

The caller repositories are public, so their Actions logs are public too. Keep `show_full_output` off: it would print the whole review transcript, including file contents and tool results, into those logs.

### Callers

| Repository | Trigger |
|---|---|
| `yepengfan/obsidian-workflow` | `pull_request`: `opened`, `synchronize`, `ready_for_review` |
| `yepengfan/obsidian-workflow-infra` | `pull_request`: `opened`, `synchronize`, `ready_for_review` |
| `yepengfan/dotfiles` | `pull_request`: `opened`, `synchronize`, `ready_for_review` |
| `yepengfan/yuanfang` | `pull_request`: `opened`, `synchronize`, `ready_for_review` |
| `yepengfan/prototype-studio` | `pull_request`: `opened`, `synchronize`, `ready_for_review` |
| `yepengfan/infra-foundation` | `pull_request`: `opened`, `synchronize`, `ready_for_review` |
| `yepengfan/system-design-lab` | `pull_request`: `opened`, `synchronize`, `ready_for_review` |
| `yepengfan/lc-zen-mode` | `pull_request`: `opened`, `synchronize`, `ready_for_review` |
| `yepengfan/yishi-app` | `pull_request`: `opened`, `synchronize`, `ready_for_review` |
| `yepengfan/ke-app` | `pull_request`: `opened`, `synchronize`, `ready_for_review` |

A caller without `synchronize` gets no push reviews.

### Add a new repository

If the repository deploys cloud resources, complete the [deployment caller acceptance checklist](docs/cloud-deployment.md#caller-acceptance-checklist) as part of onboarding. Pull request review and project CI have their own checks below.

Every participating repository needs a real project-specific check on pull requests. Use [LC Zen Mode's CI](https://github.com/yepengfan/lc-zen-mode/blob/main/.github/workflows/ci.yml) as an example. Its `verify` job runs project checks, workflow lint, and browser tests. Choose a stable, unique check name in your own repo. Run it on every PR targeting the default branch and on updates to the PR. Avoid filters or conditions that can leave the check pending or let it pass without running the tests. If a single check summarizes several jobs, have it run even when dependencies fail and report those failures. [GitHub's required-check guidance](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)

1. **Prepare the repository and App access.** Create an empty GitHub repository with no starter files and use `main` as its default branch. Give both the `yepengfan` publishing App and the Claude GitHub App access to this repo. Configure the publisher's repository-specific session at `~/.config/github-apps/yepeng-ai-developer/<repo>/session.json` with the matching App, installation, and repository IDs. The local commit identity is `yepengfan[bot]`. For GitHub code writes, `~/.local/bin/publish-pr` verifies that App's identity and installation, uses a token scoped to the target repo, and requests `yepengfan` as reviewer. Stop if Vault or identity verification fails. The repository owner reviews and merges.

2. **Allowlist the repo and set its secret.** In this shared repo, add the full repository name to the `guard` job's allowlist and update the Callers table in the same PR. Publish that PR with `~/.local/bin/publish-pr --workflows --title 'Allow the new Claude Review caller' --body 'Add the repo to the caller allowlist.'` and wait for `yepengfan` to merge it. Set the caller repo's Claude subscription token as an Actions secret using the repository owner's access.

   ```bash
   repo=yepengfan/NEW_REPO
   read -rs TOKEN
   printf '%s' "$TOKEN" | gh secret set CLAUDE_CODE_OAUTH_TOKEN -R "$repo"
   unset TOKEN
   ```

3. **Create an empty `main` and land the caller first.** For a new local checkout, run the following with the same `repo` value. The publisher flag checks that the remote is empty and pushes only the empty root commit to `main` before opening the caller PR.

   ```bash
   git init -b main "${repo#*/}"
   cd "${repo#*/}"
   git remote add origin "https://github.com/${repo}.git"
   bot_email='355973379+yepengfan[bot]@users.noreply.github.com'
   git -c user.name='yepengfan[bot]' -c user.email="$bot_email" \
     commit --allow-empty -m 'Initialize empty main'
   empty_main=$(git rev-parse HEAD)
   git switch -c bootstrap/claude-review
   mkdir -p .github/workflows
   ```

   Save this exact caller as `.github/workflows/claude-review.yml`.

   ```yaml
   name: Claude Review

   on:
     pull_request:
       types: [opened, synchronize, ready_for_review]

   permissions:
     contents: read
     pull-requests: write
     id-token: write

   jobs:
     review:
       uses: yepengfan/.github-workflows/.github/workflows/claude-review.yml@main
       secrets:
         CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
   ```

   ```bash
   git add .github/workflows/claude-review.yml
   git -c user.name='yepengfan[bot]' -c user.email="$bot_email" \
     commit -m 'Bootstrap Claude Review on main'
   ~/.local/bin/publish-pr --workflows --bootstrap-empty-main "$empty_main" \
     --title 'Bootstrap Claude Review on main' \
     --body 'Land the shared Claude Review caller before the first project PR.'
   ```

   Once `main` exists, the owner imports the review ruleset from [Branch protection](#branch-protection), then reviews and merges the caller PR. Claude's App token exchange requires an identical caller file on the default branch, so Claude may fail on the caller PR itself. Keep the file byte-for-byte identical on the first project PR. The caller's permissions cover the called workflow, including `id-token: write` for Claude App authentication. [LC Zen Mode's caller bootstrap](https://github.com/yepengfan/lc-zen-mode/pull/2)

4. **Publish and verify the project PR.** Branch from the merged default branch, add the project and its real CI workflow, and use `~/.local/bin/publish-pr --workflows --title 'Add project and PR CI' --body 'Run project checks on every PR.'`. Check the PR's Actions runs for Claude's Guard and Review and for a successful project check. Read the exact CI check context and producing App from the PR head, or from the PR test merge commit if GitHub reports the check there.

   ```bash
   pr=REPLACE_WITH_PR_NUMBER
   gh pr checks "$pr" -R "$repo"
   pr_sha=$(gh pr view "$pr" -R "$repo" --json headRefOid --jq .headRefOid)
   gh api --paginate "repos/$repo/commits/$pr_sha/check-runs" \
     --jq '.check_runs[] | {name, conclusion, app: .app.slug, app_id: .app.id}'
   ```

   [LC Zen Mode PR #4](https://github.com/yepengfan/lc-zen-mode/pull/4) reported `name: verify`, `conclusion: success`, `app: github-actions`, and `app_id: 15368` for its [project CI job](https://github.com/yepengfan/lc-zen-mode/actions/runs/47582236769/job/145869114268). Use the observed check name, which can differ from the workflow name, and source App in your ruleset.

5. **Require project CI before merging the project PR.** Import the adapted CI ruleset from [Branch protection](#branch-protection). Verify the check shows as required on the PR with `gh pr checks "$pr" -R "$repo" --required`. Confirm that pending or failed CI blocks merging even for the owner, and that passing CI and the required human approval allow the owner to merge. The caller-only bootstrap PR establishes the default-branch caller before project CI is available.

On retry, inspect the remote branch and open PR first. If the remote is still empty, reuse the original empty root commit. If `main` already exists, omit `--bootstrap-empty-main`. Rerun `publish-pr` on the same feature branch to reuse its open App-authored PR. If the caller has already landed, continue from the current default branch and skip caller bootstrap. Check existing rulesets before importing to avoid duplicates.

### Guard rules

The `guard` job fails (red ✗, not a silent skip) and the review never runs when:

- the trigger is not `pull_request` (for example `pull_request_target`)
- the calling repository is not on the allowlist
- the pull request comes from a fork
- the pull request author's numeric user ID is not on the author allowlist

Author allowlist (matched by numeric ID, never by login name, because IDs never change and are never reused):

| Account | ID |
|---|---|
| `yepengfan` | 7143356 |
| `yepengfan[bot]` (my own GitHub App) | 355973379 |

To look up an ID:

```bash
gh api users/yepengfan --jq .id
gh api 'users/yepengfan%5Bbot%5D' --jq .id
```

If the `yepengfan` GitHub App is ever deleted and recreated, its bot account gets a new ID. Update the allowlist.

A draft pull request passes the guard, but the review is skipped until the pull request is marked ready for review.

`claude-code-action` rejects bot actors by default. The review job allows exactly one bot, `allowed_bots: "yepengfan[bot]"`.

Do not:

- switch any caller to `pull_request_target`
- use `secrets: inherit`
- put tokens, keys or anything private in this repository (it is public)

## Branch protection

Use two active rulesets targeting `~DEFAULT_BRANCH` for caller onboarding. The repository owner imports each JSON file under **Settings > Rules > Rulesets > New ruleset > Import a ruleset**, reviews it, and creates it at the step above. [GitHub's import instructions](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/managing-rulesets-for-a-repository#importing-a-ruleset)

### Default-branch review

[Default-branch review JSON](rulesets/default-branch-review.json) preserves the [shared repository's existing review rules](https://github.com/yepengfan/.github-workflows/rules/28276110). Changes go through a pull request with one approval. New pushes dismiss stale approvals, and someone other than the last pusher must approve the latest push. Force pushes and deletion are blocked.

Bypass list:

| Actor | Mode | Why |
|---|---|---|
| Repository admin (me, `yepengfan`) | Pull requests only | I can merge my own PRs without an approval, but still cannot push directly to `main` |

Only the repository admin can bypass review, and only through a pull request. PRs opened by `yepengfan[bot]` always need my approval.

### Required project CI

[Required repository CI JSON](rulesets/required-repository-ci.json) matches [LC Zen Mode's active CI ruleset](https://github.com/yepengfan/lc-zen-mode/rules/28838487). Use a local copy for the import. Set `context` to the stable check name observed on the target repo's PR and `integration_id` to the verified publisher's App ID. GitHub Actions uses `15368`.

```bash
# From the shared workflows checkout, after verifying the check and its App.
check=YOUR_VERIFIED_CHECK_NAME
app_id=15368  # Use the verified source App ID.
ci_ruleset=$(mktemp /tmp/required-repository-ci.XXXXXX)
jq --arg context "$check" --argjson app_id "$app_id" \
  '.rules[0].parameters.required_status_checks = [{context: $context, integration_id: $app_id}]' \
  rulesets/required-repository-ci.json > "$ci_ruleset"
printf '%s\n' "$ci_ruleset"
```

Keep CI in its own active ruleset with an empty bypass list. The rulesets apply together, so the admin's PR-only bypass covers review while CI still gates the merge. Claude's Guard and Review checks are advisory. [GitHub's ruleset layering](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets#about-rule-layering)

Usual flow:

- **PR opened by `yepengfan[bot]`.** Once CI passes, I read any Claude comments, approve, and merge.
- **PR opened by me.** Once CI passes, I read any Claude comments and use the review bypass option ("Merge without waiting for requirements to be met").

Every change to this repository's workflow is a PR. Callers use `@main`, so a merged change applies to all of them right away.

### Compare an existing repository

Review existing protections read-only before proposing changes. Get the active rules on the actual default branch, then inspect each relevant ruleset's conditions, rules, and bypass actors. Use an authorized owner session so GitHub includes bypass actors.

```bash
repo=yepengfan/EXISTING_REPO
default_branch=$(gh repo view "$repo" --json defaultBranchRef --jq .defaultBranchRef.name)
gh api "repos/$repo/rules/branches/$default_branch"
gh api "repos/$repo/rulesets"
ruleset_id=REPLACE_WITH_RULESET_ID
gh api "repos/$repo/rulesets/$ruleset_id" \
  --jq '{name, target, enforcement, conditions, bypass_actors, rules}'
```

Compare those fields with the two JSON files, using the CI context and App verified for that repo. Check any separate branch protections in Settings as well. LC Zen Mode already has both rulesets. Yuanfang's protection is tracked separately. Existing repository changes are decided per repo.

## Renew the OAuth token

The token from `claude setup-token` is valid for **one year**.

- **Created:** 2026-11-28
- **Renew by:** 2027-10-28 (about 11 months after creation)

When it expires, the review job fails with an authentication error (for example 401) in the Actions log. Code and pull requests are not affected; only the reviews stop.

### Steps

1. Generate a new token (this opens a browser to authorize):

   ```bash
   claude setup-token
   ```

2. Write it to every caller repository. `gh secret set` overwrites the existing secret, and branch protection does not affect secrets.

   ```bash
   read -s TOKEN    # paste the token, press Enter (hidden, not saved to shell history)
   for repo in obsidian-workflow obsidian-workflow-infra dotfiles yuanfang prototype-studio infra-foundation system-design-lab lc-zen-mode yishi-app ke-app; do
     printf '%s' "$TOKEN" | gh secret set CLAUDE_CODE_OAUTH_TOKEN -R "yepengfan/$repo"
   done
   unset TOKEN
   ```

   Keep this repository list in sync with the Callers table.

3. Revoke the old token if claude.ai offers a way to do so. The Claude Code documentation does not describe a revocation step for `claude setup-token` tokens, and deleting or overwriting a secret does not invalidate the token it held.
4. Open a test PR in one caller repository and confirm the review runs.
5. Update the **Created** and **Renew by** dates above through a PR, and set a new reminder.

Rotate the token right away, using the same steps, if you think it has leaked.

## Troubleshooting

| Symptom | Check |
|---|---|
| `guard` job fails | Read its error message: trigger, allowlist, fork, or author login and ID |
| Bot-opened PR fails the author check | The bot's ID changed (app recreated). Look it up again and update the allowlist |
| Bot-opened PR fails in the review step with a bot or actor error | `allowed_bots` in the review job must list `yepengfan[bot]` |
| Bot-opened PR gets no review at all | Use `publish-pr` to open it as the trusted `yepengfan` GitHub App |
| Review job is skipped | The PR is a draft. Mark it ready for review |
| Review passes in seconds without a new comment | Claude already completed a review of that commit. The job's notice names it |
| Review fails with "went back to draft during this run" | Claude stopped because the PR became a draft. Mark it ready for review again |
| No review after a push | The caller's `types` must include `synchronize` |
| 401 / authentication error | Token expired or revoked, so renew it |
| Review runs but posts no comment | `pull-requests: write` permission on both caller and reusable workflow |
| Review fails before Claude starts with an OIDC or token error | `id-token: write` permission on both caller and reusable workflow |
| Claude App reports workflow validation failed | Compare the caller file with the identical version on the default branch and check Claude GitHub App access |
| Secret not found | Secret name is exactly `CLAUDE_CODE_OAUTH_TOKEN` in the caller repo |
| Push to `main` rejected | Expected. Open a PR instead |
| Can't merge my own PR | Confirm required CI has passed, then use the review bypass option |
| Required CI is missing or pending | Check the latest PR commit for the exact context and App configured in the CI ruleset. Check the workflow triggers and filters |
| My approval disappeared | New commits were pushed after I approved. Review and approve again |
