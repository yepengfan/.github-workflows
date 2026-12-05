# .github-workflows

Shared GitHub Actions workflows for my personal repositories.

## claude-review.yml

A reusable workflow that runs an automatic Claude code review on pull requests, using my Claude Pro subscription (`CLAUDE_CODE_OAUTH_TOKEN`). Claude only comments; it never approves or requests changes.

It reviews in two ways, both with `claude-opus-5-5`:

- **New or ready PR** (`opened`, `ready_for_review`): the official [code-review plugin](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-review), as the [Claude Code GitHub Actions docs](https://code.claude.com/docs/en/github-actions) show. The plugin stops on a PR that Claude already commented on, so it cannot review later pushes.
- **Push to an open PR** (`synchronize`): a prompt that reviews only that push (`before..after`) in the context of the whole PR, and checks whether it completes the fixes earlier comments asked for. This follows the official [`pr-review-comprehensive.yml`](https://github.com/anthropics/claude-code-action/blob/main/examples/pr-review-comprehensive.yml) example.

Both share one set of rules (`REVIEW_RULES` in the review job). It covers every changed file and treats Markdown skills, module definitions and `AGENTS.md` files as code. It checks contracts across files. Like [nominal-io/nominal-client](https://github.com/nominal-io/nominal-client/blob/main/.github/workflows/claude-review.yml), it tells the reviewers not to drop an input- or state-dependent bug only because the plugin filters speculative issues. It also tells them never to repeat a point that an earlier reviewer, such as Codex, already made.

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

A caller without `synchronize` gets no push reviews.

### Add a new repository

1. Add the repository to the allowlist in the `guard` job of `.github/workflows/claude-review.yml` (through a PR, since `main` is protected).
2. In the new repository, add `.github/workflows/claude-review.yml`:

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

   Match `permissions` to whatever the reusable workflow declares. A called workflow can never get more permissions than its caller grants, and `claude-code-action` needs `id-token: write` to authenticate as the Claude GitHub App.
3. Set the `CLAUDE_CODE_OAUTH_TOKEN` secret in the new repository (see the token commands below).
4. Protect the new repository's `main` branch with the same rules (see Branch protection).
5. Update the Callers table above.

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

Protect `main` with a repository ruleset in this repository and in every caller repository. Yuanfang’s `main` protection is tracked separately from workflow onboarding.

Rules:

- changes go through a pull request (no direct push)
- 1 approval required
- stale approvals are dismissed when new commits are pushed
- the most recent push must be approved by someone other than the person who pushed it
- force push is blocked
- branch deletion is blocked
- the Claude review is not a required status check, so an expired token or used-up quota never blocks a merge

Bypass list:

| Actor | Mode | Why |
|---|---|---|
| Repository admin (me, `yepengfan`) | Pull requests only | I can merge my own PRs without an approval, but still cannot push directly to `main` |

`yepengfan[bot]` is **not** on the bypass list. Its PRs always need my approval.

Usual flow:

- **PR opened by `yepengfan[bot]`:** Claude reviews it, I read the comments, approve, and merge.
- **PR opened by me:** Claude reviews it. I can't approve my own PR, so I merge with the bypass option ("Merge without waiting for requirements to be met").

Every change to this repository's workflow is a PR. Callers use `@main`, so a merged change applies to all of them right away.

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
   for repo in obsidian-workflow obsidian-workflow-infra dotfiles yuanfang prototype-studio infra-foundation system-design-lab lc-zen-mode; do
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
| Bot-opened PR gets no review at all | The PR must be opened with the `yepengfan` GitHub App token. PRs opened with the default `GITHUB_TOKEN` do not trigger workflows |
| Review job is skipped | The PR is a draft. Mark it ready for review |
| No review after a push | The caller's `types` must include `synchronize` |
| First review posts nothing on a PR that already has a Claude comment | Expected: the plugin skips such PRs. Later pushes are still reviewed |
| 401 / authentication error | Token expired or revoked, so renew it |
| Review runs but posts no comment | `pull-requests: write` permission on both caller and reusable workflow |
| Review fails before Claude starts with an OIDC or token error | `id-token: write` permission on both caller and reusable workflow |
| Workflow does not start | Caller file is on the default branch; Claude GitHub App has access to the repo |
| Secret not found | Secret name is exactly `CLAUDE_CODE_OAUTH_TOKEN` in the caller repo |
| Push to `main` rejected | Expected. Open a PR instead |
| Can't merge my own PR | Expected: I can't approve my own PR. Use the bypass merge option |
| My approval disappeared | New commits were pushed after I approved. Review and approve again |
