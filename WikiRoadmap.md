# General roadmap for jsCoq.wiki / coReact.wiki

Plus some items for Coq. Should we turn this into Github projects / issues?

## jscoq.wiki 

- Multiple files:
  two kinds of objects in the FS

  + "cached" objects, living in `/lib`, they come from `.coq-pkg` files and are `.vo` files, OCaml plugins, META files, etc...
  + "live" objects, living in `/wiki`, they are stored in `git`, and editable by the user. For now the serialization format is MysT markdown, but we could make this configurable for people preferring the git content to be latex for example (also Curvenote supports docx)

  A question is where to store cached stuff for the live objects.
- Git support https://github.com/isomorphic-git/isomorphic-git should get us running, they even provide a free proxy.
- Compilation. Two APIs:
  + build .vo file
  + build deps of ".v" file
- Saving of projects / commit. Check project UI: The main problem here is how to check that reverse dependencies are OK after a file edit.
  + 2-phase commit: pre-commit, then pass to review / fix UI.
  + Static UI to understand compilation status of a project: list of files with red/green diagnostic bar.
  + Live preview of reverse dependencies (LSP call?)
- Strategies for fixing / concurrent code versions:
  + We can indeed version dependency edges.
  + Beware of "diamonds"
  + Possible fix: enforce causality. Also look at all the SE and distributed systems ideas
- Better / shared cache
- Visualization:
  + Metro / Wiki map. Check for example paper by Dafna Shahaf https://dl.acm.org/doi/10.1145/2451836.2451840 
  + Also discussion with visualization people (example https://www.aviz.fr/ )

## coReact.wiki

- Diagrams integration into the editor model. 3 main todo:
  + extension of schema (use the schema for equations as a base) Question, what to put as "contents"
    * Shachar notes that we want maybe to have diagrams in the schema not to be final objects, but to contain other objects in the schema.
  + implement view
  + Import / export
- References:
  + references to Coq objects `[[coq:]]`
  + Add metadata to store foreign references in .vo files, see PR https://github.com/coq/coq/pull/16484 
- Search

## Coq

- Interfaces / better encapsulation (see existing CEP)
- Better Locales / Sections
- Search
- Caching (see coq-lsp todo for some problems)
- Generic type for vernaculas, so metadata can be handled uniformly.