---
name: rust-style-guide
description: Apply the default Rust style when writing, modifying, refactoring, or reviewing Rust code without specific project guidance. Use rust-analyzer and stable rustfmt defaults with manually maintained item-level imports, follow the Google Rust Style Guide for comments and documentation, and check newly written code with rust-analyzer and format it with rustfmt.
---

# Rust Style Guide

Use this skill as the fallback for Rust work. Follow user instructions and
more-specific project guidance first; apply these defaults where guidance leaves
a choice unspecified.

Before choosing settings or commands, inspect applicable `AGENTS.md` files,
`Cargo.toml`, `rust-toolchain.toml` or `rust-toolchain`, `rust-analyzer.toml`,
editor settings, `rustfmt.toml` or `.rustfmt.toml`, and project validation commands.
Preserve the project's Rust edition and compiler toolchain.

## Default Style

Use the default settings and diagnostics provided by `rust-analyzer` and the
default formatting provided by stable `rustfmt`. Add one style preference:
**prefer one `use` statement per imported item**. The agent must maintain this
import granularity manually when writing or editing imports.

The reference configurations support these defaults:

- [assets/rust-analyzer.toml](assets/rust-analyzer.toml) sets
  `imports.granularity.group = "item"`.
- [assets/rustfmt.toml](assets/rustfmt.toml) leaves all formatter settings unset
  to use stable rustfmt defaults.

Use these files as references or pass the formatter configuration directly;
keep project configuration changes within the task's scope. Leave other tool
settings at their defaults unless the project specifies them.

[`rust-analyzer.toml` support](https://rust-analyzer.github.io/book/configuration.html)
varies by version. If the installed version does not load the reference setting,
apply it through the editor's `rust-analyzer.imports.granularity.group` setting or
the equivalent LSP initialization option.

Use stable rustfmt options for formatting. Do not enable `imports_granularity`,
`unstable_features`, or switch to nightly rustfmt to enforce this import rule.

## Comments and Documentation

Follow the [Google Rust Style Guide](https://google.github.io/styleguide/rustguide.html)
for comments and documentation:

- **Doc comments (`///` and `//!`)**:
  - Use `///` for item documentation (functions, structs, enums, traits, type
    aliases) and `//!` for crate-level or module-level documentation.
  - Write doc comments directly in source using standard Markdown rather than
    generating documentation via macros.
  - Document public APIs with value-adding descriptions; omit trivial
    restatements of item names (for example, self-explanatory enum variants).
  - Document panic conditions (`# Panics`), error conditions (`# Errors`),
    safety invariants for `unsafe` items (`# Safety`), and concise usage
    examples (`# Examples`) where helpful.
- **Implementation comments (`//`)**:
  - Use `//` for implementation notes, non-obvious invariants or rationale, and
    `// TODO(...)` items not intended for API consumers.
  - Mixing `///` doc comments and `//` implementation comments on the same item
    is acceptable to separate public documentation from internal notes.
  - Avoid narrating obvious code; write clear, properly punctuated prose.

## Validate Rust Changes

Every newly written or modified Rust file must be formatted with `rustfmt` and
checked by `rust-analyzer` in its crate or workspace context.

1. Manually split newly written or edited imports to one `use` statement per item.
   Prefer the project's configured commands and settings. Format affected files
   with `rustfmt`, or use `cargo fmt` for the affected packages.
2. When using the reference formatter config, resolve its absolute path and
   supply the project's edition:

   ```sh
   rustfmt --edition <project-edition> \
     --config-path /absolute/path/to/rust-style-guide/assets/rustfmt.toml \
     path/to/file.rs
   ```

3. After formatting, collect `rust-analyzer` diagnostics for all affected files
   through the project's LSP integration, including its default check-on-save
   diagnostics. For a command-line check, use
   `rust-analyzer diagnostics <workspace-root>` when supported by the installed
   version. Review diagnostic output as well as the exit status.
4. Resolve diagnostics introduced by the change and manually review the final
   imports for one `use` statement per item after formatting.
   Report formatting and analysis results, identifying any missing tools or
   components and checks that could not run. Continue checks that are available.
