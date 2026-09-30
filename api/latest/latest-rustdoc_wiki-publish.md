# `rustdoc_wiki::publish`

Publishes rendered pages to the wiki's git repository.

The wiki is a plain git repo. We clone it, replace the directory we own, refresh the sidebar's
managed region, and push. See DESIGN.md, "Ownership rules".

## Structs

### struct `Publish`

```rust
pub struct Publish<'a> {
    pub wiki_url: &'a str,
    pub token: Option<&'a str>,
    pub directory: &'a str,
    pub version: &'a str,
    pub pages: &'a std::path::Path,
    pub message: &'a str,
    pub dry_run: bool,
}
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/2255046c8a3127e10d848b2fd0e545f3613ed3ec/src/publish.rs#L19-L32)

**Fields**

- `pub wiki_url: &'a str`

  Where to clone from: `https://github.com/<owner>/<repo>.wiki.git`, or a local path.
- `pub token: Option<&'a str>`

  Token for HTTPS authentication. Sent as a header, never put in the URL.
- `pub directory: &'a str`

  The wiki directory we own, such as `api`. Pages go in `<directory>/<version>/`.
- `pub version: &'a str`
- `pub pages: &'a std::path::Path`

  A directory of rendered `<page>.md` files.
- `pub message: &'a str`
- `pub dry_run: bool`

  Work out what would change, but do not commit or push.

<details>
<summary>Auto trait implementations</summary>

`Freeze`, `RefUnwindSafe`, `Send`, `Sync`, `Unpin`, `UnsafeUnpin`, `UnwindSafe`

</details>

<details>
<summary>Blanket implementations</summary>

`Any`, `Borrow<T>`, `BorrowMut<T>`, `From<T>`, `Into<U>`, `TryFrom<U>`, `TryInto<U>`

</details>

## Enums

### enum `Outcome`

```rust
pub enum Outcome {
    Unchanged,
    Pushed { commit: String },
    DryRun { changes: Vec<String> },
}
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/2255046c8a3127e10d848b2fd0e545f3613ed3ec/src/publish.rs#L35-L45)

**Variants**

- `Unchanged`

  The wiki already had exactly these pages.
- `Pushed { commit: String }`
- `DryRun { changes: Vec<String> }`

  Files that would change.

**Trait implementations**

- `impl Debug for Outcome`
- `impl Eq for Outcome`
- `impl PartialEq for Outcome`
- `impl StructuralPartialEq for Outcome`

<details>
<summary>Auto trait implementations</summary>

`Freeze`, `RefUnwindSafe`, `Send`, `Sync`, `Unpin`, `UnsafeUnpin`, `UnwindSafe`

</details>

<details>
<summary>Blanket implementations</summary>

`Any`, `Borrow<T>`, `BorrowMut<T>`, `From<T>`, `Into<U>`, `TryFrom<U>`, `TryInto<U>`

</details>

## Functions

### fn `publish`

```rust
pub fn publish(p: &Publish<'_>) -> anyhow::Result<Outcome>
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/2255046c8a3127e10d848b2fd0e545f3613ed3ec/src/publish.rs#L47-L100)
