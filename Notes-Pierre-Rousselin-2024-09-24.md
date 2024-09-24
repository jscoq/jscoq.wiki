# Usage of jsCoq in an undergraduate course

## Introduction

We have created an experimental introductory course in formal proving at
Université~Sorbonne~Paris~Nord for first-year undergraduate students. We focus
mostly on logic and rigour. The course consists mostly of hands-on session where
the students complete proofs.

After two years using mostly CoqIDE, I used jsCoq last year, and still do this
year.

## Why do we use it?

The first and foremost reason to use jsCoq is the web document itself. The
course itself is contained in the document, which also contains proofs to fill
interactively. It is important that they are one document and that the course is
readable and formatted in a way which encourages the students to read it.
Then, the fact that it requires no installation on the student part, and that
all students have the same Coq version is quite helpful (but less critical).

Note that we also provide .v files with coqdoc comments for students who prefer
using their favorite editor with a Coq plugin, and we don't intend this to
change.

## How do we use it?

We have mostly followed https://github.com/jscoq/coqdoc-template with the 8.17
version, which makes a WASM version.
Then, we publish the content on a personal website.

See https://www.math.univ-paris13.fr/~rousselin/ipf.html for the current state.

The content of the course is versioned but not public, because of the solutions
(this is especially problematic with exams).

## Shortcoming 1 : save and load

We have a hackish button to save the proofs (actually all Coq snippets) in a
separate file called `session.v`. There is no button to load back the snippets.
Students need to manually copy paste the snippets if they want to restore the
previous state of their documents.

This flawed behaviour is especially bad for graded practical sessions, where
students need to upload their work at the end of the session.

## Shortcoming 2 : ability to Require its own files

At this point, we only `Require` standard library files. This really restricts
us in what we could offer. For instance, I can't replace tactics with toned down
versions, or provide simpler files for better search.

## Less critical needs

These are somewhat more vague issues for me and my students:

- a third panel with say, `Search` output, or even better, a list of available
  lemmas which evolves as the student progresses in the file. This is very
  specific so I don't know whether jsCoq should provide it natively or rather
  provide general guidelines to writers so that they can have more freedom in
  the output of the document, without needing a full web programming course.
- better error messages: I guess this can be done at UI's layer
- more help commands: for instance something like `Help apply.` could give
  information and examples about the `apply` tactic. An `Help tactics.` could
  even give a writer-controlled summary of the available tactics at a given
  time
- more control on the output of autocompletion: at the moment it is quite huge,
  with many stdlib lemmas which are completely unrelated to the student's work;
  also this should be disjoint from company-coq
- some snippets (examples) could be read-only
- maybe support a richer (Alectryon?) document format than coqdoc

## My two cents about the state of UI in general with Coq

Note that this is mostly an ignorant user's lament.

Based on the document by Hugo Herbelin:
https://github.com/coq/coq/wiki/Basic-architecture-of-Coq-User-Interfaces
we see that there are many different document managers and servers out there.
Unifying them could make the user experience more uniform while easing the
maintenance effort.

Coq has always been driven by research, but user-friendliness is also of utmost
importance, while not very rewarded on the research side. I think we mostly
accept to do things the hard way out of habit (or even pride?).

There is no reason for instance why there is no goal update while typing a
rewrite chain. Having this would save a lot of time. We may well like to pretend
that we came to write:
```
rewrite horner_poly !big_ord_recr !big_ord0/= !Monoid.simpm/= expr1.
```
in one go, but this is obviously not true for most humans.

The current focus on VsCode is also a concern. I don't want to commit to this
editor. IMHO, both LSP's (which should be one), should have isolated the LSP
(server) component with a neutral name (coq-lsp is fine in this regard) from the
VsCode plugin, and maybe the document manager too. Having up-to-date state of
the art plugins for both Emacs and Vim/NeoVim is a minimum. I don't know about
Emacs with ProofGeneral, but right now Vim + CoqTail is not that feature rich.

It's fine to have multiple experiments for a period, but in the end the user
needs a well-oiled, solid experience and not too many choices (as for why should
anyone prefer coq-lsp to VsCoq2 or the other way around, I have no idea).

Note that I do am very grateful for the mostly volunteer work to provide usable
UIs.