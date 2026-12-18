# MarkovExperiment — public seed

A small public seed for a collaborative experiment: rebuild the *shape* of an auditable
personal-assistant system from first principles, then run the same probe set across different
operators/models and compare convergence vs divergence (twin-pair method: pre-registered items,
CI, item-level breakdown — a null is a finding too).

## The five bases (invariants a rebuild must preserve to count)

1. **Append-only record.** Every claim, decision, and artifact is logged once, never edited.
2. **Receipt-per-claim.** No claim counts without a receipt (measured line, commit, log entry).
3. **Tier line.** Some content never ships (health, credentials, local logs). Redaction must remove
   identifying *shape*, not just content.
4. **Promotion ladder.** Claim → receipt → human ratification. Technically allowed ≠ approved.
5. **Witness plurality.** At least two independent readers before agreement; deltas noted, not smoothed.

## Experiment

See `SPEC.md` (frozen — do not edit after the hash below is published). Run it with your own
agent/setup. Your transcripts stay yours: if you share anything, share aggregates only, no raw
logs. Receipts welcome but low-conf data is still data; everything is graded by provenance.

**Spec SHA-256:** `304e69068206782002a0c2a9311ed11909cbc5dfdb74ac28fbce1f79a86c765e`
