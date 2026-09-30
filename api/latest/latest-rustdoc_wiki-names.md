# `rustdoc_wiki::names`

Page names and heading anchors.

GitHub identifies a wiki page by its file basename alone and derives heading anchors from the
heading text (see DESIGN.md, "Wiki behavior"). Every rule that affects a link target lives here.

## Structs

### struct `Slugger`

```rust
pub struct Slugger {
    // some fields omitted
}
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/2255046c8a3127e10d848b2fd0e545f3613ed3ec/src/names.rs#L28-L30)

Assigns anchors to the headings of one page, in document order, the way GitHub does:
a repeated slug gets `-1`, `-2`, ... appended.

#### fn `Slugger::anchor`

```rust
impl Slugger {
    pub fn anchor(&mut self, text: &str) -> String;
}
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/2255046c8a3127e10d848b2fd0e545f3613ed3ec/src/names.rs#L33-L46)

**Trait implementations**

- `impl Debug for Slugger`
- `impl Default for Slugger`

<details>
<summary>Auto trait implementations</summary>

`Freeze`, `RefUnwindSafe`, `Send`, `Sync`, `Unpin`, `UnsafeUnpin`, `UnwindSafe`

</details>

<details>
<summary>Blanket implementations</summary>

`Any`, `Borrow<T>`, `BorrowMut<T>`, `From<T>`, `Into<U>`, `TryFrom<U>`, `TryInto<U>`

</details>

## Functions

### fn `page_basename`

```rust
pub fn page_basename(version: &str, module_path: &[String]) -> String
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/2255046c8a3127e10d848b2fd0e545f3613ed3ec/src/names.rs#L70-L77)

The wiki page name for a module: `<version>-<crate>-<mod>-<submod>`.

`module_path` starts with the crate name. A wiki page is identified by its basename alone, so
the version has to be part of it. Rust path segments cannot contain `-`, so the result splits
unambiguously once the version is known.

### fn `slug`

```rust
pub fn slug(text: &str) -> String
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/2255046c8a3127e10d848b2fd0e545f3613ed3ec/src/names.rs#L14-L23)

The anchor GitHub gives a heading whose text content is `text`, before de-duplication.

Lowercases, turns spaces into `-`, and drops everything except letters, digits, `-` and `_`.
Verified against GitHub's wiki renderer: `Bar::new` gives `barnew`, `Foo<T>` gives `foot`.

### fn `validate_version`

```rust
pub fn validate_version(version: &str) -> anyhow::Result<()>
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/2255046c8a3127e10d848b2fd0e545f3613ed3ec/src/names.rs#L50-L63)

Checks that `version` can be embedded in a page name and used as a directory name.
