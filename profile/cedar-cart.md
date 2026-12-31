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

| Order | Proposed fee | Fixed fee |
| ---: | ---: | ---: |
| $49.99 | $5 | $5 |
| **$50.00** | **$5** | **$0** |
| $50.01 | $0 | $0 |

The offline example checks every cent from $0 through $100. The proposed calculation disagrees with the rule once. The corrected calculation agrees at all 10,001 amounts.

</details>

## Three reviews of the same checkout

1. **Code review.** Request a fix. Add a test for exactly $50, where the fee must be zero. Keep both neighboring tests.
2. **Architecture review.** Calculate the fee on the device. The rule needs just the subtotal, so the checkout can work offline and keep cart details local.
3. **Release planning.** Treat the fix as a patch. Verify all three subtotals before release. Rolling back to the faulty comparison would bring back the $5 charge.

These are worked examples using a fictional store. [Try the interactive version](https://frost9223.github.io/work/devpilot.html) to compare the proposed and corrected fees at each subtotal.

[Explore the roadmap](https://github.com/NorthFrostLabs/.github/blob/main/ROADMAP.md) · [Visit NorthFrost Labs](https://github.com/NorthFrostLabs)
