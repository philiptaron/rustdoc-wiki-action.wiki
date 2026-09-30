# `rustdoc_wiki::sig`

Prints rustdoc-json types, generics and signatures as Rust source text.

Everything here is a pure function of the JSON; it never looks other items up. Paths are printed
as the author wrote them (`Path::path`), so `Vec<u8>` stays `Vec<u8>`.

## Functions

### fn `attributes`

```rust
pub fn attributes(attrs: &[rustdoc_types::Attribute]) -> Vec<String>
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/sig.rs#L416-L454)

Attributes that are worth showing above a signature, as source text.

### fn `bounds`

```rust
pub fn bounds(bs: &[rustdoc_types::GenericBound]) -> String
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/sig.rs#L190-L192)

### fn `function`

```rust
pub fn function(name: &str, vis: &str, f: &rustdoc_types::Function) -> String
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/sig.rs#L388-L413)

A function signature without a body or trailing `;`.

### fn `generic_args`

```rust
pub fn generic_args(a: &rustdoc_types::GenericArgs) -> String
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/sig.rs#L137-L158)

### fn `generics_decl`

```rust
pub fn generics_decl(g: &rustdoc_types::Generics) -> String
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/sig.rs#L220-L269)

`<'a, T: Bound = Default, const N: usize>`, or nothing. Compiler-introduced parameters (from
`impl Trait` in argument position) are left out because they do not appear in the source.

### fn `path`

```rust
pub fn path(p: &rustdoc_types::Path) -> String
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/sig.rs#L83-L94)

### fn `ty`

```rust
pub fn ty(t: &rustdoc_types::Type) -> String
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/sig.rs#L20-L70)

### fn `visibility`

```rust
pub fn visibility(v: &rustdoc_types::Visibility) -> String
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/sig.rs#L314-L325)

### fn `where_block`

```rust
pub fn where_block(g: &rustdoc_types::Generics) -> String
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/sig.rs#L293-L302)

`\nwhere\n    A,\n    B,` or nothing.

### fn `where_inline`

```rust
pub fn where_inline(g: &rustdoc_types::Generics) -> String
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/sig.rs#L305-L312)

` where A, B` on one line, or nothing.

### fn `where_predicates`

```rust
pub fn where_predicates(g: &rustdoc_types::Generics) -> Vec<String>
```

[source](https://github.com/philiptaron/rustdoc-wiki-action/blob/f274e9b6589e9a015a6b19812ddcc340b9b46791/src/sig.rs#L271-L290)
