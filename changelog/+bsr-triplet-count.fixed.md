Fix out-of-bounds memory access on the CPU when the `count` array passed to `warp.sparse.bsr_set_from_triplets()` is
negative or larger than the number of triplets. The count is now clamped to the valid range.
