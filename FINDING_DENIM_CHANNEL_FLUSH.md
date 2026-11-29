# Finding: Denim same-second stale batch dropped without channel flush

## Summary

After Denim activation, `BatchValidator` can drop invalid same-second `SingleBatch` values that parent to a canonical ancestor other than the safe head, without flushing the channel. Holocene and the rest of the validator flush the channel on invalid singular batches. That mismatch lets poisoned channel data linger and can stall safe-head derivation until the sequencing window forces empty batches or new data arrives.

## Severity

**Low** (recommended) — consistency / liveness stall, not invalid output-root acceptance or honest-node chain split.

Contest mapping: does **not** meet Critical (“invalid root acceptance/finalization” or “permanent chain split”) on its own. May qualify as **Medium** only if a PoC shows sustained inability to confirm transactions (30s+) from a realistic batcher payload on the in-scope devnet.

## Affected component

| Item | Location |
|------|----------|
| **Crate** | `base-consensus-derive` |
| **Stage** | `BatchValidator` (Holocene / post-Holocene pipeline) |
| **File** | `crates/consensus/derive/src/stages/batch/batch_validator.rs` |
| **Scope tag** | Offchain v1.6.0-rc.9 — derivation |

## Root cause

Denim allows up to five L2 blocks per whole second (`NATIVE_SUBSECOND_BLOCK_INTERVAL_MILLIS = 200`). Batches must extend the current safe head (`parent_hash == safe_head.hash`). The validator also rejects batches that target the correct **timestamp** but parent to an **earlier block in the same second** on the canonical chain (stale sibling in the second).

That rejection used an early return with `PipelineError::NotEnoughData` only. Invalid batches that fail `check_batch` with `BatchValidity::Drop` call `self.prev.flush()` first (per Holocene channel rules). The ancestry shortcut skipped `flush()`.

```rust
// Before fix (behavior)
if ancestor_hash == next_batch.parent_hash {
    return Err(PipelineError::NotEnoughData.temp()); // no flush
}

// Other invalid batches
BatchValidity::Drop(_) => {
    self.prev.flush();
    return Err(PipelineError::NotEnoughData.temp());
}
```

## Impact

1. **Safety:** A dishonest batcher still cannot convince an honest node to apply the stale batch (parent ≠ safe head; batch is dropped).
2. **Liveness:** Remaining bytes in the current channel may be re-decoded and re-rejected in a loop, delaying derivation versus a flushed channel.
3. **Parity:** Sequencer paths that flush on channel invalidity diverge from this Holocene validator path under Denim.

Trusted sequencer compromise is generally out of scope; the interesting case is **malformed or adversarial L1 batch data** in a channel (within batcher trust assumptions for DA).

## Proof of concept

### Unit test (in-repo, no devnet)

Existing coverage encodes the intended behavior:

- `test_denim_validator_skips_same_second_stale_batch` in `batch_provider.rs` — queues stale then valid batches; expects flush on stale drops.
- `test_denim_validator_ancestry_stops_at_genesis_and_second_boundary` / `test_denim_validator_retries_then_flushes_unknown_parent` in `batch_validator.rs` — ancestry flush expectations.

Run:

```bash
cargo test -p base-consensus-derive \
  test_denim_validator_skips_same_second_stale_batch \
  test_denim_validator_retries_then_flushes_unknown_parent
```

### Devnet narrative (for competition PoC if required)

1. `just devnet up everest`
2. After Denim activation, craft a channel (malicious batcher or instrumented batcher) containing a `SingleBatch` for block `N+1` with:
   - `timestamp = rollup.l2_block_timestamp(N+1)` (same whole second as parent),
   - `parent_hash = hash(N-1)` (canonical ancestor in that second, not `hash(N)`).
3. Observe validator logs: `Dropping same-timestamp batch built on a canonical ancestor`.
4. **Before fix:** channel not flushed; repeated decode attempts on related channel data.
5. **After fix:** `flushing channel` log + `prev.flush()`; derivation proceeds to the next valid batch or empty-batch path.

Do not mock L1 provider or preimage oracle beyond what the competition allows; unit tests above satisfy the proof-program exception for derivation logic.

## Recommended fix (applied in this workspace)

On the ancestry drop branch, call `self.prev.flush()` and align log level with other invalid-batch drops (`warn!`).

**Diff hunk:**

```diff
                 if ancestor_hash == next_batch.parent_hash {
-                    debug!(..., "Dropping same-timestamp batch built on a canonical ancestor");
+                    warn!(..., "...; flushing channel");
+                    self.prev.flush();
                     return Err(PipelineError::NotEnoughData.temp());
                 }
```

**Test update:** `test_denim_validator_skips_same_second_stale_batch` asserts `prev.flushed` after the first stale drop.

## Suggested submission title

`BatchValidator omits channel flush when dropping Denim same-second stale batches`

## Known issues / duplicates

Not listed in contest KI table (KI-05 covers queue reset stalls, different mechanism). If judges treat this as duplicate of generic “derivation reset stall,” cite the **missing Holocene flush** as the distinct defect.

## Reporter checklist

- [x] Root cause identified
- [x] Fix implemented + test expectation updated
- [ ] `cargo test -p base-consensus-derive` on CI or local Rust toolchain
- [ ] Optional: devnet log capture for Immunefi/Cantina-style evidence