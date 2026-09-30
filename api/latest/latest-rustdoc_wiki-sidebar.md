# `rustdoc_wiki::sidebar`

The managed region of the wiki's [`_Sidebar.md`](https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki).

We own only what is between [`BEGIN`](latest-rustdoc_wiki-sidebar#const-begin) and [`END`](latest-rustdoc_wiki-sidebar#const-end); anything else in the sidebar is the
user's. The contents are derived from the page names in the wiki, so no state is stored.

## Functions

### fn `apply`

```rust
pub fn apply(existing: Option<&str>, block: &str) -> anyhow::Result<String>
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/sidebar.rs#L145-L163)

Puts `block` into the existing sidebar, replacing a previous managed region if there is one.

### fn `block`

```rust
pub fn block(versions: &Versions) -> String
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/sidebar.rs#L100-L142)

The sidebar block, markers included. Empty if the wiki has no generated pages.

### fn `ordered`

```rust
pub fn ordered(versions: &Versions) -> Vec<&String>
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/sidebar.rs#L50-L54)

Versions in display order.

## Type aliases

### type `Versions`

```rust
pub type Versions = std::collections::BTreeMap<String, Vec<String>>;
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/sidebar.rs#L23)

Page names (without `.md`) per version, as found in the wiki.

## Constants

### const `BEGIN`

```rust
pub const BEGIN: &str = "<!-- rustdoc-wiki:begin -->";
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/sidebar.rs#L13)

### const `END`

```rust
pub const END: &str = "<!-- rustdoc-wiki:end -->";
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/sidebar.rs#L14)
