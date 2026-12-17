# Modules

Every Polish file must have a module decleration.

```rs
module module_name // note that module names must be snake_case
```

All files are in the `/src` directory at the root of a Polish project. The main
file is called `main.pl` and placed at the root of the `/src` directory. Its
module name must be the name of the project.

```rs
// project/src/main.pl
module project

@main proc main(): nothing -> ()
```

multiple modules can be placed in the same file by giving them seperate scopes
like so:

```rs
// project/src/main.pl
module project

@main proc main(): nothing -> ()

module utils {
    public proc trim(s: String): String -> //---
}
```

To access members of a module they must be public, then the module can be
imported like so:

```rs
// project/src/main.pl
module project

let StringUtils :: import string_utils

@main proc main(): nothing -> {
    StringUtils::trim "some string"
}

module string_utils {
    public proc trim(s: String): String -> //---
}
```

to import the `trim` procedure directly you can use the `with` keyword.

```rs
// project/src/main.pl
module project

let StringUtils :: import string_utils with(trim)

@main proc main(): nothing -> {
    trim "some string"
}

module string_utils {
    public proc trim(s: String): String -> //---
}
```

To import the [implementations](Traits.md#external-implementations) defined in a
module the `@impls` macro can be used.

All the public members of a module (except its implementations) can be imported
using the `*` wildcard import.

```rs
// project/src/main.pl
module project

let StringUtils :: import string_utils with(@impls)

@main proc main(): nothing -> {
    "some string" trim
}

module string_utils {
    public implement String {
        public proc trim(self): Self -> //---
    }
}
```

this module can be moved to a seperate file.

```rs
// project/src/main.pl
module project

let StringUtils :: import string_utils with(@impls)

@main proc main(): nothing -> {
    "some string" trim
}
```

```rust
// project/src/string_utils.pl
module string_utils // note that file names and module names must match except for the main module

public implement String {
    public proc trim(self): Self -> //---
}
```

It can then be moved to a seperate directory.

```rs
// project/src/main.pl
module project

let StringUtils :: import utils::string with(@impls)

@main proc main(): nothing -> {
    "some string" trim
}
```

```rust
// project/src/utils/string.pl
public module string

public implement String {
    public proc trim(self): Self -> //---
}
```

Modules can only access other modules that are in the same directory so the
`string` module must be made public. A modules visiblity can be refined like so:

```rs
// project/src/main.pl
module project

let StringUtils :: import utils::string with(@impls)

@main proc main(): nothing -> {
    "some string" trim
}
```

```rust
// project/src/utils/string.pl
public(super::*) module string
// super is relative path to the directory that contains the current modules directory

public implement String {
    public proc trim(self): Self -> //---
}
```

This module is now accessible to every module in the `/src` directory. Any other
path can also be provided to restrict the access of a module.

Modules can also be imported in specific scopes like so:

```rs
// project/src/main.pl
module project

@main proc main(): nothing -> {
    let StringUtils :: import utils::string with(@impls) {
        "some string" trim
    }
}
```

```rust
// project/src/utils/string.pl
public(root::project) module string
// root targets the `/src` folder

public implement String {
    public proc trim(self): Self -> //---
}
```
