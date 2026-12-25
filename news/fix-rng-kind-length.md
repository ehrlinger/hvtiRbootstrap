* Test-only. The provenance-record test accepts an `rng_kind` of three or more
  elements. The record stores `RNGkind()`, which R-devel extends to four, so
  the test failed on R-devel where it required exactly three.
