[NorthFrost Labs](https://github.com/NorthFrostLabs) / Public roadmap

# Developer tools roadmap

Our current focus is helping developers check a proposed change before it reaches users. This roadmap tracks previews and ideas. Release decisions depend on testing and review.

**Current stage: offline preview.** The four core AI repositories are public source, not production services. They use synthetic examples. Owner records, client inputs, raw evaluation answers, credentials and other restricted evidence stay outside public repositories, issues, logs and artifacts.

## Available to explore

| Preview | What you can do |
| --- | --- |
| [Secure PR](https://github.com/NorthFrostLabs/agent-skills/blob/main/skills/northfrost-secure-pr/SKILL.md) | Compare a patch with its requirement and identify gaps in the tests. |
| [Architecture Review](https://github.com/NorthFrostLabs/agent-skills/blob/main/skills/northfrost-architecture-review/SKILL.md) | Compare design options against constraints such as privacy and offline use. |
| [Release Commander](https://github.com/NorthFrostLabs/agent-skills/blob/main/skills/northfrost-release-commander/SKILL.md) | Draft release notes, a verification checklist and a rollback plan. |

[Walk through all three previews with the same checkout example](https://github.com/NorthFrostLabs/.github/blob/main/profile/cedar-cart.md).

## Under evaluation

The [evaluation project](https://github.com/NorthFrostLabs/agent-evals) includes three worked examples and 15 separate test cases. The [comparison plan](https://github.com/NorthFrostLabs/agent-evals/blob/main/COMPARISON.md) pairs each test case with a manual task. This is a test design. No performance results are claimed.

## Engineering checkpoints

These are proposed review dates, not commitments to ship or to activate a client. Offline engineering can continue while the required access and safety evidence is outstanding.

| Target | Work | Evidence needed before proceeding |
| --- | --- | --- |
| 5 January 2027 | Reconcile the public-source scope (K06) | Confirm the four public repositories, correct outdated guidance, verify effective access and the restricted evidence boundary. Resolve or document exclusions in the separate owner record. |
| 15 January 2027 | Review policy, repository controls and the evaluation candidate | Review the exact three preview packages, scope, tests and rollback/withdrawal procedures. Distinguish local results from hosted enforcement evidence. |
| 22–29 January 2027 | Review readiness and choose the next trial stage | Record unresolved requirements and decide whether to continue offline, defer or authorize a bounded synthetic trial only after its controls are verified. |
| February–June 2027 | Evaluate, expand and automate in stages | Compare outcomes with manual baselines, validate additional skills on separate synthetic inputs, and test recovery and safe withdrawal before any broader release decision. |

Relevant engineering work lives in [AI Policy](https://github.com/NorthFrostLabs/ai-policy), [Agent Skills](https://github.com/NorthFrostLabs/agent-skills), [Agent Evals](https://github.com/NorthFrostLabs/agent-evals) and [Enterprise Workflows](https://github.com/NorthFrostLabs/enterprise-workflows).

### Proposed public verification path

The earlier private-repository release procedures are historical evidence. Their visibility-gated jobs do not verify a public revision when they skip. A separate public-safe check design should be reviewed before enabling hosted automation:

1. **Validate locally first.** Check exact source revisions, pinned dependencies, the existing four-repository synthetic suite and staged-file privacy rules in an isolated workspace. Include the passing cases and a deliberately invalid fixture that must fail.
2. **Design for untrusted pull requests.** Use a disposable hosted runner, least-privilege read permissions, pinned actions and no privileged execution of unreviewed contributor code. Do not use a privileged pull-request trigger, inherited secrets, production credentials, write tokens or private evidence as inputs.
3. **Keep public verification separate from delivery.** Limit the check to synthetic fixtures and public source. Do not publish release assets, raw evaluation answers or private reports. Do not sign, deploy, install a client or connect a live service as part of PR validation.
4. **Prove the gate.** Verify a known-good candidate passes and a broken candidate fails on the exact reviewed revision. Record only public-safe outcomes and distinguish skipped, missing and failed checks from passed checks. Review branch enforcement separately from the workflow result.
5. **Review before enabling.** A proposed workflow is not an active control. Keep the existing private delivery path gated; require a separate owner review of the proposed workflow, execution scope, cost and stop procedure. Restore the last reviewed configuration or disable the new check if it regresses.

The [local workflow checks](https://github.com/NorthFrostLabs/enterprise-workflows#check-staged-files-before-committing) are a starting point, not proof of hosted enforcement. No new hosted workflow or release is enabled by this roadmap.

## Proposed skills

The [proposal catalog](https://github.com/NorthFrostLabs/agent-skills/blob/main/proposals/README.md) describes five ideas and 25 fictional inputs for reviewing them.

- **Design to Delivery** turns requirements into an implementation plan with testable milestones.
- **IaC Guardian** compares a proposed infrastructure change with a policy.
- **Dependency Governor** checks a software inventory against an advisory.
- **Incident Investigator** assembles a timeline and flags gaps in the evidence.
- **Enterprise Research** connects recommendations to sources and identifies uncertainties.

These proposals sit outside the three-skill preview. None has a committed release date.
