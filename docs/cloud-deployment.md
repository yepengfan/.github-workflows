# Cloud deployment standard

Repositories using shared GitHub Actions workflows must run `check-deployment-source` → `check-deployment-trust` → `plan` → `apply` for every workflow that changes cloud resources. Each job gates the next.

[PR review and CI](../README.md#add-a-new-repository) use no deployment credentials. Store-only publishing has its own approval and scoped credentials, even when it uses a cloud identity. Cloud provisioning for a release follows this standard in a separate workflow.

Callers own provider credentials, permissions, target settings, and deployment code. Shared checks use typed inputs and minimal permissions. Keep shell commands and script paths out of shared workflow inputs.

## Deployment jobs

### `check-deployment-source`

Automatically start the deployment checks and plan for each affected platform after successful validation of a revision pushed to the caller's protected `main` branch. Treat changes to a platform's deployment inputs, including shared inputs it uses, as affecting that platform. Before cloud access, verify the upstream workflow, event, conclusion, repository, branch, and exact head SHA. Manual recovery must independently verify the same successful `main` validation for the exact revision it will deploy. Exclude PR and fork runs.

Verify the SHA is still the latest revision on `main` that affects the platform and matches any checkout. A newer affected revision makes the old revision stale even while validation of the newer one is pending. Check the target, branch restrictions on both deployment environments, and apply reviewer protection. Fail if an eligible run cannot verify any of these.

### `check-deployment-trust`

After source passes, use short-lived read-only access to compare deployed identity and permission settings for the verified target against reviewed definitions at that SHA.

- **Match.** Set `trust_status=match` and allow planning.
- **Confirmed mismatch.** Skip plan and apply before staging assets or requesting approval. Report **Deployment skipped** in the run summary, name the unmet prerequisite, and link the reviewed definition, administrator fix instructions, and rerun entry point. An administrator corrects trust separately, then starts a fresh run.
- **Unknown.** Fail on authentication, read, or comparison errors. Treat absence as a mismatch only if an authorized read confirms it in the intended target.

### `plan`

Plan only on a verified match. Recheck source and trust, then use scoped credentials that can prepare a plan and stage immutable assets but cannot apply or change trust. Bind the saved plan or provider plan ID to the source SHA, target, inputs, asset versions or digests, and producing run and attempt. Protect sensitive artifacts and publish a summary with the exact plan ID and changes. End a confirmed no-change run without requesting approval. Fail on planning errors.

A newer affected revision can plan while an older approval is pending. It must proceed without anyone acting on the older approval. Each platform advances independently, including when another platform is waiting for approval or applying.

### `apply`

Only a plan with changes requires approval. Require the owner to approve that exact saved plan and target through a protected environment or equivalent gate before releasing apply credentials. After approval, serialize resource mutations per target and use provider state locking where available. At the point of starting apply, while holding the exclusive right to mutate, verify the checkout and source freshness, recheck target, protection, and trust, and verify the plan's integrity and validity against current state. Use a separate scoped identity to execute exactly the approved plan. A failed recheck blocks all mutations and requires a fresh plan and approval if changes remain. Clicking a stale approval must never change resources, including when an approved run waited for another apply to finish. [GitHub deployment review](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/review-deployments)

Once an apply starts, let it finish. Any plan another run made for the same target before or during that apply is stale, along with its approval, even if its source is still current, the provider still accepts it, and the apply changed no state. After the apply finishes and the latest affected revision passes validation, generate a fresh plan for that revision. End on no change. If changes remain, require fresh owner approval of that exact saved plan through the protected gate.

## Caller acceptance checklist

- [ ] Verify that successful validation on `main` automatically starts checks and planning for each affected platform. Test manual recovery with matching, unvalidated, and stale revisions, inadequate protections, and all three trust outcomes.
- [ ] Verify scoped trust, plan, and apply credentials, and review the mismatch recovery and rerun links.
- [ ] Verify that no-change plans end without approval and that only owner approval of the exact saved plan and target can permit a mutation.
- [ ] Leave a platform's plan A awaiting approval and validate a newer affected revision B. Verify B can plan with A's approval untouched and clicking A's approval changes no resources. Test failed rechecks after approval or a retry when source, trust, state, or artifacts change.
- [ ] Attempt to approve waiting plan A while validation of newer revision B for the same target is pending. Verify the approval changes no cloud resources and cannot make A eligible to apply again.
- [ ] Push a newer affected revision B while A is applying to the same target. Keep B's validation pending until A finishes. Verify A finishes uninterrupted and planning waits for B to pass validation.
- [ ] Approve plan B while A is still applying to the same target. Verify the queued B cannot apply during or after A using that approval, even if A changes no state and the provider still accepts plan B for the current revision. Verify B generates a fresh plan after A finishes and requires fresh protected approval of that exact plan if changes remain.
- [ ] Verify that a fresh post-apply plan with no changes ends without requesting approval.
- [ ] Leave one platform waiting for approval or executing an apply. Verify another affected platform can plan and apply independently after its own gates pass.

## Provider examples and adoption

- **AWS.** Scope OIDC to the repository and environment. Compare deployed IAM trust, create a CloudFormation change set from reviewed CDK inputs, and execute the reviewed change set by ARN. `infra-foundation` adopted the four jobs in [PR #13](https://github.com/yepengfan/infra-foundation/pull/13). `obsidian-workflow-infra` still uses its existing [approval-gated change-set workflow](https://github.com/yepengfan/obsidian-workflow-infra/blob/main/.github/workflows/plan-and-apply.yml).
- **Future GCP.** Check Workload Identity Federation and service account bindings. Save a private Terraform plan with `terraform plan -out=PLAN` and apply the approved file with `terraform apply PLAN`. LC Zen Mode's [store release](https://github.com/yepengfan/lc-zen-mode/blob/main/.github/workflows/release.yml) and [GCP bootstrap](https://github.com/yepengfan/lc-zen-mode/pull/12) are separate from future adoption. [Google Cloud federation](https://docs.cloud.google.com/iam/docs/workload-identity-federation-with-deployment-pipelines), [Terraform saved plans](https://developer.hashicorp.com/terraform/cli/commands/plan)
