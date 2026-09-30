# `rustdoc_wiki::external`

URLs for items that are not documented on the wiki: the standard library, and dependencies,
which are linked on [docs.rs](https://docs.rs).

## Functions

### fn `url`

```rust
pub fn url(krate: &rustdoc_types::Crate, id: rustdoc_types::Id, written: &str) -> Option<String>
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/external.rs#L50-L144)

A URL for `id`, which is not in the crate being documented, or `None` if we cannot build one.

`written` is the link destination as it appears in the docs. rustdoc reports the path where an
item is *defined*, which is often a private module (`std::collections::hash::map::HashMap`) and
not a page that exists. When the author wrote the public path, we prefer that.
