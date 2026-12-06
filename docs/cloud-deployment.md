# Cloud deployment standard

A repository participating in shared GitHub Actions workflows must implement `check-deployment-source` → `check-deployment-trust` → `plan` → `apply` for each workflow that deploys cloud resources. This covers infrastructure and application deployments that create, update, or delete cloud resources, including identity, networking, and runtime configuration. Each job requires a successful result from its predecessor and the explicit eligibility outputs below.

Pull request review and project CI follow the [shared workflow onboarding](../README.md#add-a-new-repository). They can validate or synthesize proposed changes without deployment credentials. A store-only release can build and publish an artifact under its own release approval and scoped publishing credentials. If it also provisions or modifies cloud resources, that operation needs its own deployment flow under this standard. Using a cloud identity to authenticate to a store is a publishing operation.

The caller owns its workflow, provider authentication, IAM policies and roles, environment protections, target configuration, IaC and runbook. Shared components may implement specific, documented checks with typed inputs and minimal permissions. Shared workflows must reject caller-supplied shell commands, arbitrary script paths, and other executable inputs. Each caller declares its provider-specific operations in reviewed code in its own repository.

## Deployment jobs

### `check-deployment-source`

Run first for every eligible deployment attempt, without cloud credentials or permission to mint cloud OIDC tokens. Accept a successful result from the designated validation workflow for a push to the same repository's protected deployment branch. For `workflow_run`, verify the upstream workflow identity, event, conclusion, head repository, branch, and `head_sha`. Use that upstream SHA as the source. A repository may also allow manual dispatch from its protected deployment branch. Resolve the dispatched SHA and independently verify successful validation for that exact commit on that branch. PR and fork events are ineligible for cloud deployment, including when they complete the validation workflow.

Check that the SHA is still the head of the protected deployment branch and that any checkout is at that SHA. Verify the configured target and both the planning and apply environments, including the apply environment's branch restriction and required reviewer protection. Pass the verified SHA and target to downstream jobs. An eligible run with stale source, missing or invalid protection, or an unverifiable read fails here.

### `check-deployment-trust`

After source verification, use short-lived, narrowly scoped read-only access to inspect deployed trust for the verified target. Compare the provider identity federation, role or service account permissions, and other deployment prerequisites covered by the caller's trust configuration against reviewed definitions at the verified SHA. Use live configuration or an authoritative provider-managed representation that accounts for out-of-band drift. Authenticate to the expected account or project and confirm its identity before trusting the result.

| Result | Pipeline behavior |
| --- | --- |
| Verified match | Succeed with `trust_status=match`. `plan` may run. |
| Confirmed mismatch | Succeed with an explicit mismatch status. Skip `plan` and `apply` before any deployment asset upload, change set creation, or apply approval request. |
| Trust cannot be established | Fail. This includes credential or token exchange errors, access denial, timeouts, unexpected missing resources or ambiguous not-found responses, malformed data, and any inconclusive comparison. A missing prerequisite can count as a mismatch only when an authorized read definitively establishes its absence in the intended target. |

For a confirmed mismatch, add **Deployment skipped** to the run summary. Identify the unmet prerequisite and target using safe identifiers, link the reviewed trust definition or validation artifact, and link the caller's administrator instructions and manual rerun entry point. An authorized administrator reviews and corrects trust separately, then starts a fresh run for the current validated revision. Publish error summaries with enough context to diagnose failed reads or authentication while keeping credentials and sensitive policy details out of public logs.

### `plan`

Run only after an explicit verified match. Check out the verified SHA and recheck source and trust before cloud-side preparation. Use a scoped planning identity that can read state and create plan records or stage immutable assets as needed. It must be unable to execute the plan, change deployed workloads, or modify deployment trust.

Produce an immutable saved plan or a provider-native plan ID. Bind it to the source SHA, target account or project, region and stack or workspace as applicable, material inputs, artifact digests or object versions, and the workflow run and producing attempt. Record the exact plan artifact ID and digest when transferring it between jobs. Publish a reviewable summary with the SHA, target, plan ID and changes, including replacements and deletions. Keep sensitive plan files and payloads in access-controlled storage. Set `has_changes=true` only for a valid plan with changes. When the provider confirms there are no changes, set `has_changes=false` and skip `apply`. A planning error fails the run.

### `apply`

Run only for a successful plan with changes, after an authorized human approves that specific plan and target. Use a protected GitHub environment with required reviewers or an equivalent enforced approval gate, with apply credentials unavailable until approval. The reviewer must be able to inspect the plan summary before deciding. PR approval and a manual dispatch serve different purposes and cannot authorize apply. [GitHub deployment review](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/review-deployments)

After approval and before any mutation, reverify the exact checkout, freshness of the protected branch head, target, environment protections, and deployed trust. Retrieve the plan by its immutable identifier, verify its provenance and integrity against the approved plan, and verify that the provider still considers it executable against the intended target and state. Use a separate, target-scoped apply identity to execute exactly that plan with the reviewed inputs and assets. Serialize deployments per target and use the provider's state lock or equivalent where available. A failed recheck, expired or superseded plan, or changed source, trust, inputs, or state blocks apply. Start a fresh plan and obtain new approval. After a partial apply, inspect provider state before planning again.

## Caller acceptance checklist

- [ ] The workflow exposes all four jobs in order. Verify that rejected events, stale or unvalidated SHAs, and missing protection stop before cloud access.
- [ ] Verify trust match, confirmed mismatch, and indeterminate outcomes. A mismatch produces actionable recovery links and no plan or approval request. Auth, API, or comparison errors fail.
- [ ] The caller owns least-privilege provider policies. Check that trust inspection is read-only, planning cannot apply, apply needs approval, and the provider restricts federated access to the intended repository and deployment context.
- [ ] The reviewer can identify the exact source, target, plan, and changes. Verify that no-change plans skip apply and a changed, missing, expired, or mismatched plan or asset cannot be applied.
- [ ] Verify that changed source or trust after approval blocks mutation. Confirm that target concurrency, provider locking where available, and retry behavior preserve the plan-to-approval binding.
- [ ] Document how to update trust separately, start a fresh run, and recover from failure. Keep PR review, required CI, and store-only publishing independent of the cloud deployment gates.

## Provider examples and adoption

### AWS with CDK and CloudFormation

Scope GitHub OIDC trust to the intended repository and environment using the provider's audience and subject conditions. Use a read-only role or session for trust inspection, a planning role to synthesize CDK and create a CloudFormation change set, and a separate approved apply role to verify and execute the reviewed change set by ARN. If the plan stages an asset, pin its checksum and object version. Keep the IAM trust stack and scoped CloudFormation execution role under separate administrator control. [AWS OIDC configuration](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws), [CloudFormation change set execution](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets-execute.html)

- `infra-foundation` is the first AWS adoption in progress. Its four-job implementation is proposed in [PR #13](https://github.com/yepengfan/infra-foundation/pull/13).
- `obsidian-workflow-infra` already uses an approval-gated AWS change-set workflow. Its source and trust checks are not yet separate jobs under this standard. [Current workflow](https://github.com/yepengfan/obsidian-workflow-infra/blob/main/.github/workflows/plan-and-apply.yml)

### Future GCP with Terraform

Use Workload Identity Federation with GitHub OIDC and conditions scoped to the caller repository and authorized deployment context. Use distinct, least-privilege identities for read-only trust inspection, planning, and applying. Check the live identity pool provider, service account bindings, and required project or state access against the reviewed Terraform configuration. Plan against the intended project and locked backend with `terraform plan -out=PLAN`. Store the sensitive saved plan privately, record its digest, and expose a redacted change summary for approval. After approval and rechecks, use `terraform apply PLAN` on that exact saved plan. [Google Cloud federation for deployment pipelines](https://docs.cloud.google.com/iam/docs/workload-identity-federation-with-deployment-pipelines), [Terraform saved plans](https://developer.hashicorp.com/terraform/cli/commands/plan), [Terraform apply](https://developer.hashicorp.com/terraform/cli/commands/apply)

- `lc-zen-mode` has a store-only Chrome Web Store release workflow. Its separate GCP Terraform and bootstrap work does not constitute adoption of this cloud deployment workflow. The GCP example above is a future implementation pattern. [Store release workflow](https://github.com/yepengfan/lc-zen-mode/blob/main/.github/workflows/release.yml), [GCP bootstrap PR #12](https://github.com/yepengfan/lc-zen-mode/pull/12)
