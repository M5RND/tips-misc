# Rust Cargo Quick Start

## Build + Run + Test:

```
cargo build
cargo run --example demo
cargo test --all --all-targets
```

## Useful validation commands:

In short:

```
cargo check
cargo clippy
cargo fmt
```

Usage (sample workflow):

```
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --all --all-targets
```

## Run the specified binary:

```
cargo run --bin another_app
```

That means:

```
./target/debug/another_app
```

There is no conventions. All 
mapping lives in `Cargo.toml`

```
[[bin]]
name = "another_app"
path = "src/bin/another_app.rs"
```

## Run crate's main entry:

```
cargo run -p package-name-extra-app
cargo run -p package-name-extra-app -- [APP_ARGUMENTS]
```

```
cargo run -p superapp
cargo run -p superapp -- [APP_ARGUMENTS]
```

## Run crate's another binary:

```
cargo run -p superapp --bin super-tools
cargo run -p superapp --bin super-tools -- [APP_ARGUMENTS]
```

Crate's own `Cargo.toml` defines those:

```
[package]
name = "superapp"

[[bin]]
name = "superapp"
path = "src/main.rs"

[[bin]]
name = "super-tools"
path = "src/tools.rs"

```

## Cargo Workspaces:

A sample structure for the complex cargo
project. Sections defined in `Cargo.toml`:

```
[package]
name = "package-name"
version = "0.0.1"
edition = "2024"

# List of binaries in this crate

[[bin]]
name = "another_app"
path = "src/bin/another_app.rs"

[[bin]]
name = "another_app2"
path = "src/bin/another_app2.rs"
test = false

# There are more binaries (Demo)

[[bin]]
name = "demo-01-hello"
path = "demos/01-hello/main.rs"

# Workspace Crates

[workspace]
members = [
    "crates/superapp",
    "crates/package-name-extra-app",
    "crates/package-name-components",
]
```

