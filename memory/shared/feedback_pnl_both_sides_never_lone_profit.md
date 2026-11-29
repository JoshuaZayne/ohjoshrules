---
name: feedback-pnl-both-sides-never-lone-profit
description: "Never headline a 'profit if target hit' as the profit; every P&L or what-if answer shows open P&L now, target case, stop case, fees, odds and expected value, and reconciles with the broker's own account value"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 91289bf2-7e78-473d-a1f7-297fdb2dcefb
  modified: 2026-11-29T11:16:26.021Z
---

On 2026-11-23 I answered "what would my profit be if I held 20 contracts of 6ah27 and sold at the 55 aema?" with "Profit: 8,604 on 20" and "the realistic figure is about 8,600" (and +680 / +4,528 / +17,644 for other exits). Those were IF-the-line-is-reached numbers with no odds, no equal-weight loss case and no fees; the odds run minutes later showed no evidence the lines get reached. On 2026-11-29 the owner found IBKR ***813 down about 1.3k to 1.5k (peak ~83k, now ~81.5k) and was furious ("why the fuck did you lie to me").

**Why:** the owner sets targets and sizes trades from these numbers; a conditional best case read as an expected gain cost real money and trust.

**How to apply:**
1. Never write "profit" alone for a hypothetical exit. Always label it "IF price reaches X".
2. Every P&L or what-if answer has, in this order:
   1. open P&L now at the closing side of the book
   2. P&L if the target is hit, net of round-trip fees
   3. P&L if the stop is hit, or "NO STOP GIVEN" with the loss at a stated adverse move
   4. break even including fees
   5. the odds from `rusttos-levels odds`, or "UNKNOWN"
   6. the expected value, or "cannot be computed"
3. Before stating any account P&L, use the broker's own numbers: net liquidation, realized and unrealized P&L. Say plainly when the machine lacks them. IBKR ***813 was never snapshotted and its fills placed outside RustTOS were not stored (fix branch agent/pnl-truth, started 2026-11-29).
4. Related: [[feedback-verifiable-claims]], [[project-rusttos-no-paper-account-anywhere]].
