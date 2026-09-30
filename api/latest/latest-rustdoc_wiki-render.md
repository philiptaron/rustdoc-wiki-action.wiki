# `rustdoc_wiki::render`

Renders a rustdoc JSON crate as wiki pages, one page per module.

Rendering happens in two stages:

1. **Plan.** Walk the module tree and decide which page every item lives on ("home"), expanding
   `pub use` re-exports. An item that is only reachable through a re-export from a private
   module is documented where it is re-exported, like rustdoc does.
2. **Emit.** Write the Markdown. A link to an item needs the anchor GitHub will give its heading
   (see [`names`](latest-rustdoc_wiki-names)), which depends on every heading before it on that page. So the pages are
   emitted twice: the first pass records each item's anchor, and the second pass uses them.

Doc comments are processed by [`docs`](latest-rustdoc_wiki-docs), and links to items that have no page here by
[`external`](latest-rustdoc_wiki-external).

## Structs

### struct `Options`

```rust
pub struct Options {
    pub version: String,
    pub source_base: Option<String>,
}
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/render.rs#L28-L32)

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

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/render.rs#L34-L37)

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

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/render.rs#L1132-L1140)

Checks that no two pages share a name. Used by callers that combine crates.

### fn `load`

```rust
pub fn load(json: &[u8]) -> anyhow::Result<rustdoc_types::Crate>
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/render.rs#L41-L63)

Parses rustdoc JSON and checks that its `format_version` equals
[`rustdoc_types::FORMAT_VERSION`](https://docs.rs/rustdoc_types/latest/rustdoc_types/constant.FORMAT_VERSION.html), the one this build understands.

### fn `render`

```rust
pub fn render(krate: &rustdoc_types::Crate, options: &Options) -> anyhow::Result<Vec<Page>>
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/render.rs#L65-L73)
