# Cloud deployment standard

Repositories using shared GitHub Actions workflows must run `check-deployment-source` → `check-deployment-trust` → `plan` → `apply` for every workflow that changes cloud resources. Each job gates the next.

[PR review and CI](../README.md#add-a-new-repository) use no deployment credentials. Store-only publishing has its own approval and scoped credentials, even when it uses a cloud identity. Cloud provisioning for a release follows this standard in a separate workflow.

Callers own provider credentials, permissions, target settings, and deployment code. Shared checks use typed inputs and minimal permissions. Keep shell commands and script paths out of shared workflow inputs.

## Deployment jobs

### `check-deployment-source`

Before cloud access, require successful validation of the exact commit from a push to the caller's protected deployment branch. For `workflow_run`, verify the upstream workflow, event, conclusion, repository, branch, and head SHA. Manual dispatch from that branch must independently verify validation for the dispatched SHA. Exclude PR and fork runs.

Verify the SHA is still the branch head and matches any checkout. Check the target, branch restrictions on both deployment environments, and apply reviewer protection. Fail if an eligible run cannot verify any of these.

### `check-deployment-trust`

After source passes, use short-lived read-only access to compare deployed identity and permission settings for the verified target against reviewed definitions at that SHA.

- **Match.** Set `trust_status=match` and allow planning.
- **Confirmed mismatch.** Skip plan and apply before staging assets or requesting approval. Report **Deployment skipped** in the run summary, name the unmet prerequisite, and link the reviewed definition, administrator fix instructions, and rerun entry point. An administrator corrects trust separately, then starts a fresh run.
- **Unknown.** Fail on authentication, read, or comparison errors. Treat absence as a mismatch only if an authorized read confirms it in the intended target.

### `plan`

Plan only on a verified match. Recheck source and trust, then use scoped credentials that can prepare a plan and stage immutable assets but cannot apply or change trust. Bind the saved plan or provider plan ID to the source SHA, target, inputs, asset versions or digests, and producing run and attempt. Protect sensitive artifacts and publish a summary with the exact plan ID and changes. Skip apply for a confirmed no-change plan. Fail on planning errors.

### `apply`

Require human approval of the specific plan and target through a protected environment or equivalent gate before releasing apply credentials. After approval, verify the checkout and branch head against the approved SHA, recheck target, protection, and trust, and verify the plan's integrity and validity against current state. Use a separate scoped identity to execute exactly that plan. Serialize deployments per target and use provider state locking where available. A failed recheck blocks apply and requires a fresh plan and approval. [GitHub deployment review](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/review-deployments)

## Caller acceptance checklist

- [ ] Test the four job gates with rejected or stale sources, inadequate protections, and all three trust outcomes.
- [ ] Verify scoped trust, plan, and apply credentials, and review the mismatch recovery and rerun links.
- [ ] Verify that no-change plans skip apply and that approval binds to the exact plan and target.
- [ ] Test that changed source, trust, state, or artifacts block apply after approval, including on retries.

## Provider examples and adoption

- **AWS.** Scope OIDC to the repository and environment. Compare deployed IAM trust, create a CloudFormation change set from reviewed CDK inputs, and execute the reviewed change set by ARN. `infra-foundation` adopted the four jobs in [PR #13](https://github.com/yepengfan/infra-foundation/pull/13). `obsidian-workflow-infra` still uses its existing [approval-gated change-set workflow](https://github.com/yepengfan/obsidian-workflow-infra/blob/main/.github/workflows/plan-and-apply.yml).
- **Future GCP.** Check Workload Identity Federation and service account bindings. Save a private Terraform plan with `terraform plan -out=PLAN` and apply the approved file with `terraform apply PLAN`. LC Zen Mode's [store release](https://github.com/yepengfan/lc-zen-mode/blob/main/.github/workflows/release.yml) and [GCP bootstrap](https://github.com/yepengfan/lc-zen-mode/pull/12) are separate from future adoption. [Google Cloud federation](https://docs.cloud.google.com/iam/docs/workload-identity-federation-with-deployment-pipelines), [Terraform saved plans](https://developer.hashicorp.com/terraform/cli/commands/plan)
