# Contributors of the Mire ecosystem

This file names the people who maintain the packages of the ecosystem, and
the automated identities that wrote parts of them.

It is the record for every repository of the `mire-lang` organization. The
packages that carry one of their own (`avenys`, `mire`, `kioto`, `owl`) say
the same thing about their own history.

## The rule

A contribution counts as a **human contribution** when it was written by one
of the four maintainers named below. A commit written by an automated
identity does **not** count as a human contribution.

The history is not rewritten to hide the agent, and it is not rewritten to
give the work to a person who did not write it either. The name of the
agent stays on the commits it wrote, and the record of what the agent did
stays here. What the agent wrote is said plainly, so that a reader of the
history is never left guessing who did what.

The commits that an agent wrote under the direction of a maintainer carry
the author of the maintainer and this trailer:

```
Agent-Assisted-By: opencode (AI coding agent)
```

A commit with that trailer was written by the agent, was reviewed by the
maintainer whose name is on the commit, and the maintainer is the one who
answers for it.

## The maintainers

| Maintainer | GitHub | Address | What they maintain |
|---|---|---|---|
| Shukensha-sys | [@Shukensha-sys](https://github.com/Shukensha-sys) | `182382533+Shukensha-sys@users.noreply.github.com` | The compiler (`avenys`) and the package manager (`owl`), and the part of the work on the libraries that touches the compiler |
| GibbyVi | [@GibbyVi](https://github.com/GibbyVi) | `182381076+GibbyVi@users.noreply.github.com` | The libraries (`mire`, `kioto`) and the bindings (`sdl`, `sqlite`, `wasm`, `ilogical`), and the part of the work on `owl` that touches the libraries |
| Evelynx-Dev | [@Evelynx-Dev](https://github.com/Evelynx-Dev) | `249654264+Evelynx-Dev@users.noreply.github.com` | The compiler (`avenys`), the registry (`libs`), the packages and the documentation of the ecosystem |
| l-monarca32 | [@l-monarca32](https://github.com/l-monarca32) | `135828018+l-monarca32@users.noreply.github.com` | The ecosystem; the account of the maintainer known as *vlt-monarca* |

The names are spelled in several ways in the history, because the same
person committed from several machines and from several accounts. The
spellings below are the same person and count as that person:

| Maintainer | Other spellings in the history |
|---|---|
| Shukensha-sys | `主権者`, `shukensha-sys`, `shukensha` (at `mire-lang.org`, `users.noreply.github.com`, `shukensha.ai`, `example.com`) |
| GibbyVi | `GiVi` (at `anonymousviolette@outlook.com`), `gibbyvi`, `gibby` (at `mire-lang.org`, `users.noreply.github.com`, `example.com`) |
| Evelynx-Dev | `Evelyn Delacroix Moreau` (at `Evelyn.DelacroixMoreau@gmail.com`), `Evelynx-dev`, `evelynx-dev`, `evelynx.dev` (at `users.noreply.github.com`, `mire-lang.org`, `github.com`, `example.com`) |

`GiVi` is the display name of the account `GibbyVi` on GitHub, and
`Evelyn Delacroix Moreau` is the display name of the account `Evelynx-Dev`.
The two were read from the accounts of the organization, not guessed from
the spelling of a name.

## The automated identities

These identities wrote code in the repositories of the ecosystem. They are
not people, and their work is **excluded from the human contribution
credit**. What each of them wrote is said here.

| Identity | Repositories | What it wrote |
|---|---|---|
| `Avenys <avenys@mire.local>` | `avenys` (211), `libs` (24), `mire-lang.github.io` (5) | The bulk of the compiler under the name of the project itself, and the entries of the registry index — the versions, the branches and the commits the packages are installed from |
| `Evelyn <evelyn@arch.local>` | `avenys` (302) | The compiler: the parser, the type checker, the middle representation, the back end, the incremental cache and the runtime that goes with them |
| `Evelyn <evelyn@mire-lang.org>` | `kioto` (71), `mire` (19), `stress` (14), `token` (14), `sdl` (12), `blu` (10), `owl` (6), `avenys` (5), `registry` (7), `libs` (3), `sqlite` (1), `wasm` (1), `grammar` (3) | The standard library and the packages around it: the modules of `kioto`, the collection and the platform layer of `mire`, the bindings, the benchmark packages and the grammar |
| `Evelyn <evelyn@eve.dev>` | `avenys` (6) | The same agent under another machine name |
| `Evelyn <evelyn@evile.net>` | `avenys` (3), `owl` (1) | The same agent under another machine name |
| `Evelyn <evelyn@localhost>` | `libs` (5) | The same agent under another machine name |
| `Owl Project <owl@mire-lang.org>` | `owl` (110) | The package manager: the commands, the lockfile, the registry client and the migration of the tool to the platform layer of Mire |
| `websocket-chat dev <dev@localhost>` | `websocket-chat` (7) | The example of a chat over websockets, and the storage it keeps |

The counts are the commits of each identity in the whole history of each
repository, all branches. They are here to make the record concrete, not
to rank the work.

## What the agents did in this round of work

The work that was pending in the repositories at the end of the review of
the ecosystem was written by an AI coding agent under the direction of the
maintainers, and it was committed with the author of the maintainer who
reviewed it and with the trailer named above. It covers:

- the compiler: the ownership rules of the values with a single owner, the
  parameters of the externs, the cache that is opened in the directory the
  caller names, the text of a number of floating point, the growth of a
  map, the mark of a managed string, the lock of the managed allocator, the
  contract of the standard streams, the descriptor of the standard input,
  the overflow of the arithmetic of `gcd` and `isqrt`;
- the compiler, once more: the values a struct keeps outlive the scope that
  owned them, and the fields of a widget are read by the caller;
- the compiler, once more again: a holder of a value releases only the value
  it owns — a local that aliased a global, a parameter that was rebound, a
  value that came back to the caller as an alias and a global that took the
  value of a parameter are four shapes of the same fault;
- the standard library: the tools that check the package in Mire itself,
  the cell two threads share, the arguments of a child process, and the
  tests that now name the answer they expect;
- the standard library, once more: the examples of the documentation and the
  links between the pages are checked in Mire, with tools of the package,
  so the check of the documentation needs nothing but the compiler;
- the package manager: the protocol codec reads the byte at an offset
  again, and the decoded messages can be read by the caller that decodes
  them, which the compiler that checks the language asks for;
- the bindings of SQLite: the out-parameters of the API are mutable
  references, which is what the compiler that checks the language asks for
  of a function that writes through a pointer;
- the widgets: the fields of the data of a widget are public, which is what
  the compiler that checks the language asks for of a value the caller reads;
- the fixture of the older protocol: its index is signed with the key its
  document names, instead of a placeholder that verified nothing;
- the documentation: the pages of `docs/` reviewed against the behavior of
  the compiler, the examples of the documentation compiled, the links
  checked — and the two checks that did that work are written in Mire now,
  in the standard library;
- the workflows of the compiler and of the package manager: the compiler
  compiles every library of the ecosystem against itself, and the package
  manager builds and runs its suite against the libraries it is built with;
- the notes of the releases of the compiler that came since 4.4.49, which
  were in the history of the branch and in neither the readme nor the
  changelog, and the commands of the uninstaller, which were in one block
  and are a block of their own each now.

## How to read the history

- The author of a commit is the maintainer who reviewed and took
  responsibility for the change.
- The trailer `Agent-Assisted-By:` names the agent that wrote the change.
- The commits of the agents of the table above carry the name of the agent
  as their author and no trailer: they were written before the rule was
  set. They are listed here rather than hidden.
