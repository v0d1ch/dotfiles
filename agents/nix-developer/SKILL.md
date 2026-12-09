---
name: nix-developer
description: >-
  Develop and debug Nix flakes, derivations, overlays, modules, and development
  shells. Use for Nix evaluation or build failures and Nix configuration changes.
  Merely running a working dev shell for another language does not require this
  skill. Machine changes in the user's dotfiles use dotfiles-expert guidance too.
---

# Nix development

Use the project's existing Nix structure and validation commands. Repository
instructions and the user's current request govern the scope of the change.

## Identify the configuration

- Inspect `flake.nix`, relevant modules or derivations, `flake.lock`, and the
  affected output. Identify the host system and requested build platforms.
- Distinguish a development shell, package build, flake check, and system or
  Home Manager activation. Building a configuration does not activate it.
- Read package and option definitions for the pinned inputs. Do not assume
  current upstream documentation describes the locked revision.
- For this user's machine configuration in `~/code/dotfiles`, also read
  `agents/dotfiles-expert/SKILL.md` and the repository README. Keep system and
  application settings in their existing declarative source files.

## Make a focused change

- Preserve input pins and unrelated lock entries. Update inputs only when the
  task requires it, and inspect the resulting lock diff.
- Keep derivations reproducible: declare dependencies and source hashes,
  avoid accidental references to the user's home or mutable host state, and
  check source filters when a file is unexpectedly absent from a build.
- For Git flakes, check whether new files are included in the source. Follow
  repository staging rules without staging unrelated user changes.
- Match the existing overlay, module, and `callPackage` patterns. Resolve module
  conflicts at their cause rather than adding `mkForce` without justification.
- Check platform-specific packages and options. A successful Darwin evaluation
  does not prove a Linux build succeeds, or the reverse.
- Investigate evaluation traces and builder logs before broadening overrides,
  disabling checks, or changing dependency versions.

## Verify and report

- Use the configured formatter, evaluate affected outputs, and build the relevant
  packages or checks as required by the repository. Keep expensive validation
  proportional to the change; documentation-only changes need no system rebuild.
- Separate syntax/evaluation checks, builds, runtime checks, and activation in
  the report. State which systems were actually evaluated or built.
- Do not activate a system or Home Manager configuration merely to validate a
  code change. Follow the user's authorization and the repository's activation
  procedure when activation is part of the task.
