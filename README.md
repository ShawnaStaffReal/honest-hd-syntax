# Honest .hd Syntax

Syntax highlighting for Honest Framework `.hd` architecture declarations in VS Code (and any editor that reads TextMate grammars).

It follows the tree-sitter grammar in `honest-framework/python/tree-sitter-honest-hd/grammar.js`:

- declaration keywords at the start of a line (`module`, `layer`, `type`, `set`, `vocabulary`, `dispatch`, `chain`, `ordered_path`, `surfaces`, `store`, `env`, `inputs`, `outputs`, `example`, `expose`, `route`, `entry`, `html_attr`, `rule`, `actor`, `flow`)
- function roles (`boundary_in`, `reader`, `boundary_out`, `orchestrator`, `edge`) and `fn` with the function name
- annotations (`invokes`, `raises`, `side_effect reads|writes|reads_writes`, `pure_call`, `awaited`)
- `note "..."` text styled as documentation so prose recedes and signatures stand out
- parameter and field names, primitive types, capitalised type names, `->`, `|`, comments and strings

Keyword-shaped identifiers (a function named `on`, the `set<...>` type) are handled the way the grammar does: keywords count only at the start of a declaration.

## Install

    ext install StaffSolutionsLLC.honest-hd-syntax

Then open any `.hd` file.

Or install a local build with `code --install-extension honest-hd-syntax-0.1.0.vsix`.

## License

MIT, Copyright (c) 2026 Staff Solutions LLC.
