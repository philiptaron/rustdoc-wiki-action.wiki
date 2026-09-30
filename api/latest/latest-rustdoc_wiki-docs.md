# `rustdoc_wiki::docs`

Turns a rustdoc doc comment into Markdown that reads correctly on a wiki page.

- Intra-doc links are rewritten to wiki or external URLs. Only the link syntax is touched: every
  other byte of the author's Markdown is left as written.
- Headings are shifted down so they nest under the item they document.
- Code fences get a plain language tag, and rustdoc's hidden `# ` lines are removed.

## Structs

### struct `Processed`

```rust
pub struct Processed {
    pub markdown: String,
    pub headings: Vec<String>,
}
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/2255046c8a3127e10d848b2fd0e545f3613ed3ec/src/docs.rs#L14-L19)

**Fields**

- `pub markdown: String`
- `pub headings: Vec<String>`

  The plain text of every heading in the original docs, in document order. GitHub numbers
  repeated anchors in document order, so the page needs to know about these.

<details>
<summary>Auto trait implementations</summary>

`Freeze`, `RefUnwindSafe`, `Send`, `Sync`, `Unpin`, `UnsafeUnpin`, `UnwindSafe`

</details>

<details>
<summary>Blanket implementations</summary>

`Any`, `Borrow<T>`, `BorrowMut<T>`, `From<T>`, `Into<U>`, `TryFrom<U>`, `TryInto<U>`

</details>

## Functions

### fn `process`

```rust
pub fn process(
    docs: &str,
    links: &std::collections::HashMap<String, rustdoc_types::Id>,
    heading_shift: usize,
    resolve: &mut dyn FnMut(&str, rustdoc_types::Id) -> Option<String>,
) -> Processed
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/2255046c8a3127e10d848b2fd0e545f3613ed3ec/src/docs.rs#L24-L35)

`resolve` gets the link destination as written and the item it resolved to. It returns the URL
to link to, or `None` if the target has no home, in which case the link text is kept as plain
text.

### fn `summary`

```rust
pub fn summary(docs: &str) -> String
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/2255046c8a3127e10d848b2fd0e545f3613ed3ec/src/docs.rs#L38-L46)

The first paragraph of `docs` on one line, for use in summary lists.
