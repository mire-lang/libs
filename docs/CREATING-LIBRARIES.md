# Creating Libraries for Mire (Avenys)

Libraries in Mire are plain `.mire` files organized in directories with an `owl.toml`
manifest. They are consumed via `load` in dependent projects.

## Structure

```
mylib/
  owl.toml          # package manifest
  mylib.mire        # root module (or mod.mire inside a module/)
  core/
    mod.mire        # mylib::core module
    utils.mire      # mylib::core::utils
  ext/
    mod.mire        # mylib::ext module
```

## owl.toml

```toml
[project]
name = "mylib"
version = "0.1.0"
entry = "mylib.mire"

[paths]
sources = "."

[dependencies]
kioto = { path = "../kioto" }
```

Key fields:
- `name` — how consumers reference this library in `owl.toml [dependencies]`
- `entry` — the root file loaded when a consumer writes `load mylib`
- `paths.sources` — where `.mire` source files live (relative to owl.toml)
- `[dependencies]` — other libraries this one depends on

## Module system

### Root module

The file named in `entry` (e.g. `mylib.mire`) is the root. It should declare `module mylib`:

```mire
module mylib

# Public API
pub fn hello: () :str {
    return "Hello from mylib"
}
```

### Submodules

Submodules are directories containing a `mod.mire` that declares its module name:

```
mylib/
  core/
    mod.mire     # module core
```

```mire
# core/mod.mire
module core

pub fn version: () :i64 {
    return 1
}
```

### Loading submodules

The root module must explicitly `load` any submodules it wants to re-export:

```mire
# mylib.mire
module mylib
load mylib::core     # makes mylib::core::version available

pub fn hello: () :str {
    set v = core::version()
    return "mylib v{v}"
}
```

## Exports

Only items declared with `pub` are visible to consumers:

```mire
# Internal — not exported
fn helper: (x :i64) :i64 { return x + 1 }

# Public — exported
pub fn process: (x :i64) :i64 { return helper(x) * 2 }
```

## Naming

A public name says which namespace it belongs to, and the segments are joined
with `::`. **No public name carries an underscore**: the byte at an index is
`char::at`, the conversion out of a byte is `from::byte`, and the shape
question is `is::empty`.

```mire
pub fn bytes::at: (data :&str, index :i64) :i64 { return 0 }
```

The name of an extern is the symbol the C library exports, so it keeps the
spelling of that library — `rt_string_to_i64` is a C symbol, not a Mire name.
The public API of a library is made of Mire functions, and those carry the
hierarchical spelling.

## Types

### Structs

```mire
pub struct Point {
    x :i64
    y :i64
}

impl Point {
    pub fn new: (x :i64, y :i64) :Point {
        return (Point x: x, y: y)
    }

    pub fn origin: () :Point {
        return (Point x: 0, y: 0)
    }
}
```

### Skills (Traits)

```mire
pub skill Printable {
    fn print: (self) :str
}

pub skill Size {
    fn size: (self) :i64
}

impl Printable for Point {
    fn print: (self) :str {
        return "({self.x}, {self.y})"
    }
}
```

### Enums

```mire
pub enum Option[T] {
    None
    Some(value: T)
}

pub enum Result[T, E] {
    Ok(value: T)
    Err(error: E)
}
```

## Extern functions (FFI)

```mire
extern lib "c" "libc.so.6"

# Private — only usable within this module. The name is the symbol the C
# library exports, so it keeps the spelling of that library.
extern fn my_custom_op: (x :i64) :i64 lib "c"

# Public — exported to consumers. A public name carries no underscore.
pub fn custom::op: (x :i64) :i64 {
    return my_custom_op(x)
}
```

## The platform layer

The platform layer — the filesystem, the processes, the sockets, the clock, the
environment — is Mire code in the standard library, in `mire/src/pal/`, one
file per category. A library that needs the host loads the category it wants:

```mire
# mod.mire
module mylib
load mire::pal::fs

pub fn file::exists: (arg :&str) :bool {
    return fs::exists(arg)
}
```

A category and a module of the same name would put two different `fs::write`
declarations under one name in the same program. The loader gives the short
name to the first module loaded and assigns the other its canonical path
(`pal.fs` in this case), and records the duplicate as `W0050
duplicate_namespace`. The short form therefore follows load order; a library
with an `fs` module of its own should spell the call with the canonical path,
which always names the category:

```mire
load mire::pal::fs

pub fn my::exists: (arg :&str) :bool {
    return mire::pal::fs::exists(arg)
}
```

The calls are named by the category, so a library that wants its own
vocabulary wraps them in a private module:

```mire
# _externs.mire (private submodule)
module _externs

load mire::pal::fs

pub fn path::exists: (path :&str) :bool { return mire::pal::fs::exists(path) }
```

The same rule reaches the runtime bindings of the standard library. They live
in `mire::aux::pal`, and a library that calls them spells the canonical path
(`mire::aux::pal::bytes_alloc`), because the short name `pal` belongs to the
umbrella of the platform layer and a program that loads it takes that name
first.

A build that refuses to leave an ambiguity in place can deny the warning:
`--deny W0050` turns the duplicate into an error, so the build fails instead
of choosing for the program.

A library that needs its own C interop declares the extern itself:

```mire
extern fn my_c_func: (arg :&str) :i64 lib "c"
```

The C implementation is then the library's own, and the symbols it declares
have to be in the allowlist when the manifest says `mode = "strict"` — and so
do the symbols the platform layer reaches, because the allowlist is checked
for the loaded modules too:

```toml
[security]
mode = "strict"
externs = ["my_c_func", "open", "read", "write", "close"]
extern-libs = ["c"]
```

## Consuming libraries

In the dependent project's `owl.toml`:

```toml
[dependencies]
mylib = { path = "../mylib" }
kioto = { path = "../kioto" }
```

In the source file:

```mire
load mylib
load kioto

pub fn main: () {
    use dasu(mylib::hello())
}
```

## Registry

The `mire-lang/libs` repository is the central registry (MOR). A published
library is a `[[packages]]` entry in `reg/index.toml`:

```toml
[[packages]]
name = "mylib"
version = "0.1.0"
description = "What the library is for"
author = "mire-lang"
compiler = ">=0.15.0"
abi = 1
language = ">=0.15.0"
method = "clone"
repo = "mire-lang/mylib"
ref = "main"
commit = "0000000000000000000000000000000000000000"
default = true
branch = "main"
install_path = "~/.owl/libs/mylib@0.1.0"
```

The `commit` is the tree the entry describes: `owl install` clones the branch
and refuses the install when the commit does not match, so the entry names
the code that was tested. The other method is `method = "release"`, which
publishes a tarball on GitHub and names the asset with its SHA-256.

The entry is signed with the registry key and published with the metadata in
`reg/registry.json`: the serial increases with every change of the index, the
version lists follow the entries, and the index is re-signed in the same
commit. The procedure is in [KEY-ROTATION.md](KEY-ROTATION.md).

Submit a PR to add your library.

## Versions

The version of a package is the one its manifest declares, and the manifest
of a package that depends on another names the version it builds against:

```toml
[dependencies]
mire = { path = "~/.owl/libs/mire", version = "2.1.5-beta" }
kioto = { path = "~/.owl/libs/kioto", version = "3.1.1" }
```

The lockfile then says which version of the ecosystem the package was
resolved against, and the registry entry says which tree of that version an
install gets. A package that names a version it does not build against is a
package that breaks on the next migration.

## Testing

Place test files in a `tests/` directory:

```mire
# tests/smoke.mire
load mylib

pub fn test_hello: () {
    set result = mylib::hello()
    assert::eq(result, "Hello from mylib")
}
```

Run with: `mire test tests/`
