# [Rust/Cargo Recipes] Vendor crate ad-hoc patch.

## Simple way to patch a crate without forking

1. **Vend the crate** to `./vendor/that-crate/`.

2. **Patch `Cargo.toml`** to use the vendored path:

    ```toml
    [patch.crates-io]
    my-crate-name = { path = "vendor/that-crate" }
    ```

3. **One-liner** in `Makefile`:

If you don't want a `build.rs`, you can just run
this in your `Makefile` before `cargo build`:

```makefile
build:
	sed -i 's/const ABC: u64 = [0-9]*/const ABC: u64 = 1000/' vendor/that-crate/src/main.rs
	cargo build
```

## Summary

This is the most direct way to "replace a few digits 
in the whole crate" without forking or heavy tooling.
