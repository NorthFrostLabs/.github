[NorthFrost Labs](https://github.com/NorthFrostLabs) / Worked example

# The $5 shipping bug

Cedar Cart is a fictional store. It charges **$5 for shipping on orders under $50** and offers free shipping starting at $50. The checkout stores amounts in cents.

A developer proposes a one-character change.

```diff
- return 0 if subtotal >= 5000 else 500
+ return 0 if subtotal > 5000 else 500
```

Tests at $49.99 and $50.01 both pass. Would you approve the change?

<details>
<summary><strong>Reveal the missing test</strong></summary>

The proposed comparison excludes exactly 5,000 cents. At that amount the customer pays a $5 fee. Restore <code>&gt;=</code> and add a test for equality.

| Order | Fee before | Fee after |
| ---: | ---: | ---: |
| $49.99 | $5 | $5 |
| **$50.00** | **$5** | **$0** |
| $50.01 | $0 | $0 |

The offline example checks every cent from $0 through $100. The proposed calculation disagrees with the rule once. The corrected calculation agrees at all 10,001 amounts.

</details>

## Three reviews of the same checkout

1. **[Code review](https://github.com/NorthFrostLabs/agent-skills/blob/main/skills/northfrost-secure-pr/examples/draft.json)** identifies the changed comparison, the customer impact and the missing test.
2. **[Architecture review](https://github.com/NorthFrostLabs/agent-skills/blob/main/skills/northfrost-architecture-review/examples/draft.json)** recommends keeping the calculation on the device so checkout works offline and cart details stay local.
3. **[Release planning](https://github.com/NorthFrostLabs/agent-skills/blob/main/skills/northfrost-release-commander/examples/draft.json)** proposes a patch, lists checks for the release owner and explains why rolling back would bring the bug back.

These are prewritten examples for human review. The script uses fictional inputs and runs locally without an AI service or a live checkout.

## Run the example

Place [Agent Skills](https://github.com/NorthFrostLabs/agent-skills) and [Agent Evals](https://github.com/NorthFrostLabs/agent-evals) in the same parent directory under their original repository names. From that directory, use Python 3.12 to run the [demo script](https://github.com/NorthFrostLabs/agent-evals/blob/main/demo.py).

```sh
python3 -I -B agent-evals/demo.py
```

The output includes the fee comparison and a summary of each review. The example uses only the Python standard library.

[View the original requirement and patch](https://github.com/NorthFrostLabs/agent-skills/blob/main/skills/northfrost-secure-pr/examples/input.json) · [Explore the roadmap](https://github.com/NorthFrostLabs/.github/blob/main/ROADMAP.md)
