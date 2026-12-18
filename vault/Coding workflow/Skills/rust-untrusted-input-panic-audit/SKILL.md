---
name: rust-untrusted-input-panic-audit
description: "Audit Rust HTTP/query/string parsing code for panic-on-edge-input bugs and add regression tests."
owner: user
updated: 2026-12-06
---

1. Grep untrusted-input paths for panic-prone std calls: `.parse::<f64>()`/`::<u64>()` followed by `.clamp()`, `Duration::from_secs_f64`, `Instant::now() - Duration::...`, direct `&str[a..b]` slicing, and `bytes[i]` indexing without bounds checks.
2. For each float used in timing/duration, verify `is_finite()` before clamp; NaN and +/-inf must map to a safe default rather than reach `Duration::from_secs_f64`.
3. Replace wall/monotonic clock subtraction with `timestamp.elapsed()` / `saturating_sub` comparisons so low-uptime hosts cannot underflow-panic.
4. For percent-decoding or other byte-oriented parsing, decode on `&[u8]` first and convert with `std::str::from_utf8`; never slice a `str` at computed byte offsets that may land mid-codepoint.
5. Confirm with targeted unit tests: NaN/inf query values, `%` followed by multibyte UTF-8, empty and negative numeric query fields, and a clock value at/near zero elapsed.
6. Run the project's real test/lint command (e.g. `cargo test --no-default-features` plus the repo's clippy lint set) and re-run after the final edit before reporting.
