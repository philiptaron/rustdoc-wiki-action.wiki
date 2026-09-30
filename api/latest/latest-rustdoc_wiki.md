# `rustdoc_wiki`

Version 0.1.0

Renders rustdoc JSON as GitHub wiki pages. See DESIGN.md.

## Modules

- [`build`](latest-rustdoc_wiki-build) — Builds rustdoc JSON for the crates to document.
- [`docs`](latest-rustdoc_wiki-docs) — Turns a rustdoc doc comment into Markdown that reads correctly on a wiki page.
- [`external`](latest-rustdoc_wiki-external) — URLs for items that are not documented on the wiki: the standard library and dependencies.
- [`names`](latest-rustdoc_wiki-names) — Page names and heading anchors.
- [`publish`](latest-rustdoc_wiki-publish) — Publishes rendered pages to the wiki's git repository.
- [`render`](latest-rustdoc_wiki-render) — Renders a rustdoc JSON crate as wiki pages, one page per module.
- [`sidebar`](latest-rustdoc_wiki-sidebar) — The managed region of the wiki's `_Sidebar.md`.
- [`sig`](latest-rustdoc_wiki-sig) — Prints rustdoc-json types, generics and signatures as Rust source text.
