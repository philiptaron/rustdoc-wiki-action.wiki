# `rustdoc_wiki::render`

Renders a rustdoc JSON crate as wiki pages, one page per module.

Rendering happens in two stages:

1. **Plan.** Walk the module tree and decide which page every item lives on ("home"), expanding
   `pub use` re-exports. An item that is only reachable through a re-export from a private
   module is documented where it is re-exported, like rustdoc does.
2. **Emit.** Write the Markdown. A link to an item needs the anchor GitHub will give its heading,
   which depends on every heading before it on that page. So the pages are emitted twice: the
   first pass records each item's anchor, and the second pass uses them.

## Structs

### struct `Options`

```rust
pub struct Options {
    pub version: String,
    pub source_base: Option<String>,
}
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/2255046c8a3127e10d848b2fd0e545f3613ed3ec/src/render.rs#L25-L29)

**Fields**

- `pub version: String`
- `pub source_base: Option<String>`

  `https://github.com/<owner>/<repo>/blob/<sha>`. Items link to their source when this is set.

<details>
<summary>Auto trait implementations</summary>

`Freeze`, `RefUnwindSafe`, `Send`, `Sync`, `Unpin`, `UnsafeUnpin`, `UnwindSafe`

</details>

<details>
<summary>Blanket implementations</summary>

`Any`, `Borrow<T>`, `BorrowMut<T>`, `From<T>`, `Into<U>`, `TryFrom<U>`, `TryInto<U>`

</details>

### struct `Page`

```rust
pub struct Page {
    pub basename: String,
    pub markdown: String,
}
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/2255046c8a3127e10d848b2fd0e545f3613ed3ec/src/render.rs#L31-L34)

**Fields**

- `pub basename: String`
- `pub markdown: String`

<details>
<summary>Auto trait implementations</summary>

`Freeze`, `RefUnwindSafe`, `Send`, `Sync`, `Unpin`, `UnsafeUnpin`, `UnwindSafe`

</details>

<details>
<summary>Blanket implementations</summary>

`Any`, `Borrow<T>`, `BorrowMut<T>`, `From<T>`, `Into<U>`, `TryFrom<U>`, `TryInto<U>`

</details>

## Functions

### fn `ensure_unique`

```rust
pub fn ensure_unique(pages: &[Page]) -> anyhow::Result<()>
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/2255046c8a3127e10d848b2fd0e545f3613ed3ec/src/render.rs#L1123-L1131)

Checks that no two pages share a name. Used by callers that combine crates.

### fn `load`

```rust
pub fn load(json: &[u8]) -> anyhow::Result<rustdoc_types::Crate>
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/2255046c8a3127e10d848b2fd0e545f3613ed3ec/src/render.rs#L37-L57)

Parses rustdoc JSON and checks that its `format_version` is the one this build understands.

### fn `render`

```rust
pub fn render(krate: &rustdoc_types::Crate, options: &Options) -> anyhow::Result<Vec<Page>>
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/2255046c8a3127e10d848b2fd0e545f3613ed3ec/src/render.rs#L59-L67)
