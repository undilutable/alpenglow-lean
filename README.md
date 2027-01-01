# Who broke Alpenglow?

Suppose Solana's [Alpenglow](https://github.com/rogerANZA/Alpenglow-White-Paper) consensus
finalizes two conflicting blocks. Do the signed votes show who cheated? A Lean 4 answer, no `sorry`.

- **Same slot: yes.** `same_slot_fork_exposes`: at least 20% of stake signed notarization votes
  for both blocks. This assumes nothing about who is honest. Honest validators never do this
  (`honest_notar_unique`).
- **Different slots: not always.** `traceless_fork`: a validator with exactly 20% of stake forks
  the chain with one illegitimate vote. Everyone else is honest. The cheater's votes are
  exactly what it would sign in a run where every validator is honest.

## What it does not say

- **This does not break Alpenglow's safety claim.** That claim assumes *less than* 20% dishonest
  stake. The example has exactly 20%.
- **The cheater can still be caught, by other evidence.** Its vote needed a skip certificate for
  slot 4, and none exists. The example shows that its own votes are not enough.
- **Cross-slot safety below 20% is not proved here.** Others have
  [proved it in Lean](https://github.com/gatherdotfan/clean/blob/main/proofs/Proofs/AlpenglowSafety.lean).
  Here only the same-slot case is proved (`same_slot_safe`).
- **It models the white paper (v1.2), not validator code.** Agave and Firedancer may add checks.
- **Timing is left out.** The model says which votes are permitted, not when they must be sent.
  The example needs the cheater to lead slot 8 or work with its leader, and the next leader to
  build on the cheater's block.

## Verify it yourself

With [Lean](https://lean-lang.org/install/) installed, run `lake build`. The build fails if a
theorem uses `sorry` or an unexpected axiom. Then read `allowed`, `finalized` and `Deniable` in
[`Alpenglow.lean`](Alpenglow.lean) against the paper: Lean can't check that they match it.
