# `rustdoc_wiki`

Version 0.1.0

Renders rustdoc JSON as GitHub wiki pages.

This is the engine of [rustdoc-wiki-action](https://github.com/philiptaron/rustdoc-wiki-action).
Its [README](https://github.com/philiptaron/rustdoc-wiki-action/blob/HEAD/README.md) explains how to use the
action, and [DESIGN.md](https://github.com/philiptaron/rustdoc-wiki-action/blob/HEAD/DESIGN.md)
records why it works the way it does.

The pipeline has three stages, each of which can also be run on its own from the command line:

1. [`build`](latest-rustdoc_wiki-build) runs `cargo rustdoc` to produce rustdoc JSON.
2. [`render`](latest-rustdoc_wiki-render) turns that JSON into Markdown pages, one per module.
3. [`publish`](latest-rustdoc_wiki-publish) puts the pages in the wiki's git repository.

They share a few helpers:

- [`names`](latest-rustdoc_wiki-names): page names, and the heading anchors GitHub assigns.
- [`docs`](latest-rustdoc_wiki-docs): turns doc comments into wiki Markdown, rewriting intra-doc links.
- [`sig`](latest-rustdoc_wiki-sig): prints types and signatures as Rust source.
- [`external`](latest-rustdoc_wiki-external): URLs for items that are not on the wiki.
- [`sidebar`](latest-rustdoc_wiki-sidebar): the managed region of `_Sidebar.md`.

## Modules

- [`build`](latest-rustdoc_wiki-build) — Builds [rustdoc JSON](https://doc.rust-lang.org/nightly/rustdoc/unstable-features.html#-w--output-format-output-format) for the crates to document.
- [`docs`](latest-rustdoc_wiki-docs) — Turns a rustdoc doc comment into Markdown that reads correctly on a wiki page.
- [`external`](latest-rustdoc_wiki-external) — URLs for items that are not documented on the wiki: the standard library, and dependencies, which are linked on [docs.rs](https://docs.rs).
- [`names`](latest-rustdoc_wiki-names) — Page names and heading anchors.
- [`publish`](latest-rustdoc_wiki-publish) — Publishes rendered pages to the wiki's git repository.
- [`render`](latest-rustdoc_wiki-render) — Renders a rustdoc JSON crate as wiki pages, one page per module.
- [`sidebar`](latest-rustdoc_wiki-sidebar) — The managed region of the wiki's [`_Sidebar.md`](https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki).
- [`sig`](latest-rustdoc_wiki-sig) — Prints rustdoc-json types, generics and signatures as Rust source text.

## Constants

### const `HOMEPAGE`

```rust
pub const HOMEPAGE: &str = "https://github.com/philiptaron/rustdoc-wiki-action";
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/lib.rs#L32)

The project's home on GitHub. Error messages point readers at its documentation from here.
