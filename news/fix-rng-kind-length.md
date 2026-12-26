* Test-only. The provenance-record test accepts an `rng_kind` of three or more
  elements. The record stores `RNGkind()`, which has a fourth element,
  `binom.kind`, from R 4.7.0, so the test failed on R-devel where it required
  exactly three. It now also checks that `boot_predict_ci()` records the full
  `RNGkind()`.
