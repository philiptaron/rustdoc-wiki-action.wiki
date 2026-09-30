# `rustdoc_wiki::sidebar`

The managed region of the wiki's `_Sidebar.md`.

We own only what is between [`BEGIN`](latest-rustdoc_wiki-sidebar#const-begin) and [`END`](latest-rustdoc_wiki-sidebar#const-end); anything else in the sidebar is the
user's. The contents are derived from the page names in the wiki, so no state is stored.

## Functions

### fn `apply`

```rust
pub fn apply(existing: Option<&str>, block: &str) -> anyhow::Result<String>
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/2255046c8a3127e10d848b2fd0e545f3613ed3ec/src/sidebar.rs#L143-L161)

Puts `block` into the existing sidebar, replacing a previous managed region if there is one.

### fn `block`

```rust
pub fn block(versions: &Versions) -> String
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/2255046c8a3127e10d848b2fd0e545f3613ed3ec/src/sidebar.rs#L98-L140)

The sidebar block, markers included. Empty if the wiki has no generated pages.

### fn `ordered`

```rust
pub fn ordered(versions: &Versions) -> Vec<&String>
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/2255046c8a3127e10d848b2fd0e545f3613ed3ec/src/sidebar.rs#L48-L52)

Versions in display order.

## Type aliases

### type `Versions`

```rust
pub type Versions = std::collections::BTreeMap<String, Vec<String>>;
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/2255046c8a3127e10d848b2fd0e545f3613ed3ec/src/sidebar.rs#L21)

Page names (without `.md`) per version, as found in the wiki.

## Constants

### const `BEGIN`

```rust
pub const BEGIN: &str = "<!-- rustdoc-wiki:begin -->";
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/2255046c8a3127e10d848b2fd0e545f3613ed3ec/src/sidebar.rs#L11)

### const `END`

```rust
pub const END: &str = "<!-- rustdoc-wiki:end -->";
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/2255046c8a3127e10d848b2fd0e545f3613ed3ec/src/sidebar.rs#L12)
