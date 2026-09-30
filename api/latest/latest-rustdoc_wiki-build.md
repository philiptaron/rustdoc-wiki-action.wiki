# `rustdoc_wiki::build`

Builds [rustdoc JSON](https://doc.rust-lang.org/nightly/rustdoc/unstable-features.html#-w--output-format-output-format) for the crates to document.

Which crates, and with which features, comes from `cargo metadata` and each crate's
[`[package.metadata.docs.rs]`](https://docs.rs/about/metadata), so a crate documents itself the way it does
on docs.rs.

## Structs

### struct `Build`

```rust
pub struct Build<'a> {
    pub workspace: &'a std::path::Path,
    pub toolchain: Option<&'a std::path::Path>,
    pub packages: &'a [String],
    pub private_items: bool,
}
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/build.rs#L18-L27)

**Fields**

- `pub workspace: &'a std::path::Path`

  A directory inside the workspace (usually its root).
- `pub toolchain: Option<&'a std::path::Path>`

  A toolchain directory with `bin/cargo`, `bin/rustc` and `bin/rustdoc`. When set, it is used
  instead of whatever is on `PATH`, for the child processes only.
- `pub packages: &'a [String]`

  Package names to document. Empty means every library in the workspace.
- `pub private_items: bool`

<details>
<summary>Auto trait implementations</summary>

`Freeze`, `RefUnwindSafe`, `Send`, `Sync`, `Unpin`, `UnsafeUnpin`, `UnwindSafe`

</details>

<details>
<summary>Blanket implementations</summary>

`Any`, `Borrow<T>`, `BorrowMut<T>`, `From<T>`, `Into<U>`, `TryFrom<U>`, `TryInto<U>`

</details>

## Functions

### fn `build`

```rust
pub fn build(b: &Build<'_>) -> anyhow::Result<Vec<std::path::PathBuf>>
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/build.rs#L180-L221)

Builds rustdoc JSON, returning the path of one file per crate.

### fn `find_json`

```rust
pub fn find_json(target_dir: &std::path::Path, lib_name: &str) -> Option<std::path::PathBuf>
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/build.rs#L166-L177)

Where `cargo rustdoc` wrote `<lib_name>.json` below `target_dir`.

Normally that is `<target>/doc/`, but when a build target is configured (`CARGO_BUILD_TARGET`,
or `build.target` in `.cargo/config.toml`) cargo writes to `<target>/<triple>/doc/` instead. If
several exist, the newest is the one we just built.
