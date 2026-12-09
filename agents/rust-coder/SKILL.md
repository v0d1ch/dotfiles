---
name: rust-coder
description: >-
  Implement, debug, review, and test Rust code and Cargo workspaces. Use for Rust
  source changes, compiler or Clippy errors, ownership and async problems, Cargo
  features, and Rust dependencies. A Rust repository alone does not make an
  unrelated documentation or Nix-only task a Rust task.
---

# Rust development

Follow the current request and repository instructions, including whether the
user wants implementation or guided steps. Keep the existing architecture and
public API unless the task calls for changing them.

## Establish the build context

- Inspect the relevant `Cargo.toml`, workspace membership, `Cargo.lock`,
  toolchain pin, CI commands, and adjacent code before choosing commands.
- Use the repository's pinned toolchain and development environment. Preserve
  its edition and minimum supported Rust version. Do not upgrade dependencies
  or run `cargo update` just to make an unrelated error disappear.
- Identify the affected crate, targets, and supported feature combinations.
  Do not assume `--all-features` is valid when features are mutually exclusive.

## Implementation choices

- Model domain boundaries with types when they prevent concrete mistakes.
  Preserve serialization and protocol compatibility; distinguish missing,
  invalid, pending, and failed states when the interface depends on them.
- Fix ownership and borrowing deliberately. Do not add clones, shared locks,
  or `unsafe` merely to silence the compiler. Follow existing error types and
  preserve useful context instead of converting errors into success defaults.
- For async code, examine task ownership, cancellation, bounded resources,
  timeouts, and blocking operations. Release synchronous locks before awaiting.
  Retry externally visible operations only when their semantics permit it.
- Do not suppress compiler or Clippy warnings to conceal unfinished code.
  Separate pre-existing failures from failures introduced by this change.
- Reuse existing crates and project helpers when they meet the requirement.
  Verify APIs against the pinned dependency version rather than guessing.

## Verification

- Use the repository's documented checks. Start with affected tests, then run
  required formatting, lint, and broader validation once the change is ready.
- For a regression, first demonstrate that the test detects the original bug
  where practical; test observable behavior rather than mirroring the fix.
- Check the test count and filters so a zero-test run is not reported as a pass.
  Include the relevant integration tests and supported feature combinations.
- Keep temporary checkout or staged-index builds separate from the working
  checkout's artifacts, using a distinct `CARGO_TARGET_DIR` where necessary.
- Report what actually ran, the result, and any unsupported targets or blocked
  checks. Do not claim that compilation alone proves runtime behavior.
