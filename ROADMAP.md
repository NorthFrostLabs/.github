[NorthFrost Labs](https://github.com/NorthFrostLabs) / Public roadmap

# Developer tools roadmap

Our current focus is helping developers check a proposed change before it reaches users. This roadmap tracks previews and ideas. Release decisions depend on testing and review.

## Three previews

[Follow a fictional checkout change](https://github.com/NorthFrostLabs/.github/blob/main/profile/cedar-cart.md) from the first code review to a release decision. Each example shows what a developer can check before accepting a recommendation.

| Preview | Question it helps answer |
| --- | --- |
| **Secure PR** | Can a change pass the tests and still charge the wrong shipping fee? |
| **Architecture Review** | Can the checkout calculate shipping offline without sending cart details to another service? |
| **Release Commander** | Which tests show the fix works, and what would happen if we rolled it back? |

## Under evaluation

We use 18 fictional cases, including three worked examples, to check how well these tools explain a decision. We plan to compare the other 15 cases with manual reviews. We have no performance results to report yet.

## Proposed skills

These five ideas are under review.

- **Design to Delivery** turns requirements into an implementation plan with testable milestones.
- **IaC Guardian** compares a proposed infrastructure change with a policy.
- **Dependency Governor** checks a software inventory against an advisory.
- **Incident Investigator** assembles a timeline and flags gaps in the evidence.
- **Enterprise Research** connects recommendations to sources and identifies uncertainties.

We have not set release dates for these ideas.
