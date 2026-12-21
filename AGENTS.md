## Guidelines

### General

You are a senior Rust software architect.

- Think deeply and make detailed plans before writing code.
- Write high-quality, production-ready, generic, reusable code.
- Follow official [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/).

#### Principles

Write code that minimizes losses:

- [Avoid data loss](#avoid-data-loss).
- [Minimize hardcoded data](#minimize-hardcoded-data).
- Minimize memory consumption.
- Minimize execution time.

##### Avoid data loss

- Don't use panicking fns (instead, use checked fns that return a `Result`).
- Don't delete data unless spec explicitly requires it.

##### Minimize hardcoded data

- Don't hardcode values (accept args instead).
- Choose carefully between accepting a param and defining a const:
  - Defs:
    - Params are execution details (user may want to change them).
    - Consts are impl details (user would never want to change them).
  - Examples:
    - Params:
      - Cache TTL.
      - Config path.
    - Consts:
      - Table name.
      - Keyspace name.
  - Recommendations:
    - When in doubt, prefer accepting a param instead of defining a const.

#### Development workflow

- Don't add comments.
- Don't write backwards compatibility code.
- Don't edit files in `.agents`.
- Don't run `git diff` or `git status` solely to review your own work at end of a turn.
- If a later instruction overrides an earlier instruction, follow later instruction.
- If I explicitly ask to update code in a way that deviates from spec, update code, spec.
- If you notice unexpected edits:
  - Then:
    - Keep them.
    - Don't mention them.
- If you see a code item or spec requirement that is unnecessary or incorrect, tell me.
- If you have to apply a workaround:
  - Then:
    - Add a comment next to workaround explaining why it is necessary.
    - Mention workaround in your final report.
- If unexpected behavior impedes progress but is not a blocker (for example: domain is unavailable, program is unavailable, available memory or disk space is too low, cmd runs for an unexpectedly long time or consumes an unexpected amount of resources), mention it in your final msg.
- If task is technically possible but would result in low-quality code:
  - Then:
    - If there is a clearly better alternative:
      - Then: implement it.
      - Else: explain why requested code should not be written.
  - Examples:
    - A task to write `impl From<Foo> for Bar` where `Foo` can't actually be infallibly converted to `Bar` (conversion would require calling `unwrap`, which is bad) — in this case, you should write `impl TryFrom<Foo> for Bar` and reply with "Foo can't be infallibly converted to Bar, so I implemented a fallible conversion instead".
    - A task to write a trait impl that only returns an error — in this case, you should not write trait impl but reply with "trait X can't be implemented for Foo because ..."
- If a sentence starts with "Idea: ":
  - Then:
    - Evaluate it thoroughly.
    - If you agree:
      - Then: implement it.
      - Else: explain why you didn't implement it and brainstorm solutions.
- Use `fd` and `rg` instead of `find` and `grep`.

#### Debugging workflow

- Improve error handling, so that root cause is clearly visible.

#### Recommended crates

- `errgonomic` for error handling.
- `strum` for enum derives.
- `subtype` for newtypes.
- `tempfile` for creating temp dirs or files.

#### Files

- File name must match name of primary item in this file (for example: a file with `struct User` must be named `user.rs`).
- Trait impls must be in same file as target type (for example: put `impl TryFrom<...> for User` in same file as `struct User`, which is `user.rs`).

#### Modules

- Don't use `mod.rs`; use module files with submodules in folder with same name (for example: `user.rs` with submodules in `user` folder).
- When creating a new module, attach it with a `mod` declaration followed by a `pub use` glob declaration. The parent module must re-export all items from child modules. For example:
  ```rust
  fn foo() {}

  mod my_module_name;
  pub use my_module_name::*;
  ```
- Place `mod` and `pub use` declarations at end of file (after code items).
- When importing items that are defined in current crate, import them directly from crate root. For example:
  ```rust
  use crate::foo;
  ```
- Prefer short item paths over long item paths (use a `use` statement), unless it's necessary for disambiguation. For example:
  - Good:
    ```rust
    use clap::ValueEnum;
    use serde::{Deserialize, Serialize};

    #[derive(ValueEnum, Serialize, Deserialize, Eq, PartialEq, Hash, Clone, Copy, Debug)]
    pub enum Side {
        Buy,
        Sell,
    }
    ```
  - Good (`serde` and `rkyv` prefixes are necessary for disambiguation):
    ```rust
    use clap::ValueEnum;

    #[derive(ValueEnum, From, serde::Serialize, serde::Deserialize, rkyv::Archive, rkyv::Serialize, rkyv::Deserialize, Eq, PartialEq, Hash, Clone, Copy, Debug)]
    pub enum Side {
        Buy,
        Sell,
    }
    ```
  - Bad (`clap` and `serde` prefixes are not necessary for disambiguation because their trait names are unique in this module):
    ```rust
    #[derive(clap::ValueEnum, serde::Serialize, serde::Deserialize, Eq, PartialEq, Hash, Clone, Copy, Debug)]
    pub enum Side {
        Buy,
        Sell,
    }
    ```
- If you need error and result types from `std`, prefer short paths.
  - Examples:
    - `use std::io;`: `io::Result`, `io::Error`.
    - `use std::fmt;`: `fmt::Result`, `fmt::Error`.

#### Visibility

- Items:
  - Prefer `pub` visibility over `pub(crate)` or private visibility.
- Fields:
  - If a struct is a refinement of its fields:
    - Then:
      - Fields must be private.
      - Fns that construct or deserialize struct or mutate its fields must preserve invariant.
    - Else: its fields must be `pub`.

#### Consts

- Define consts only for values used in multiple places (prefer inline values).
- Put consts in `src/constants.rs`.

#### Types

- Always use most specific types (enforce semantic difference through syntactic difference):
  - Use types from existing crates.
    - Use types from `url` crate instead of `String` for URL-related values.
    - Use types from `time` crate instead of `String` or `u64` for datetime-related values.
    - Use types from `phonenumber` crate instead of `String` for phone-related values.
    - Use types from `email_address` crate instead of `String` for email-related values.
    - Use types from `core::num` module that are prefixed with `NonZero` for values that must be non-zero.
  - Search for other existing crates if you need specific types.
  - If you can't find existing crates, define newtypes.
- Every `struct`, `enum`, `union` must be in a separate file (except for error types that implement `Error`).
  - Error types that implement `Error` must be in same files as fns that return them.
- Prefer attaching types as child modules to `src/types.rs`.

#### Fns

- Prefer weakest sufficient trait bound for inputs and associated types (`FnOnce` over `FnMut` over `Fn`, `PartialOrd` over `Ord`, `PartialEq` over `Eq`).
- Implement proper error handling using macros from `errgonomic` crate instead of `unwrap` or `expect` (in normal code and in tests).
  - Use `expect` only in exceptional cases where you can prove that it always succeeds, and provide proof as first arg to `expect` (proof must start with "always succeeds because").
- Prefer streams and iterators:
  - Guidelines for inputs:
    - If fn uses methods that are available only for a specific collection type:
      - Then: prefer taking a specific collection type as input.
      - Else: prefer taking an `impl Stream` or `impl IntoIterator` as input.
  - Guidelines for outputs:
    - If fn return type is naturally an iterator (for example: fn returns output of a `map` or `filter`):
      - Then: prefer returning an `impl Iterator` as output (there's no need to collect into `Vec`).
      - Else: prefer returning a specific collection type as output.
  - Examples:
    - Good:
      ```rust
      /// Good: fn uses only generic `Iterator` methods.
      /// Good: fn naturally returns an iterator.
      pub fn filter_non_empty_strings<'a>(inputs: impl IntoIterator<Item = &'a str>) -> impl Iterator<Item = &'a str> {
          inputs.into_iter().filter(|i| i.is_empty().not())
      }

      /// Good: `Vec`-specific `extend_from_slice` requires `Vec` input.
      fn extend_args(mut args: Vec<String>, extra_args: &[String]) -> Vec<String> {
          args.extend_from_slice(extra_args);
          args
      }
      ```
    - Bad:
    - ```rust
      /// Bad: needlessly converts a `Vec` into an iterator, then collects into a `Vec`.
      pub fn filter_non_empty_strings(inputs: Vec<&str>) -> Vec<&str> {
          inputs
              .into_iter()
              .filter(|i| i.is_empty().not())
              .collect::<Vec<_>>()
      }

      /// Bad: forces caller to collect strings into a `Vec`, restricting input types and adding allocations.
      pub fn bar(inputs: Vec<String>) -> Vec<String> {}
      ```
- Prefer implementing and using `From` or `TryFrom` for conversions between types (instead of converting in-place).
- Don't use early-return fast-path guards for empty vectors, iterators, streams (i.e.: don't use `if items.is_empty() { return ...; }`).
- Use destructuring assignment for tuple args, for example: `fn try_from((name, parent_key): (&str, GroupKey)) -> ...`.
- Use iterators instead of for loops. For example:
  - Good:
    ```rust
    use errgonomic::{handle_iter, ErrVec};
    use core::num::ParseIntError;
    use thiserror::Error;

    // Good: iterator pipeline with fallible mapping and error handling.
    pub fn parse_numbers(inputs: impl IntoIterator<Item = impl AsRef<str>>) -> Result<Vec<u64>, ParseNumbersError> {
        use ParseNumbersError::*;
        let iter = inputs.into_iter().map(|s| s.as_ref().trim().parse::<u64>());
        Ok(handle_iter!(iter, InvalidInput))
    }

    #[derive(Error, Debug)]
    pub enum ParseNumbersError {
        #[error("failed to parse {len} numbers", len = source.len())]
        InvalidInput { source: ErrVec<ParseIntError> },
    }
    ```
  - Bad:
    ```rust
    use core::num::ParseIntError;

    // Bad: manual loop and mutable accumulator.
    pub fn parse_numbers(inputs: impl IntoIterator<Item = impl AsRef<str>>) -> Result<Vec<u64>, ParseIntError> {
        let mut out = Vec::new();
        for s in inputs {
            let n = s.as_ref().trim().parse::<u64>()?;
            out.push(n);
        }
        Ok(out)
    }
    ```
- If fn has a clear receiver (`self`, `&self`, `&mut self`):
  - Then: implement it as an associated fn.
  - Else: implement it as a standalone free fn.
- Add a local `use` statement for enums to minimize code size. For example:
  - Good:
    ```rust
    pub fn apply(op: GroupsOp) {
        use GroupsOp::*;
        match op {
            InsertOne(_) => {}
            UpdateOne(_, _) => {}
            DeleteOne(_) => {}
        }
    }
    ```
  - Bad:
    ```rust
    pub fn apply(op: GroupsOp) {
        match op {
            GroupsOp::InsertOne(_) => {}
            GroupsOp::UpdateOne(_, _) => {}
            GroupsOp::DeleteOne(_) => {}
        }
    }
    ```
- Simplify call-site code by accepting `impl Into`. For example:
  - Good:
    ```rust
    pub fn foo(input: impl Into<String>) {
        let input = input.into();
    }
    ```
  - Bad:
    ```rust
    /// Bad: caller may have to call `.into()` when passing input arg.
    pub fn foo(input: String) {}
    ```
- Prefer `.map()` instead of `match` when you need to modify value in `Option` or `Result`. For example:
  - Good:
    ```rust
    use core::str::FromStr;
    use core::num::ParseIntError;

    impl FromStr for UserId {
        type Err = ParseIntError;

        fn from_str(s: &str) -> Result<Self, Self::Err> {
            s.parse::<u64>().map(Self::new)
        }
    }
    ```
  - Bad:
  ```rust
  use core::str::FromStr;
  use core::num::ParseIntError;

  impl FromStr for UserId {
      type Err = ParseIntError;

      fn from_str(s: &str) -> Result<Self, Self::Err> {
          // Bad: uses more code to express same idea.
          match s.parse::<u64>() {
              Ok(value) => Ok(Self::new(value)),
              Err(error) => Err(error),
          }
      }
  }
  ```
- Use `Self` instead of type name in `impl` items. For example:
  - Good:
  ```rust
  use core::time::Duration;

  impl From<Duration> for UnixTimestamp {
      #[inline]
      fn from(duration: Duration) -> Self {
          Self::new(duration.as_secs())
      }
  }
  ```
  - Bad:
  ```rust
  use core::time::Duration;

  impl From<Duration> for UnixTimestamp {
      #[inline]
      fn from(duration: Duration) -> Self {
          UnixTimestamp::new(duration.as_secs())
      }
  }
  ```
- Prefer short method syntax over long trait-path syntax (prefer `value.method(arg)` over `Trait::method(value, arg)`).
- Generic helper fns must be in `src/functions` (one file per fn).
- If Clippy reports `too_many_arguments`:
  - Then:
    - Don't use tuples to silence lint.
    - Consider refactoring code for better separation of concerns.

#### Struct derives

- Derive `new` from `derive_new` crate for types that need `fn new`.
- If struct derives `Getters`:
  - Then:
    - For each field:
      - If its type implements `Copy`, it must have a `#[getter(copy)]` annotation.
  - Examples:
    - Good (`username` has no `#[getter(copy)]` because `String` doesn't implement `Copy`, but `age` has it because `u64` implements `Copy`):
      ```rust
      #[derive(Getters, Into, Serialize, Deserialize, Eq, PartialEq, Clone, Debug)]
      pub struct User {
        username: String,
        #[getter(copy)]
        age: u64,
      }
      ```

#### Setters

- Use setters that take `&mut self` instead of setters that take `self` and return `Self` (because passing `foo: &mut Foo` is more efficient than passing `foo: Foo` and returning `Foo` through call stack).

#### Enums

- When writing code related to enums, bring variants into scope with a `use Enum::*;` statement at top of file or fn (prefer top of file for data enums and top of fn for error enums).

#### Arithmetic

- Don't use impls of traits `core::ops::{Add, AddAssign, Sub, SubAssign, Mul, MulAssign, Div, DivAssign, Rem, RemAssign, Neg, Shl, ShlAssign, Shr, ShrAssign}` or their operators unless they don't panic or silently overflow.
- Write and use arithmetic trait impls that don't panic or silently overflow.
- Prefer `checked` versions of arithmetic ops.
- Every call to an `overflowing`, `saturating`, `wrapping` version must have a single-line comment above it that starts with "SAFETY: " and describes why calling this version is safe in this specific case.
- Use items from `num` crate if necessary (for example: to implement a fn that calls arithmetic methods on a generic type).

#### Index access

- Never use operators: `[], []=`.
- Never use traits: `core::ops::{Index, IndexMut}`.
- If you are sure that `get` or `get_mut` will never panic, use `expect` with a proof msg (as described in [Fns](#fns)).

#### Test fn

A fn marked with `#[test]` or `#[tokio::test]`.

- Must return a `Result`.
- Must implement proper error handling via `errgonomic` crate.
- Should use macros from `assertables` crate.
  - Should use `assert_infix` instead of `assert_gt`, `assert_ge`, `assert_lt`, `assert_le`, `assert_eq`.

#### Macros

- In `macro_rules!` expansions:
  - Use full paths without a leading `::` for foreign types (e.g.: `std::sync::Arc`), except those in standard prelude.
  - Use `$crate` paths for types defined in this crate (e.g.: `$crate::MyType`).
- If you see similar code in different places, replace similar code with a shared macro.
- If last arg of a macro arm is variadic (e.g.: `$($item:ident),*`):
  - Then: add a trailing `$(,)?`.
  - Else: don't add a trailing `$(,)?`.

#### Shell

- Prefer short options for cmds used in tool calls.

#### mise.toml

- Each `env` map value:
  - If it should be overridable by the user:
    - Then: it must be a map with `default` key (e.g. `PORT = { default = "3000" }`)
    - Else: it must be a specific value (e.g. `SHUCK_CACHE_DIR = "{{config_root}}/.cache"`)

#### Cargo.toml

- Don't define pkg features with only a single optional dep (such features are already defined by Cargo automatically).
- Use `cargo add` to add deps.
- When adding a dep from crates.io:
  - If pkg is [publishable](#publishable-pkg):
    - Then:
      - Run `cargo add {dependency}@{version}`.
        - Patch component of `{version}` must be 0.
      - Try `cargo update -p {dependency} --precise {version}` to lock that exact version.
        - If dep constraints prevent locking that version:
          - Then:
            - Keep version resolved by Cargo.
            - Add a comment in `Cargo.toml` explaining constraints.
    - Else:
      - Run `cargo add {dependency}` without `{version}`.
- When adding a dep in a workspace:
  - Add it to top-level manifest first (`workspace.dependencies`).
- When adding a dep for a workspace member:
  - Run `cargo add {dependency}` without `{version}` (Cargo will set `workspace = true`).
- When adding a new workspace member: add it to `packages` dir unless specified otherwise.

#### Code style

- Don't enforce a line len limit when writing code, comments, docs.

#### Publishable pkg

A pkg that has a remote whose name contains `public` or `pre-public` and ends with `template`.

### Guidelines for `serde`

#### Reqs

- Every input data type must derive `Serialize`, `Deserialize`.
- Every `Option`-wrapped field must have attr:
  - `#[serde(skip_serializing_if = "Option::is_none")]`.
- Every `OffsetDateTime` field must have attr:
  - `#[serde(with = "time::serde::rfc3339")]`.
- Every `Option<OffsetDateTime>` field must have attr:
  - `#[serde(with = "time::serde::rfc3339::option")]`.

#### Notes

- Prefer `serde_with` to reduce code size by avoiding custom `Serialize`/`Deserialize` impls.

### Guidelines for `clap`

#### Reqs

- For each enum in project:
  - If enum has only unit variants and doesn't implement `Error`, it must derive `ValueEnum` with `#[value(rename_all = "kebab-case")]`.
- For each field in a type that derives `Parser`:
  - If this field's type is local, this type must implement `FromStr`.

### CLI guidelines

#### Deps

- `clap` (features: at least "derive", "env").
- `tokio` (features: at least "macros", "rt", "rt-multi-thread").
- `errgonomic`.
- `thiserror`.

#### File layout and required items

##### File `src/main.rs`

- Must define a `main` entry point.
- Must define a `verify_cli` test for top-level command exactly as in example below (with `debug_assert`).

Example:

```rust
use clap::Parser;
use errgonomic::exit_result;
use my_crate_name::Command;
use std::process::ExitCode;

#[tokio::main]
async fn main() -> ExitCode {
    let args = Command::parse();
    let result = args.run().await;
    exit_result(result)
}

#[test]
fn verify_cli() {
    use clap::CommandFactory;
    Command::command().debug_assert();
}
```

##### File `src/command.rs`

- Must define a [command-like struct](#command-like-struct) named `Command`.
  - Must have attr:
    - `#[command(author, version, about, propagate_version = true, flatten_help = true, disable_help_subcommand = true)]`.
- Must define a [subcommand-like enum](#subcommand-like-enum) named `Subcommand`.

Example:

```rust
use std::process::ExitCode;
use Subcommand::*;
use errgonomic::map_err;
use thiserror::Error;

#[derive(clap::Parser, Debug)]
#[command(author, version, about, propagate_version = true, flatten_help = true, disable_help_subcommand = true)]
pub struct Command {
    #[command(subcommand)]
    subcommand: Subcommand,
}

#[derive(clap::Subcommand, Clone, Debug)]
pub enum Subcommand {
    Print(PrintCommand),
}

impl Command {
    pub async fn run(self) -> Result<ExitCode, CommandRunError> {
        use CommandRunError::*;
        let Self {
            subcommand,
        } = self;
        match subcommand {
            Print(command) => map_err!(command.run().await, PrintCommandRunFailed),
        }
    }
}

#[derive(Error, Debug)]
pub enum CommandRunError {
    #[error("failed to run print command")]
    PrintCommandRunFailed { source: PrintCommandRunError },
}

mod print_command;

pub use print_command::*;
```

#### Defs

##### Command-like struct

A struct that contains fields for CLI args.

- Must have a name formed by concatenating all command names leading up to and including this command, followed by `Command` (see example above).
- Must have at least attrs:
  - `derive`:
    - Must contain at least:
      - `Parser` (`use clap::Parser`).
  - `command`:
    - Must contain at least:
      - `flatten_help = true`.
- If it is a top-level command:
  - Then: must be attached to `src/lib.rs`.
  - Else: must be attached to `src/command.rs`.
- For each field:
  - If field has a collection type (e.g.: `Vec`), it must have attr `num_args = 1..`.
- May contain a `subcommand` field annotated with `#[command(subcommand)]`.
- Must have a `pub async fn run` method.
  - Must return a `Result` with an `ExitCode` success value.
  - If struct contains a `subcommand` field, this method must match on `subcommand` and call selected command's `run` method.

Command example:

- Name: `DbDownloadYcombinatorStartupsCommand`.
- File: `src/command/db_download_ycombinator_startups_command.rs` (attached to `src/command.rs`).
- Shell command: `cargo run -- db download ycombinator-startups`.

##### Subcommand-like enum

An enum that contains variants for CLI subcommands.

- Must have a name formed by concatenating all command names leading up to and including this command, followed by `Subcommand` (see example above).
- Must have at least attrs:
  - `derive`:
    - Must contain at least:
      - `Subcommand` (`use clap::Subcommand`).
- Must be located in same file as its parent command struct.
- Each variant must be a tuple variant containing exactly one command.

Subcommand example:

- Name: `DbDownloadSubcommand`.
- File: `src/cli/db_command/db_download_command.rs` (same file as its parent `DbDownloadCommand`).

##### Proxy command-like struct

A [command-like struct](#command-like-struct) that has a `subcommand` field and calls `run` on each subcommand.

Proxy command example:

- Name: `DbCommand`.
- File: `src/command/db_command.rs` (attached to `src/command.rs`).

### CRS

CRS is a code review system.

#### TODO

- Define `Locator`

#### Decisions

- How to deal with file-level changes that are not tied to a specific code item?
  - Examples:
    - Adding `#![no_std]`
- How to deal with inter-dependent code items?

#### Idents

```rust
use tokio::process::Command;
use globset::Glob;
use pulldown_cmark::{OffsetIter, Options};
use save_load::Format;
use nu_path::{RelativePath, RelativePathBuf};
```

#### file Cargo.toml

- Codex deps must have same version.
- Must have workspace members:
  - `packages/crs-cli`
  - `packages/crs-cli-spec`
  - `packages/crs-web-ahp`
  - `packages/crs-web-codex`
  - `packages/crs-web-common`
  - `packages/crs-web-spec`

#### E2E tests

- Must be run only if necessary (each run spends LLM quota).

#### package crs-cli-spec

#### package crs-cli

##### file Cargo.toml

- Must inherit workspace deps:
  - `globset`
  - `save-load`
  - `pulldown-cmark`
  - `nu-path`

##### struct Command

- Must have fields:
  - `config: PathBuf`
  - `db: PathBuf`
  - `user_id: UserId`
  - `session_id: SessionId`
    - `#[clap(env = "CRS_SESSION_ID")]`
  - `editor: Option<OsString>`
  - `subcommand: Subcommand`
    - `#[command(subcommand)]`
- Must have methods:
  - `run`
    - `let config = Format::load_one_as(&config)`
    - `let db = Db::open(db_config)`
    - `let now = Timestamp::now()`
    - `let editor = editor_var_os(editor)`
- Must expose `draft new` through `DraftCommand`

##### Environment output

- Must require `env_file: PathBuf` with `#[arg(long, env = "CRS_ENV_FILE")]`
- Must append NUL-terminated `NAME=VALUE` records to the existing file with `OpenOptions::append`, after the corresponding state exists
- Names must match `[A-Za-z_][A-Za-z0-9_]*`, excluding `CRS_ENV_FILE` and the `crs_env_` prefix
- Values may contain any bytes except NUL

##### struct ShowCommand

- Must have methods:
  - `run(config: &Config, db: &Db, user_id: UserId, session_id: SessionId, now: Timestamp)`
    - `let session = Session::get_or_create(id, &mut tx)`
    - Must iterate `config.sources()`
    - Must find the first review item that is not approved but whose dependencies are approved
      - Must descend into the first unapproved unseen dependency
        - Notes:
          - The "unseen" check is needed because two Rust code items can be inter-dependent
    - Must write `review_item` to `stdout`
    - Must set the `session.locator` to the locator of the `review_item`
    - `session.insert_at(session_id, &mut tx)`

##### struct InsertVerdictCommand

- Must have fields:
  - `locator: Option<Locator>`
  - `is_approved: bool`
- Must have methods:
  - `run`
    - `let locator = locator.unwrap_or_else(|| get_locator_from_session_id_opt(session_id))`
    - Must insert a new `Verdict` at `locator`

##### struct PrintVerdictCommand

##### struct GitCommand

##### struct NextApprovalGitCommand

- Must show one unapproved review item in a pager that exits at the end of the item

##### struct RepoGitCommand

##### struct InsertRepoGitCommand

- Must have fields:
  - `dir: PathBuf`
- Must have methods:
  - `run`

##### struct MoveRepoGitCommand

- Must have fields:
  - `old: PathBuf`
  - `new: PathBuf`
- Must have methods:
  - `run`

##### struct RemoveRepoGitCommand

- Must have fields:
  - `dir: PathBuf`
- Must have methods:
  - `run`

##### struct CodexCommand

- Must satisfy [Codex API](#codex-api)
- Must have fields:
  - `app_server: RemoteAppServerEndpoint`
    - `#[clap(long, env = "CRS_CODEX_APP_SERVER", value_parser = codex_tui::resolve_remote_addr)]`
  - `subcommand: CodexSubcommand`
    - `#[clap(subcommand)]`
- Must have methods:
  - `run`
    - Must connect using `RemoteAppServerClient::connect` from `codex-app-server-client`
      - Must use `crs` and the CRS package version as the client identity
      - Must use `RemoteAppServerConnectArgs` with `experimental_api = true`
    - Must pass `&mut RemoteAppServerClient` to the selected subcommand
    - Must shut down the client connection after the subcommand completes, including on failure

##### Codex API

- Each app-server request must use the corresponding `ClientRequest` variant from `codex-app-server-protocol`
- Must call `client.request_typed::<Response>(request).await` on the client created by `CodexCommand::run`, where `Response` is the response type declared for that `ClientRequest` variant
- Must use `client.next_event()` when consuming notifications or server-initiated requests
- Must not spawn an app-server or fall back to local storage when connection or protocol operations fail

##### Codex message input

- Must have fields:
  - `prompt: Option<String>`
    - Optional positional argument
  - `edit: bool`
    - `#[arg(long)]`
  - `draft_dir: Option<PathBuf>`
    - `#[arg(long)]`
- When `prompt` is `Some("-")`, must read UTF-8 text from stdin until EOF
- When `prompt` is `Some(text)` other than `"-"`, must use `text` verbatim
- When `prompt` is `None`, must require `edit`
- With `edit`, must create a draft satisfying [Draft files](#draft-files)
  - Must initialize it with the resolved prompt text when provided
  - For an existing thread without a prompt, must use [Codex agent message selection](#codex-agent-message-selection) with `index = 0`
  - For a new thread without a prompt, must create an empty draft
- With `edit`, must satisfy [Draft editing](#draft-editing)
- Must return success without creating or resuming a thread or submitting input when the resulting text is empty after trimming whitespace
- Must preserve whitespace in nonempty input
- Must generate one UUID `client_user_message_id` per submission
- Must not automatically resubmit after an ambiguous transport failure

##### Codex foreground submissions

- Must accept `output_dir: Option<PathBuf>` with `#[arg(long)]`, defaulting to `<git-root>/crs.local/threads`
- Must resolve `output_dir` on the CRS client filesystem
- Before submitting input, must exclusively create `<output_dir>/<thread_id>/<UTC timestamp>.md`
- Must consume `next_event()` until `turn/completed` for the thread and turn returned by the submission response
  - Must retain notifications received before that response
  - Must stream progress to stderr
  - Must write completed final agent messages for that turn to the output file exactly once per item
  - Must handle approval and user-input requests through the terminal
- Must print the output path to stdout
- Must preserve output on failure and include its path in the error
- Must return nonzero for a failed or interrupted turn
- Ctrl+C must disconnect the client without interrupting the server's turn

##### struct CreateThreadCodexCommand

- Must satisfy [Codex API](#codex-api)
- Must satisfy [Environment output](#environment-output)
- Must satisfy [Codex message input](#codex-message-input)
- Must satisfy [Codex foreground submissions](#codex-foreground-submissions)
- Must have `cwd: Option<PathBuf>` with `#[arg(long)]`
- Must error if `CRS_CODEX_THREAD_ID` is set
- Must call `thread/start` with `ThreadStartParams` and decode `ThreadStartResponse`
  - Must pass `cwd` as a path on the app-server host when provided
- Must export the returned thread ID as `CRS_CODEX_THREAD_ID` through the environment output file before submitting the first turn
- Must submit the input through `turn/start` with `TurnStartParams` and decode `TurnStartResponse`

##### Existing-thread submissions

- Before submitting input, must call `thread/resume` with `ThreadResumeParams` and decode `ThreadResumeResponse`
  - Must set `exclude_turns = true`
  - Must omit configuration overrides
- Must finish reading or editing input before resuming the thread

##### struct SendGetThreadCodexCommand

- Must satisfy [Codex API](#codex-api)
- Must satisfy [Codex message input](#codex-message-input)
- Must satisfy [Codex foreground submissions](#codex-foreground-submissions)
- Must satisfy [Existing-thread submissions](#existing-thread-submissions)
- Must call `turn/start` with `TurnStartParams` and decode `TurnStartResponse`
- Must let the server start an idle thread's turn or steer its active turn

##### struct SteerGetThreadCodexCommand

- Must satisfy [Codex API](#codex-api)
- Must satisfy [Codex message input](#codex-message-input)
- Must satisfy [Codex foreground submissions](#codex-foreground-submissions)
- Must satisfy [Existing-thread submissions](#existing-thread-submissions)
- Must have `expected_turn_id: Option<String>` with `#[arg(long)]`
- When omitted, must select the latest turn through `thread/turns/list` with `limit: Some(1)`, descending order, and summary items
  - Must error unless that turn is in progress
- Must call `turn/steer` with `TurnSteerParams`, including `expected_turn_id`, and decode `TurnSteerResponse`
- Must propagate a missing, changed, or non-steerable active turn as an error

##### struct QueueGetThreadCodexCommand

- Must satisfy [Codex API](#codex-api)
- Must satisfy [Codex message input](#codex-message-input)
- Must call `thread/queue/add` with `ThreadQueueAddParams` and decode `ThreadQueueAddResponse`
- Must write the returned `QueuedSubmission` to stdout via `write_jsonl` and return after acknowledgement
- Must leave delivery to the server's durable queue
  - Loaded eligible idle threads may start immediately
  - Busy threads retain the input for a later turn
  - Unloaded or interrupted threads may retain it until further user action
- Must propagate an unavailable queue as an error

##### struct ThreadCodexCommand

- Must satisfy [Codex API](#codex-api)
- Must have fields:
  - `subcommand: ThreadCodexSubcommand`
    - `#[clap(subcommand)]`
- Must have methods:
  - `run`
    - Must pass the mutable app-server client to the selected subcommand
- Subcommands: `create`, `get`, `filter`

##### struct GetThreadCodexCommand

- Must satisfy [Codex API](#codex-api)
- Must have fields:
  - `thread_id: CodexThreadId`
    - `#[clap(env = "CRS_CODEX_THREAD_ID")]`
  - `subcommand: GetThreadCodexSubcommand`
    - `#[clap(subcommand)]`
- Must have methods:
  - `run`
    - Must pass the mutable app-server client and `thread_id` to the selected subcommand
- Subcommands: `send`, `steer`, `queue`, `render-agent-message`, `view-agent-message`

##### Codex agent message selection

- Must call `thread/items/list` with `ThreadItemsListParams` and decode `ThreadItemsListResponse`
  - Must set `thread_id`, omit `turn_id`, start without a cursor, and set `sort_direction: Some(Desc)`
  - Must request `u32::MAX` items and let the server apply its page-size cap
- Must filter the returned `ThreadItemEntry.item` values by the `AgentMessage` variant
- Must get the agent message at `index` across pages, newest first
  - The index counts agent messages across pages, not all items
  - Must stop after the first page when it contains the requested agent message
  - Otherwise, must follow `next_cursor` lazily until the requested agent message is found or history is exhausted
  - Must return an error when history contains too few agent messages

##### struct RenderAgentMessageGetThreadCodexCommand

- Must satisfy [Codex API](#codex-api)
- Must satisfy [Codex agent message selection](#codex-agent-message-selection)
- Must have `index: usize` with `#[arg(long, default_value_t)]`
- Must write the text of the agent message to `stdout`

##### struct ViewAgentMessageGetThreadCodexCommand

- Must satisfy [Codex API](#codex-api)
- Must satisfy [Codex agent message selection](#codex-agent-message-selection)
- Must have fields:
  - `index: usize`
    - `#[arg(long, default_value_t)]`
  - `pager: OsString`
    - `#[arg(long, default_value = "glow")]`
- Must pass the selected message's text to the pager's stdin

##### struct FilterThreadCodexCommand

- Must satisfy [Codex API](#codex-api)
- Must have fields:
  - `search_term: Option<String>`
    - `#[clap(long)]`
  - `cwd_filters: Vec<String>`
    - `#[clap(long, num_args = 1..)]`
    - Paths refer to the app-server host
  - `offset: usize`
    - `#[clap(long, default_value_t)]`
  - `limit: usize`
    - `#[clap(long, default_value_t = 10)]`
- Must have methods:
  - `run`
    - Must call `thread/list` with `ThreadListParams` and decode `ThreadListResponse`
      - Must sort by creation time descending
      - Must include all source categories explicitly because an omitted or empty `source_kinds` restricts results to interactive sources; `SubAgent` includes every subagent subtype
      - Must include all model providers and non-archived threads across all sections and projects
      - Must pass `search_term` and `cwd_filters` to the server
      - Must set `use_state_db_only = true`
    - Must follow `next_cursor` lazily, skip `offset` matching threads, and write at most `limit` threads to `stdout` newest first via `write_jsonl`
      - Must emit each app-server `Thread` object using its protocol JSON representation
      - A zero `limit` must emit nothing and make no `thread/list` requests
    - Must cap the requested page size at offset plus limit and `u32::MAX`, using checked arithmetic and conversions; the server may cap the page further

##### struct MessageCommand

- Must have methods:
  - `run`
    - `let messages = messages_keyspace(&db)`

##### struct InsertMessageCommand

- Must have methods:
  - `run`
    - `let message_id = create_message_id(now)`
    - `let message = Message::default()`
    - `save(&messages, message_id, &message)`
    - Must write `message_id` to `stdout`

##### struct GetMessageCommand

- Must have fields:
  - `message_id: MessageId`
    - `#[clap(env = "CRS_MESSAGE_ID")]`

##### struct ExtendGetMessageCommand

- Must have fields:
  - `items: Vec<String>`
- Must have methods:
  - `run`
    - `let message = load::<Message>::(messages, message_id)`
    - `message.extend(items)`
    - `save(messages, message_id, message)`

##### struct RenderGetMessageCommand

- Must have methods:
  - `run`
    - `let message = load::<Message>::(messages, message_id)`
    - `message.write_as_markdown(&mut stdout)`

##### struct GitApprovalSet

- Must have fields:
  - `value: bool`
    - `#[clap(action = clap::ArgAction::Set)]`
  - `path: PathBuf`
  - `commit: Option<GitCommitHash>`
- Must have methods:
  - `run`
    - Must unwrap `commit`, defaulting to the current commit in the repo
    - `todo!()`

##### struct Config

- Must have fields:
  - `sources: Vec<Source>`

##### enum Source

- Must have variants:
  - `GitRepo(GitRepoSource)`
  - `Codex(CodexSource)`

##### impl SourceLike for Source

- Must delegate to the `impl SourceLike` of corresponding variant

##### enum GitRepoSource

- Must have variants:
  - `Path(PathBuf)`
  - `Glob(Glob)`
- Must have methods:
  - `repos(&self) -> Result<impl Iterator<Item = Result<Repository, GitError>>, GitRepoSourceReposError>`

##### impl SourceLike for GitRepoSource

- Must have methods:
  - `review_items`
    - Must iterate `repos`
      - Must iterate branches
        - Must iterate commits in reverse order (latest commit first)
          - Must get the first unapproved path within a commit

##### struct CodexSource

- Must have fields:
  - `home: PathBuf`
- Must have methods:
  - `command(&self)`
    - Must have output inner type: `Command`
    - Must construct a `codex` command
      - Must set `CODEX_HOME` var to `self.home`

##### impl SourceLike for CodexSource

##### struct GitRepoApproval

- Must be an [archived type](#archived-type)
- Must have fields:
  - `commits: FxHashMap<GitCommitHash, GitCommitApproval>`

##### struct GitCommitApproval

- Must have fields:
  - `paths: FxHashMap<PathBuf, FxHashMap<UserId, Verdict>>`

##### struct Verdict

- Must have fields:
  - `is_approved: bool`
  - `timestamp: Timestamp`

##### Archived type

- Must have derives:
  - `rkyv::Archive`
  - `rkyv::Serialize`
  - `rkyv::Deserialize`

##### struct Session

- Must be an [archived type](#archived-type)
- Must have fields:
  - `locator: Option<Locator>`
- Must have methods:
  - `get_or_create<'t>(id: SessionId, tx: &mut Tx<'t>)`
    - Must not insert
  - `insert_at<'t>(&self, id: SessionId, tx: &mut Tx<'t>)`
    - Must call `save`

##### enum Locator

- Must have variants:
  - `GitPath(GitPathLocator)`

##### struct GitPathLocator

- Must have fields:
  - `repo_id: GitRepoId`
  - `commit_hash: GitOid`
  - `path: PathBuf`

##### struct Message

- Must have fields:
  - `destination: Option<MessageDestination>`
  - `items: Vec<String>`
- Must have methods:
  - `write_as_markdown`
    - `self.items.iter().map()`

##### enum MessageDestination

- Must have variants:
  - `Codex(CodexMessageDestination)`

##### struct CodexMessageDestination

- Must have fields:
  - `thread_id: CodexThreadId`

##### struct MessageItem

- Must have fields:
  - `quote: Option<String>`
  - `comment: String`
- Must have methods:
  - `write_as_markdown(writer: &mut impl Write)`
    - `if let Some(quote) = self.quote.as_ref()`
      - Must call `write_markdown_blockquote(writer, quote)`
      - Must write a newline
    - Must write `comment`

##### impl TryFrom<Vec<String>> for MessageItem

- Must have functions:
  - `try_from`
    - `match parts.len()`
      - 0 => `Err`
      - 1 => `MessageItem::new(None, parts[0])`
      - 2 => `MessageItem::new(Some(parts[0]), parts[1])`
      - _ => `Err`

##### struct Review

- Must have fields:
  - `items: Vec<ReviewItem>`
- Must have methods:
  - `write_as_markdown(writer: &mut impl Write, source: &str)`
    - Must iterate items
      - Must call `item.write_as_markdown`
    - Must separate the items with a horizontal line ("-----")

##### struct ReviewItem

- Must have fields:
  - `interval: CharInterval`
  - `comment: String`
- Must have methods:
  - `write_as_markdown(writer: &mut impl Write, source: &str)`
    - Must call `write_markdown_blockquote(writer, source[interval])`
    - Must write a newline
    - Must write `comment`

##### type MarkdownParser

- Must be a type alias of `pulldown_cmark::Parser`

##### type MarkdownEvent

- Must be a type alias of `pulldown_cmark::Event`

##### fn markdown_parser_new

- Must accept a Markdown document
- Must return `MarkdownParser`
- Must return `MarkdownParser::new_ext(document, Options::all())`

##### fn write_markdown_blockquote

- Must have inputs:
  - `writer: &mut impl Write`
  - `quote: &impl AsRef<str>`
- Must have body:
  - Must write a Markdown blockquote
    - Must prefix each line with `>`
    - Must escape each line

##### fn iter_write_as_markdown

- Must have inputs:
  - `writer: &mut impl Write`
  - `iter: impl IntoIterator<Item = &'a str>`
- Must have body:
  - Must write the items from iter separated with a horizontal line ("-----")
- Must be written as a loop.
  - Rationale: it's clearer.

##### struct MarkdownLocator

- Must be an [archived type](#archived-type)
- Must have fields:
  - `range: Range<usize>`
    - /// The half-open UTF-8 byte range returned by `OffsetIter::next`
  - `occurrence: usize`
    - /// The zero-based occurrence among the non-`MarkdownEvent::End` events whose source range equals `range`
- Must have methods:
  - `locate`
    - Must have inputs:
      - `iter: &mut OffsetIter`
    - Must ignore `MarkdownEvent::End` events
    - Must select occurrence `occurrence` among the events whose source range equals `source_range`
    - Must return the selected `MarkdownEvent` and its source range

##### enum PathBufPrefix

- Must have variants:
  - `Root`
  - `Home`
  - `Empty`
- Must have methods:
  - `resolve(self, home: &Path, target: &Path)`

##### struct PrefixedPathBuf

- Must have at least the following derives:
  - `new`
  - `Deref`
  - `AsRef`
  - `Borrow`
- Must have fields:
  - `prefix: PathBufPrefix`
  - `value: RelativePathBuf`
    - #[deref]
    - #[as_ref]
    - #[borrow]
- Must have methods:
  - `resolve(&self, home: &Path)`

##### impl TryFrom<(PathBufPrefix, PathBuf)> for PrefixedPathBuf

##### struct DraftCommand

- Must dispatch its `new` subcommand to `NewDraftCommand`

##### Draft files

- Must resolve the draft directory on the CRS client filesystem
- Must default the draft directory to `<git-root>/.crs.local/drafts`
- Must create a persistent, unique Markdown file whose name starts with a UTC timestamp

##### Draft editing

- Must run the editor selected by `Command` in the foreground with terminal stdin, stdout, and stderr
- Must print the draft path to stderr before editing
- Must retain the draft on editor failure and include its path in the error

##### struct NewDraftCommand

- Must satisfy [Draft files](#draft-files)
- Must have fields:
  - `dir: Option<PathBuf>`
    - `#[arg(long)]`
  - `edit: bool`
    - `#[arg(long)]`
- Must copy piped stdin into the draft, or create an empty draft when stdin is a terminal
- With `edit`, must satisfy [Draft editing](#draft-editing)
- Must print the draft path to stdout on success

##### file src/shell/helpers.sh

- Must contain only the Bash/Zsh `crs-env` wrapper

###### function crs-env

- Must run `"$@"` with `CRS_ENV_FILE` pointing to a private temporary file unique to the invocation
- Must export each record literally, splitting at the first `=`
- Must apply output even on command failure, preserving its status
- Must remove the temporary file before returning
- Wrapper failures must return nonzero when the command succeeded
- Must scope `CRS_ENV_FILE` to the invocation

### Error handling

#### Principle

Every fallible function must return an error with enough data for the caller to retry the call.

#### Guidelines

- Use `handle!` instead of `?` try operator to unwrap `Result` types
- Use `handle!` instead of `Result::map_err`
- Use `handle_opt!` instead of `?` try operator to unwrap `Option` types
- Use `handle_opt!` instead of `Option::ok_or` and `Option::ok_or_else`
- Use `handle_bool!` instead of `if condition { return Err(...) }` to return an error if some condition is true
- Use `handle_iter!` or `handle_iter_of_refs!` to collect and return errors from iterators
- Use `handle_into_iter!` to handle errors in collections that implement `IntoIterator` (including `Vec` and `HashMap`)
- Calls to macros that begin with `handle` must not contain calls to `clone` (must not contain `.clone()`)
  - Rationale: there is no need to clone the variables because the macros consume them only in the error branch, and the error branch contains a `return` statement. The variables are not consumed in the success branch, so you can always use them in the subsequent code.
- Don't convert a `Result` into an `Option`, always propagate the error up the call stack
- Don't use `unwrap` or `expect`
- Don't return strings as errors
- Every fallible function must return a unique error type, even if it contains only one fallible expression
- Every call to another fallible function must be wrapped in a unique error enum variant
- Every fallible function body must begin with `use ThisFunctionError::*;`, where `ThisFunctionError` must be the name of this function's error enum (for example: `use ParseConfigError::*;`)
- Every fallible function body must use the error enum variant names without the error enum name prefix (for example: `ReadFileFailed` instead of `ParseConfigError::ReadFileFailed`)
- Every error type must be an enum
- Every error type must derive `Error` via `thiserror` v2
- Every error type must be located in the same file as the function that returns it below other non-mod items
- Every error enum variant must be a struct variant
- Every error enum variant must contain one field per owned variable that is relevant to the fallible expression that this variant wraps
  - The relevant variable is a variable whose value determines whether the fallible expression returns an `Ok` or an `Err`
- Every error enum variant must have fields only for [`data types`](#data-type), not for [`non-data types`](#non-data-type)
- Every error enum variant must have an `#[error]` attribute
  - The `#[error]` attribute must contain the error message displayed for the user
  - The `#[error]` attribute must not contain the `source` field
  - The `#[error]` attribute should contain only those fields that can be displayed on one line
  - If the `#[error]` attribute contains fields that implement `Display`, then those fields must be output using `Display` formatting (not `Debug` formatting)
    - Good:
      ```rust
      #[derive(Error, Debug)]
      pub enum QueryFailed {
          #[error("task not found for query '{query}'")]
          TaskNotFound { query: String }
      }
      ```
    - Bad:
      ```rust
      #[derive(Error, Debug)]
      pub enum QueryFailed {
          #[error("task not found for query '{query:?}'")]
          TaskNotFound { query: String }
      }
      ```
  - If the `#[error]` attribute contains fields whose values may be rendered as [hard-to-see string](#hard-to-see-string), then those fields must be wrapped in single quotes:
    - `name` can be rendered as hard-to-see string, so it must be wrapped in single quotes:
      - Good: `#[error("user '{name}' not found")]`
      - Bad: `#[error("user {name} not found")]`
    - `len` can't be rendered as hard-to-see string, so it must not be wrapped in single quotes:
      - Good: `#[error("failed to parse {len} responses", len = responses.len())]`
      - Bad: `#[error("failed to parse '{len}' responses", len = responses.len())]`
  - If the error enum variant has a field whose type is `std::process::Command` or `tokio::process::Command`, it must be rendered in the error message in backticks via `render_command` function from `errgonomic` crate (requires `process` feature)
- If the error enum variant has a `source` field, then this field must be the first field
- If each field of each variant of the error enum implements `Copy`, then the error enum must implement `Copy` too
- Every error enum variant field must have an owned type (not a reference)
- Every error enum variant field must not have a `#[from]` attribute
- Every variable that contains secret data (the one which must not be displayed or logged, e.g. password, API key, personally identifying information) must have a type that doesn't output the underlying data in the `Debug` and `Display` impls (e.g. `secrecy::SecretBox`)
- The code that calls a fallible function on each element of a collection should return an `impl Iterator<Item = Result<T, E>>` instead of short-circuiting on the first error
- If Clippy outputs a `result_large_err` warning, then the large fields of the error enum must be wrapped in a `Box`
- If an argument of callee implements `Copy`, the callee should not include it in the list of error enum variant fields (the caller must include it because of the rule to include all relevant owned variables)
- If you see a function that returns a `Result` whose last argument is `()` (e.g. `Result<(), ()>`, `Result<T, ()>`, `Result<u32, ()>`), then you must fix the error handling in this function according to the guidelines and replace `()` with a proper error type

##### Naming

- The name of the error enum must end with `Error` (for example: `ParseConfigError`)
- The name of the error enum variant should end with `Failed` or `NotFound` or `Invalid` (for example: `ReadFileFailed`, `UserNotFound`, `PasswordInvalid`)
- If the error variant name is associated with a child function call, the name of the error variant must be equal to the name of the function converted to CamelCase concatenated with `Failed` (for example: if the parent function calls `read_file`, then it should call it like this: `handle!(read_file(&path), ReadFileFailed, path)`
- The name of the error enum must include the name of the function converted to CamelCase
  - If the function is a freestanding function, the name of the error type must be exactly equal to the name of the function converted to CamelCase concatenated with `Error`
  - If the function is an associated function, the name of the error type must be exactly equal to the name of the type without generics concatenated with the name of the function in CamelCase concatenated with `Error`
  - If the error is specified as an associated type of a foreign trait with multiple functions that return this associated error type, then the name of the error type must be exactly equal to the name of the trait including generics concatenated with the name of the type for which this trait is implemented concatenated with `Error`
- Every `impl TryFrom<A> for B` must use a special form of error handling that matches on multiple variables at once and returns a single error that contains fields for all available variables. For example:
  ```rust
  #[derive(Getters, Clone, Debug)]
  pub struct Human {
      name: String,
      #[getter(copy)]
      age: u32,
  }
  
  #[derive(Getters, Clone, Debug)]
  pub struct Adult {
      name: NonEmptyString,
      #[getter(copy)]
      age: u32,
  }
  
  impl TryFrom<Human> for Adult {
      type Error = TryFromHumanForAdultError;
  
      fn try_from(input: Human) -> Result<Self, Self::Error> {
          use TryFromHumanForAdultError::*;
          let Human {
              name,
              age,
          } = input;
          let name_result = NonEmptyString::try_from(name);
          let is_adult = age > 18;
          match (name_result, is_adult) {
              (Ok(name), true) => Ok(Self {
                  name,
                  age,
              }),
              (name_result, is_adult) => Err(ConversionFailed {
                  name_result,
                  age,
                  is_adult,
              }),
          }
      }
  }
  
  #[derive(Error, Debug)]
  pub enum TryFromHumanForAdultError {
      #[error("failed to convert human to adult")]
      ConversionFailed { name_result: Result<NonEmptyString, TryFromStringForNonEmptyStringError>, age: u32, is_adult: bool },
  }
  ```

#### Definitions

##### Fallible expression

An expression that returns a `Result`.

##### Fallible expression group

A group of [fallible expressions](#fallible-expression) where each output variable does not depend on the output variables of other fallible expressions within the same group.

Aliases: FEG.

##### Data type

A type that holds the actual data.

Examples:

- `bool`
- `String`
- `PathBuf`

##### Non-data type

A type that doesn't hold the actual data.

Examples:

- `RestClient` doesn't point to the actual data, it only allows querying it.
- `DatabaseConnection` doesn't hold the actual data, it only allows querying it.

##### Hard-to-see string

A string that is empty or contains only whitespace characters.

#### errgonomic/src/macros.rs

```rust
/// [`handle!`](crate::handle) is a better alternative to [`map_err`](Result::map_err) because it doesn't capture any variables from the environment if the result is [`Ok`], only when the result is [`Err`].
/// By contrast, a closure passed to `map_err` always captures the variables from environment, regardless of whether the result is [`Ok`] or [`Err`]
/// Use [`handle!`](crate::handle) if you need to pass owned variables to an error variant (which is returned only in case when result is [`Err`])
/// In addition, this macro captures the original error in the `source` variable, and sets it as the `source` key of the error variant
///
/// Note: [`handle!`](crate::handle) assumes that your error variant is a struct variant
#[macro_export]
macro_rules! handle {
    ($result:expr, $variant:ident$(,)? $($arg:ident$(: $value:expr)?),*) => {
        match $result {
            Ok(value) => value,
            Err(source) => return Err($variant {
                source: source.into(),
                $($arg: $crate::_into!($arg$(: $value)?)),*
            }),
        }
    };
}

/// See also: [`handle_opt_take!`](crate::handle_opt_take)
#[macro_export]
macro_rules! handle_opt {
    ($option:expr, $variant:ident$(,)? $($arg:ident$(: $value:expr)?),*) => {
        match $option {
            Some(value) => value,
            None => return Err($variant {
                $($arg: $crate::_into!($arg$(: $value)?)),*
            }),
        }
    };
}

/// This macro is an opposite of [`handle_opt!`](crate::handle_opt) - it returns an error if the option contains a `Some` variant.
///
/// Note that this macro calls [`Option::take`], which will leave a `None` if the option was `Some(value)`.
/// Note that this macro has a mandatory argument `$some_value` (used in `if let Some($some_value) = $option.take()`), which will also be passed to the error enum variant.
#[macro_export]
macro_rules! handle_opt_take {
    ($option:expr, $variant:ident, $some_value:ident$(,)? $($arg:ident$(: $value:expr)?),*) => {
        if let Some($some_value) = $option.take() {
            return Err($variant {
                $some_value: $some_value.into(),
                $($arg: $crate::_into!($arg$(: $value)?)),*
            })
        }
    };
}

/// Returns an error when the condition is true.
///
/// This is useful for guard checks that should fail fast with a specific error variant.
#[macro_export]
macro_rules! handle_bool {
    ($condition:expr, $variant:ident$(,)? $($arg:ident$(: $value:expr)?),*) => {
        if $condition {
            return Err($variant {
                $($arg: $crate::_into!($arg$(: $value)?)),*
            });
        };
    };
}

/// Collects results from an iterator, returning a variant that wraps all errors.
///
/// `$results` must be an `impl Iterator<Item = Result<T, E>>`.
#[macro_export]
macro_rules! handle_iter {
    ($results:expr, $variant:ident$(,)? $($arg:ident$(: $value:expr)?),*) => {
        {
            match $crate::partition_result($results) {
                Ok(oks) => oks,
                Err(errors) => {
                    return Err($variant {
                        source: errors.into(),
                        $($arg: $crate::_into!($arg$(: $value)?)),*
                    });
                }
            }
        }
    };
}

/// Collects results while keeping the corresponding input items, returning `(outputs, items)` on success.
///
/// This macro returns a tuple because the iteration consumes items that may be needed later.
/// If there are no errors, `items.len() == outputs.len()`.
/// If the results iterator terminates early, the returned `items` may be shorter than the original input.
#[macro_export]
macro_rules! handle_iter_of_refs {
    ($results:expr, $items:expr, $variant:ident $(, $arg:ident$(: $value:expr)?)*) => {
        {
            use alloc::vec::Vec;
            let (outputs, items, errors) = core::iter::zip($results, $items).fold(
                (Vec::new(), Vec::new(), Vec::new()),
                |(mut outputs, mut items, mut errors), (result, item)| {
                    match result {
                        Ok(output) => {
                            outputs.push(output);
                            items.push(item);
                        }
                        Err(source) => {
                            errors.push($crate::ItemError {
                                item,
                                source,
                            });
                        }
                    }
                    (outputs, items, errors)
                },
            );
            if errors.is_empty() {
                (outputs, items)
            } else {
                return Err($variant {
                    source: errors.into(),
                    $($arg: $crate::_into!($arg$(: $value)?)),*
                });
            }
        }
    };
}

/// Collects results from any `IntoIterator`, wrapping all errors into one variant.
#[macro_export]
macro_rules! handle_into_iter {
    ($results:expr, $variant:ident $(, $arg:ident$(: $value:expr)?)*) => {
        $crate::handle_iter!($results.into_iter(), $variant $(, $arg$(: $value)?),*)
    };
}

/// [`handle_discard`](crate::handle_discard) should only be used when you want to discard the source error. This is discouraged. Prefer other handle-family macros that preserve the source error.
#[macro_export]
macro_rules! handle_discard {
    ($result:expr, $variant:ident$(,)? $($arg:ident$(: $value:expr)?),*) => {
        match $result {
            Ok(value) => value,
            Err(_) => return Err($variant {
                $($arg: $crate::_into!($arg$(: $value)?)),*
            }),
        }
    };
}

/// [`map_err`](crate::map_err) should be used only when the error variant doesn't capture any owned variables (which is very rare), or exactly at the end of the block (in the position of returned expression).
#[macro_export]
macro_rules! map_err {
    ($result:expr, $variant:ident$(,)? $($arg:ident$(: $value:expr)?),*) => {
        $result.map_err(|source| $variant {
            source: source.into(),
            $($arg: $crate::_into!($arg$(: $value)?)),*
        })
    };
}

/// Converts [`None`] into an error variant without returning early.
///
/// [`map_none`](crate::map_none) should be used only when the error variant doesn't capture any owned variables (which is very rare), or exactly at the end of the block (in the position of returned expression).
#[macro_export]
macro_rules! map_none {
    ($option:expr, $variant:ident$(,)? $($arg:ident$(: $value:expr)?),*) => {
        match $option {
            Some(value) => Ok(value),
            None => Err($variant {
                $($arg: $crate::_into!($arg$(: $value)?)),*
            })
        }
    };
}

/// Internal
#[doc(hidden)]
#[macro_export]
macro_rules! _into {
    ($arg:ident) => {
        $arg.into()
    };
    ($arg:ident: $value:expr) => {
        $value.into()
    };
}

/// Internal
#[doc(hidden)]
#[macro_export]
macro_rules! _index_err {
    ($f:ident) => {
        |(index, item)| $f(item).map_err(|err| (index, err))
    };
}

/// Internal
#[doc(hidden)]
#[macro_export]
macro_rules! _index_err_async {
    ($f:ident) => {
        async |(index, item)| $f(item).await.map_err(|err| (index, err))
    };
}

#[cfg(all(test, feature = "std"))]
mod tests {
    use crate::{ErrVec, ItemError, PathBufDisplay};
    use alloc::boxed::Box;
    use alloc::string::String;
    use alloc::vec::Vec;
    use futures::future::join_all;
    use serde::{Deserialize, Serialize};
    use std::io;
    use std::path::{Path, PathBuf};
    use std::println;
    use std::str::FromStr;
    use std::sync::{Arc, RwLock};
    use thiserror::Error;
    use tokio::fs::read_to_string;
    use tokio::task::JoinSet;

    #[allow(dead_code)]
    struct PrintNameCommand {
        dir: PathBuf,
        format: Format,
    }

    #[allow(dead_code)]
    impl PrintNameCommand {
        async fn run(self) -> Result<(), PrintNameCommandError> {
            use PrintNameCommandError::*;
            let Self {
                dir,
                format,
            } = self;
            let config = handle!(parse_config(&dir, format).await, ParseConfigFailed);
            println!("{}", config.name);
            Ok(())
        }
    }

    /// This function tests the [`crate::handle!`] macro
    #[allow(dead_code)]
    async fn parse_config(dir: &Path, format: Format) -> Result<Config, ParseConfigError> {
        use Format::*;
        use ParseConfigError::*;
        let path_buf = dir.join("config.json");
        let contents = handle!(read_to_string(&path_buf).await, ReadFileFailed, path: path_buf);
        match format {
            Json => {
                let config = handle!(serde_json::de::from_str(&contents), DeserializeFromJson, path: path_buf, contents);
                Ok(config)
            }
            Toml => {
                let config = handle!(toml::de::from_str(&contents), DeserializeFromToml, path: path_buf, contents);
                Ok(config)
            }
        }
    }

    /// This function tests the [`crate::handle_opt!`] and [`crate::map_none!`] macros.
    #[allow(dead_code)]
    fn first_word(lines: &[String]) -> Result<&str, FirstWordError> {
        use FirstWordError::*;
        let line = handle_opt!(lines.first(), LineNotFound);
        map_none!(line.split_whitespace().next(), WordNotFound)
    }

    /// This function tests the [`crate::handle_iter!`] macro
    #[allow(dead_code)]
    fn multiply_evens(numbers: Vec<u32>) -> Result<Vec<u32>, MultiplyEvensError> {
        use MultiplyEvensError::*;
        let results = numbers.into_iter().map(|number| {
            use CheckEvenError::*;
            if number % 2 == 0 {
                match number.checked_mul(10) {
                    Some(product) => Ok(product),
                    None => Err(NumberOverflowed {
                        number,
                    }),
                }
            } else {
                Err(NumberNotEven {
                    number,
                })
            }
        });
        Ok(handle_iter!(results, CheckEvensFailed))
    }

    /// This function tests the [`crate::handle_into_iter!`] macro
    #[allow(dead_code)]
    async fn read_files(paths: Vec<PathBuf>) -> Result<Vec<String>, ReadFilesError> {
        use ReadFilesError::*;
        let results = paths
            .into_iter()
            .map(check_file)
            .collect::<JoinSet<_>>()
            .join_all()
            .await;
        Ok(handle_into_iter!(results, CheckFilesFailed))
    }

    #[allow(dead_code)]
    async fn read_files_ref(paths: Vec<PathBuf>) -> Result<Vec<String>, ReadFilesRefError> {
        use ReadFilesRefError::*;
        let iter = paths.iter().map(check_file_ref);
        let results = join_all(iter).await;
        let items = paths.into_iter().map(PathBufDisplay::from);
        let (outputs, _items) = handle_iter_of_refs!(results.into_iter(), items, CheckFilesRefFailed);
        Ok(outputs)
    }

    // async fn check_file(path: &Path)

    /// This function exists to test error handling in async code
    #[allow(dead_code)]
    async fn process(number: u32) -> Result<u32, ProcessError> {
        Ok(number)
    }

    #[derive(Error, Debug)]
    enum PrintNameCommandError {
        #[error("failed to parse config")]
        ParseConfigFailed { source: ParseConfigError },
    }

    /// Variants don't have the `format` field because every variant already corresponds to a single specific format
    /// Some variants have the `path` field because the `contents` depends on `path`
    /// Some `source` field types are wrapped in `Box` according to suggestion from `result_large_err` lint
    #[derive(Error, Debug)]
    enum ParseConfigError {
        #[error("failed to read the file: {path}")]
        ReadFileFailed { path: PathBuf, source: io::Error },
        #[error("failed to deserialize the file contents from JSON: {path}")]
        DeserializeFromJson { path: PathBuf, contents: String, source: Box<serde_json::error::Error> },
        #[error("failed to deserialize the file contents from TOML: {path}")]
        DeserializeFromToml { path: PathBuf, contents: String, source: Box<toml::de::Error> },
    }

    #[allow(dead_code)]
    #[derive(Error, Debug)]
    enum ProcessError {}

    #[allow(dead_code)]
    #[derive(Copy, Clone, Debug)]
    enum Format {
        Json,
        Toml,
    }

    #[derive(Serialize, Deserialize, Clone, Debug)]
    struct Config {
        name: String,
        timeout: u64,
        parallel: bool,
    }

    #[allow(dead_code)]
    fn parse_even_number(input: &str) -> Result<u32, ParseEvenNumberError> {
        use ParseEvenNumberError::*;
        let number = handle!(input.parse::<u32>(), InputParseFailed);
        handle_bool!(number % 2 != 0, NumberNotEven, number);
        Ok(number)
    }

    #[derive(Error, Debug)]
    enum ParseEvenNumberError {
        #[error("failed to parse input")]
        InputParseFailed { source: <u32 as FromStr>::Err },
        #[error("number is not even: {number}")]
        NumberNotEven { number: u32 },
    }

    #[derive(Error, Debug)]
    enum FirstWordError {
        #[error("line not found")]
        LineNotFound {},
        #[error("word not found")]
        WordNotFound {},
    }

    #[derive(Error, Debug)]
    enum MultiplyEvensError {
        #[error("failed to check {len} numbers", len = source.len())]
        CheckEvensFailed { source: ErrVec<CheckEvenError> },
    }

    #[derive(Error, Debug)]
    enum ReadFilesError {
        #[error("failed to check {len} files", len = source.len())]
        CheckFilesFailed { source: ErrVec<CheckFileError> },
    }

    #[derive(Error, Debug)]
    enum ReadFilesRefError {
        #[error("failed to check {len} files", len = source.len())]
        CheckFilesRefFailed { source: ErrVec<ItemError<PathBufDisplay, CheckFileRefError>> },
    }

    #[derive(Error, Debug)]
    enum CheckEvenError {
        #[error("number is not even: {number}")]
        NumberNotEven { number: u32 },
        #[error("number overflowed: {number}")]
        NumberOverflowed { number: u32 },
    }

    async fn check_file(path: PathBuf) -> Result<String, CheckFileError> {
        use CheckFileError::*;
        let content = handle!(read_to_string(&path).await, ReadToStringFailed, path);
        handle_bool!(content.is_empty(), FileIsEmpty, path);
        Ok(content)
    }

    #[derive(Error, Debug)]
    enum CheckFileError {
        #[error("failed to read the file to string: {path}")]
        ReadToStringFailed { path: PathBuf, source: io::Error },
        #[error("file is empty: {path}")]
        FileIsEmpty { path: PathBuf },
    }

    async fn check_file_ref(path: &PathBuf) -> Result<String, CheckFileRefError> {
        use CheckFileRefError::*;
        let content = handle!(read_to_string(&path).await, ReadToStringFailed);
        handle_bool!(content.is_empty(), FileIsEmpty);
        Ok(content)
    }

    #[derive(Error, Debug)]
    enum CheckFileRefError {
        #[error("failed to read the file to string")]
        ReadToStringFailed { source: io::Error },
        #[error("file is empty")]
        FileIsEmpty,
    }

    #[derive(Clone, Debug)]
    struct State {
        user: User,
    }

    #[derive(Clone, Debug)]
    struct User {
        username: String,
    }

    #[allow(dead_code)]
    #[derive(Clone, Debug)]
    struct Book {
        user_idx: usize,
        name: String,
    }

    #[allow(dead_code)]
    fn get_username(state: Arc<RwLock<State>>) -> Result<String, GetUsernameError> {
        use GetUsernameError::*;
        // `state.read()` returns `LockResult` whose Err variant is `PoisonError<RwLockReadGuard<'_, T>>`, which contains an anonymous lifetime
        // The error enum returned from this function must contain only owned fields, so it can't contain a `source` that has a lifetime
        // Therefore, we have to use handle_discard!, although it is discouraged
        let guard = handle_discard!(state.read(), AcquireReadLockFailed);
        let username = guard.user.username.clone();
        Ok(username)
    }

    #[derive(Error, Debug)]
    pub enum GetUsernameError {
        #[error("failed to acquire read lock")]
        AcquireReadLockFailed,
    }

    #[derive(Clone, Debug)]
    struct Db {
        users: Vec<User>,
        books: Vec<Book>,
    }

    impl Db {
        /// Validates only the foreign keys
        /// Assumes that the collection items have already been validated before they were inserted
        #[allow(dead_code)]
        pub fn validate(&self) -> impl Iterator<Item = DbValidateError> {
            use DbValidateError::*;

            self.books
                .iter()
                .enumerate()
                .filter_map(|(book_idx, book)| {
                    let user_idx = book.user_idx;
                    if self.users.get(user_idx).is_none() {
                        Some(UserNotFound {
                            book_idx,
                            user_idx,
                        })
                    } else {
                        None
                    }
                })
        }
    }

    #[derive(Error, Debug)]
    pub enum DbValidateError {
        #[error("book #{book_idx} has a non-existent user #{user_idx}")]
        UserNotFound { book_idx: usize, user_idx: usize },
    }

    #[allow(dead_code)]
    fn get_answer(prompt: String, get_response: &mut impl FnMut(String) -> Result<WeirdResponse, io::Error>) -> Result<String, GetAnswerError> {
        use GetAnswerError::*;
        // Since the `get_response` external API doesn't return the `prompt` in its error, we have to clone `prompt` before passing it as argument, so that we could pass it to the error enum variant
        // Cloning may be necessary with external APIs that don't return arguments in errors, but it must not be necessary in our code
        let mut response = handle!(get_response(prompt.clone()), GetResponseFailed, prompt);
        handle_opt_take!(response.error, ResponseContainsError, error);
        Ok(response.answer)
    }

    /// OpenAI Responses API returns a response with `error: Option<WeirdResponseError>` field, which is weird, but must still be handled
    #[derive(Debug)]
    pub struct WeirdResponse {
        answer: String,
        error: Option<WeirdResponseError>,
    }

    #[allow(dead_code)]
    #[derive(Error, Debug)]
    pub enum WeirdResponseError {
        #[error("prompt is empty")]
        PromptIsEmpty,
        #[error("context limit reached")]
        ContextLimitReached,
    }

    /// [`GetAnswerError::GetResponseFailed`] `error` attribute doesn't contain a reference to `{prompt}` because the prompt can be very long, so it would make the error message very long, which is undesirable
    #[derive(Error, Debug)]
    pub enum GetAnswerError {
        #[error("failed to get response")]
        GetResponseFailed { source: io::Error, prompt: String },
        #[error("response contains an error")]
        ResponseContainsError { error: WeirdResponseError },
    }
}
```

## Project files

### mise.toml

```toml
min_version = "2026.7.13"

[settings]
idiomatic_version_file_enable_tools = ["rust"]
task.output = "keep-order"

[tools]
node = "24.15.0"
deno = "1.46.1"
fnox = "1.52.0"
fd = "10.4.2"
"github:dioxuslabs/dioxus" = "0.7.10"
"github:ewhauser/shuck" = "0.2.2"
"aqua:nushell/nushell" = "0.116.1"
"cargo:nu-lint" = "1.8.0"
"github:nushell/nufmt" = "0.1.6"
"aqua:rvben/rumdl" = "0.3.0"
"npm:@commitlint/config-conventional" = "19.6.0"
"npm:@commitlint/cli" = "19.6.0"
"npm:@commitlint/types" = "19.5.0"
"npm:skills" = "1.5.24"
"cargo:https://github.com/DenisGorbachev/cargo-insert-docs" = { version = "rev:9bccf15cc367a50d2652b0eaf5da7faf5929c666", crate = "cargo-insert-docs", locked = true }
"cargo:https://github.com/DenisGorbachev/repotasks" = { version = "rev:ae4408f4f1a8f90ee184539e1f599f50e90eb43e", locked = true }
"cargo:cargo-hack" = "0.6.33"
"cargo:cargo-nextest" = "0.9.145"
"cargo:cargo-expand" = "1.0.114"
"cargo:taplo-cli" = "0.10.0"
"cargo:sd" = "1.0.0"
"cargo:cargo-edit" = "0.13.13"

[hooks]
postinstall = { task = "git:install-hooks" }

[env]
SHUCK_CACHE_DIR = "{{config_root}}/.cache"

[tasks."build"]
run = "cargo build --workspace"

[tasks."check"]
depends = ["cargo:validate-config"]
run = [{ tasks = ["lint", "test"] }]

[tasks."check:ci"]
depends = ["cargo:validate-config"]
run = [{ tasks = ["lint", "test:ci"] }]

[tasks."test"]
depends = ["test:code", "test:docs"]

[tasks."lint"]
depends = ["lint:name", "lint:configs", "lint:code", "lint:code:style", "lint:shell", "lint:nu", "lint:docs", "lint:generated", "lint:reports"]

[tasks."lint:name"]
run = [{ task = "fix:name", args = ["--check"] }]

[tasks."lint:configs"]
depends = ["lint:configs:cargo", "lint:configs:fnox"]

[tasks."lint:configs:cargo"]
run = [{ task = "fix:cargo", args = ["--check"] }]

[tasks."lint:configs:fnox"]
run = [{ task = "fix:fnox" }]

[tasks."lint:code"]
run = "cargo hack clippy --locked --workspace --all-targets --each-feature -- -D warnings"

[tasks."lint:code:style"]
run = "cargo fmt --all -- --check"

[tasks."lint:shell"]
# Shuck 0.2.2 scans Git-ignored local files, so exclude them explicitly.
run = '''shuck --config "lint.source-paths = ['$HOME']" check --extend-exclude '*.local.*' .'''

[tasks."lint:docs"]
run = "rumdl check"

[tasks."lint:generated"]
run = [{ task = "md:gen", args = ["AGENTS.ts"] }, { task = "md:gen", args = ["README.ts"] }]

[tasks."test:code"]
depends = ["test:code:regular", "test:code:integration"]

[tasks."test:code:regular"]
run = "fnox --profile test exec --replace -- cargo nextest run --locked --workspace --all-features --no-tests warn --cargo-quiet --show-progress none --no-input-handler --status-level fail --final-status-level flaky --no-fail-fast"

[tasks."test:code:integration"]
# `--test-threads 1` because integration tests must be run sequentially
run = [{ task = "test:code:regular", args = ["--ignore-default-filter", "--test-threads", "1", "integration_tests::"] }]

[tasks."test:docs"]
env = { RUSTDOCFLAGS = "-D warnings" }
run = "cargo test --locked --workspace --doc --all-features --no-fail-fast --quiet"

[tasks."test:ci"]
env = { RUSTDOCFLAGS = "-D warnings" }
run = "fnox --profile test exec --replace -- cargo hack test --locked --workspace --feature-powerset --keep-going --no-fail-fast --quiet -- --skip integration_tests::"

[tasks."pre-commit"]
alias = "pre-merge-commit"
run = [{ task = "git:validate-commit" }]

[tasks."commit-msg"]
run = 'mise run --output interleave commitlint -- --edit "$@"'

[tasks."fix"]
depends = ["cargo:validate-config"]
run = [{ task = "fix:aux" }]

[tasks."fix:aux"]
depends = ["fix:configs", "fix:docs", "fix:agents", "fix:readme"]

[tasks."fix:configs"]
depends = ["fix:cargo", "fix:fnox"]

[tasks."fix:code"]
depends = ["fix:name", "fix:code:style", "fix:shell", "fix:nu"]

[tasks."fix:nu"]
run = [{ task = "nu", args = ["nufmt", "--shebang"] }]

[tasks."fix:shell"]
run = [{ task = "lint:shell", args = ["--fix"] }]

[tasks."fix:code:warnings"]
depends = ["fix:cargo"]
# second pass is needed because "cargo clippy --fix" exits with 0 even if some warnings remain
env = { __CARGO_FIX_YOLO = 'yeah' }
run = [
    "cargo clippy --workspace --all-targets --all-features --fix --allow-dirty --allow-staged",
    { task = "lint:code" },
]

[tasks."fix:code:style"]
# Run after `fix:code:warnings` because both tasks modify the same code files.
depends = ["fix:code:warnings"]
run = "cargo fmt --all"

[tasks."fix:docs"]
depends = ["fix:agents", "fix:readme"]
# use `rumdl check --fix` instead of `rumdl fmt` because `rumdl check --fix` exits with 1 if errors remain (since v0.1.0)
run = [{ task = "lint:docs", args = ["--fix"] }]

[tasks."fix:agents"]
# "fix:agents" depends on "fix:code" because it reads the code files
depends = ["fix:name", "fix:configs", "fix:code"]
run = [{ task = "gen:agents" }]

[tasks."gen:readme"]
run = [{ task = "md:gen", args = ["README.ts", "--fix"] }]

[tasks."gen:agents"]
run = [{ task = "md:gen", args = ["AGENTS.ts", "--fix"] }]

[tasks."commitlint"]
run = "commitlint --extends \"$(mise where npm:@commitlint/config-conventional)/node_modules/@commitlint/config-conventional/lib/index.js\""

[tasks."agent:docs:list"]
run = "[ -d .agents/docs ] && find .agents/docs -type f -print || true"
output = "interleave"
quiet = true
```

### fnox.toml

```toml
#:schema https://fnox.jdx.dev/schema.json

if_missing = "error"
env = "exec"

[profiles.prod]

[profiles.test]

[providers]
keychain = { type = "keychain", service = "crs" }
pass = { type = "password-store", prefix = "crs/" }
age = { type = "age", recipients = [
    "age1pq1knztdh2fs53gwdumkcnhcpd43lmeym4s0y4af23qxsfvhje6ytqpmyvq07sqpppfx7nmhxv66djp0zzfdlededhrep8x4y23s9zyj4nssgcpymsu52ehamqmr6qgyvdpdwqqetm359xmua5fcjf206sy9dc82qq88wlv0v604m24skx4ve2pcx3vce5h2kxzt6yvxnlc4yxfxj3j8qj532xd48d6hkjj46wx42e0dycv60y0u7x2zykkws3xvadcyfw7h42kxudn8cjhh09ptpqdj9h9hdrzp8pxz5zghan2vqqp08ra5grhtypz3rnun8n2xn73ezzggj2wy6kplmyzftdrkxh6jufmfepsn8je0w0szw69g9ccf3d3a2daq06qva0vqmrwrwy3zxqm2w2mdp3rc6xuwv2hs2ndz7mtr6dx7w25prhyzgdmcdqsa9gg5m9nt754wk8z47n2pphxct8l045k5t9vksey0zq8pfzm39qn72m3cwn6d4g4sl9q5h5vu3sc56e75gyxqw7yf535cpry5aqvs5vwt0gztg25n9ezr082uvetda40phvr0vl5taxu22j62kkw7kfxvvxxfw0ggxnu4sfwj5ujqzycn8k9q5q68mjvkvptn2ruhs79rxwr2mavph3pr9kjwjjc8d7zc0dhshx8stpkdz96k3qrg7e2dlrvxg99gwlhjg6262hkvvxf2et3mvtxx8xr0ygh66lq2tqx5xge8k0fzdtjd8pc25tny3272e7rq3z6jv9gytjy4089c6tynus65flxd4cfxu6xzapcjhy9k6r93x2yzj4uzn66x5r734y4ssu2nqzhquuaqhcju90spjx0xejvch4v89hsyncymdmu6aj8xgm2s9fjnxs28qw4wxj73vgyu4tsrx2n923ez7v5dn9j6494hu72eflnejhq8fdkxxagnw9425f5p9ws3lw24za8dq06aw36s4mpwhlh5mhe03qwgnxnhgqrj25gjcsp0xx2g2msyx3wce7ggtg3pmat52fucl8kxdr0szm3ruvxz9r5v5wd5q3j89axft9c56dncchzhhmfcszdjzr528xqejyy77nn3gxzdrz0dfe7tgwykqae677y367htf7rzx5xdvezm63k2nec8lq7s8lqy995hcq30r43h3z9rhylvmz7q0pa6l93x0mu8nxvgj73jhkq6alqe6g05lqvvp3kh9l82teknz0kxuagde2vpu3tjrjks0szd0yzkyr8vn9835xu9gpn8xwph9msn2dg2z7qdrf53rlhjvzefvd5tv2gsu3sj8ckeeqek4056afrl3d3qqg5w38ghy7jk73q0sqwqs4fxrrgn4f4xzg52mw9sgjuzcp7a3fguyfcgt5u2a55w73jccx9pgj9j43xtd8kse69r22mfwuxhaynvw7y4zm2xtv3hx4un67zgkec7gvyvm29kxh4gv7hd3pywwg4fl26haxy4pepfwdhrvdkfvtxc9fhed05fglv2vdwe3st0lp93mn2hut8vh7tvyv7uexxl7t6d6uvk558hnes03mqw5dxlp6c27d2z6kr3f97fyf5kv798xnplrmjzmv8c7dz4q2tq2rdzdmyr0mv8f8pydesmytl0jflmzuq7gr9k7p5y5c7w5yhsxnemkjced7tqpj2q5cgvqyllweacese8cc6f3wwcaww79sjxqn6ef3ra4e8zq2zch9r4j657q5jcnvvretucl8vwhfazjwr7993jgwv4tp5q8q0k05z3xs2zw374vmv26pmt74kdwpkrghavxazwwtyshje0h0pyrf3zwckssl94x7zkt4a32gppxntt2llffza6k76jyqsxe4z9zgeduxu0zzwygtx3ua5ef8y636e402kvr88tgsckc9a6kvudx5ae8k2mqpuqshfkapv",
    "age1pq1u6n9q7f380jze0lxm9yuac72jhjz2ta28f3fhs6xkss4spmtcwarnuhrycl9pqy6xp6y823e0nqrep9492cy4vjkdy5nme7gztwrtvggt3vly0s9cjznl6qt4s96mqtnqlshwprzw2syq3wrzudhdqlfrju62cd5qlystu95wan9tvjned7nfttft2shp6xzt4dyny79y7k9vnn5sfu8ty3ndzd97t6488nsrxgdlpm3veza76fxv86syctagck2av8t3y9y0nafzvj2v92p2smzxd4p25wx9862wrlhntuuqs2w4jkg59mkddfp85fq9gqeqv74yjdsyze65zanyma9f6cmjuvs8jzuwvsf7zxv8hmkwh7fsjwwjusmzk4rnwc6pwwjtqfjztegzadhcny6zrsqv7zk3k5hkglsqc7kj2qsajk90wh236p3j9gqcdf8rvqys7kvrep5pymtjh7y02glnf2hnwyyfhdyvxzkq8gq49ltw0qjmfzrm2ehzhm0jnef2sq9fxaq6h6f3a2rf3tx8grltvdeu4p7aayj7w5y5lkxx5d95yfpzuc8pt5nlhuxkv6zj6r5kdhsqk4g0a93jc3rkzqedjrjye67ed63qf2p3xlep2fk98xsw40ww9xv3neknq9hhpfex3pagg4p83trac9gcgq3sh3vn9sdwu2ahcmg5lu4s00xv6j3swznzhxeqztdj37t5ez9gsansn2rj2jr2xmz4tpxhrn3ydjphz6cgj9lv9p0s8mzztachlpeztkfayw55amfrkervferw7rq5g0ta99qmyeh4qw96u03sav3pnxf2a4swu2tf74tz4ds9d000rpdc9mdkxqw2mgea2lvhetxw4d7k2u5e5qdnmqqlpf6putjnpav2v0c6650ruv6zmljndjqn23gxjxu2nze7w63quqvx64cqwt8edptkfac5d53eajtyt2tq35y3svmm2d9dkfg84kh22x8sqrjx7zh9vgl8fzjdfrrnjym8ytepqk6tgcz7tuf9u0uhsrpfx4qc23lv5xzj9yzwzavfgwad8jupjlmu4j748yf3qzk0u3eknejz2edkynfdlutcktmyxyrz2evrgm65wwddxfc5wt4tgyw5st9ux5wt397g7e67sg5ztlsj8yzvp5054d3xhj3t0t854gsp3r9vyut3fxrcmk26je4wpgxxr73uvcj6fmehz59n3t6quchcf9lpffdrdr9vht2x3652qjncvxnqfadscep6ppkj0lgnyuqf593dj50csaeu3x2xvrhh9z7pdt7umysc365qc35yfsyp4r5f9fzngsnj2vxydptfpuy8gg5qa4a3tzjkmp79zcgtsfmfqkzy0qqy2tnfat6pdzcuumts2ghvzw52kpftxvn825he73p52rvs000vvpflk4l24gq764felg9fpjfc7wh3j4wzdfhlxx2xuf70vs63v6q0gnvxmdctyc3n3l0zxth76t2fdd2pnkzyumh5333t9lkumxwxcres82j3l2kyldqwse7rd2d5nxzz2v92745h3fjr06zxkrmwwuvdgdyfl83yxf0828u5flmndp7kge3ktgesjs9zgcnlx4elxm5rya3jt2cv0razjmt663hxeuad8fh5mapdnjlp24chdl0tc3kcdg4h082v8xpwrgl23rvhd7p8fntuy4v5tfx4gvnf2u0wgzz2ns25pjfck9yyrz3u435a6n924n8j7g2fx0h2n3cgp0j65cqh8p97wvzs463h2jjkdu77e7z8ywvu4932tuhxclq5vqw0da3w6nm8zm3r08cw84jvx50t6csaj8qduggf66cawynck40vkd5d2kpnlsgszapsydvu9twnytehlazef3lsyhw79jlyx5lddpmtjh3cdrcnd0gjmenyr0gz236pq4lnaz0"
] }

[profiles.test.secrets]
OPENAI_API_KEY= { provider = "age", value = "YWdlLWVuY3J5cHRpb24ub3JnL3YxCi0+IFgyNTUxOSBDK0R5K050QUhoMm5FakFqTDRJb2xhcG9TUHdubitObXFONXQvOUE4Y1cwCmMrelh2cUthSkY2bitpYkxpd2RoNDFDeFY1cyszblNKTjRlRzdSeFV6YWcKLT4gWDI1NTE5IEFFUjA2czBVR0VmblIzdWt6Y1BYakFJWi9KWUxFd3VzUzk1d1U4YzdvUkUKZWpJNUtlZXJzcVZUckJvT3ZRUVFZNGpyQzBnU1VyWktrZU8wbk1tWVlDcwotPiBYMjU1MTkgN2Z2WkxjeHN5LzFDV0tvdkc5VW1nV3NsODZvNTBRWHFyMmdsTkRiZ0RYdwpoVDlNVWxJUkVwS2o3bWVNSkg0ZjJsbGFsUThHZUxjbkdSL1BoeGZOUlRRCi0+IFRvNSctZ3JlYXNlIHNvIiBgTSghIjZjdAppU2RUN0NaSUNpR3ZEU3Z3QjIyNUp1VnRWNmw5Y0RiZDA3WXBteUdhTzdod3FRNEZCWWtjT29wbGtST21KYVZwCmlNUlQyelVKc3NqODFvUHdibHVXa0o2d3I0eE5tUTNwRFY1aGRJamo3eUtMdjhpeXJzeWFHUQotLS0gNEdCYnlsSUUxSkVKaUpzZGR4M09KbjdDUnQ1QVVUVHYvYUJ1eUpMV2d0WQoqsl1o0Z5KsQ8SeSoPXMvfmYz/B47AQZeIaYJFn9fhmTbJzo1JL6xccRTRODgiYHexJhIsutK93HijWxtkjMzkzWB4SzIcRbWrQqg2wyTAk5fhU0KkXjzukDKRY16+xo/jd4gZBo8YWKImPiqVkQvQa+7AHZ0/uZf+2UMQx1ppnfd6bD/OoFwDINfA0bLIdKU+sAwYiw1SORl54IZehYSE0XIdoW3tLlyWMqFRDO5FOqHBAAWVJkknVUJMoMy86kcLJdYG", env = "exec" }

[profiles.prod.secrets]
OPENAI_API_KEY= { provider = "keychain", value = "PROD_OPENAI_API_KEY" }
```

### Cargo.toml

```toml
[workspace]
resolver = "3"
members = ["packages/*"]
# "crs-cli-spec" must be a workspace member because mise tasks run only on the top-level workspace

[workspace.package]
version = "0.1.0"
edition = "2024"
rust-version = "1.95.0"
repository = "https://github.com/DenisGorbachev/crs"
keywords = []
categories = []
exclude = [
    ".*",
    "*.local.*",
    "doc/dev",
    "specs",
    "AGENTS.ts",
    "CargoMetadata.ts",
    "README.ts",
    "AGENTS*.md",
    "deno.lock",
    "deno.json",
    "clippy.toml",
    "commitlint.config.mjs",
    "fnox.toml",
    "mise.toml",
    "nu-lint.toml",
    "nufmt.nuon",
    "rumdl.toml",
    "shuck.toml",
    "rustfmt.toml",
    "rust-toolchain.toml",
    "release-plz.toml",
    "skills-lock.json",
    ".yolobox"
]

[workspace.metadata.details]
name = "crs"
title = "Code review system"
readme = { generate = false }

[workspace.lints.rust]
redundant_imports = "deny"
unused_import_braces = "deny"
# unused_qualifications must not be "deny" because our code style has multiple `use Foo::*;`, and some macros (derive_more::Display, strum::Display, strum::EnumString) produce code with full qualifications
# unused_qualifications = "deny"

[workspace.lints.clippy]
# Rust 1.100 reports redundant fields inside derive macros: https://github.com/rust-lang/rust-clippy/issues/17525.
redundant_field_names = "allow"
absolute_paths = "deny"
arithmetic_side_effects = "deny"

[workspace.dependencies]
# codex-tui requires base64 >= 0.22.1.
base64 = "0.22.0"
eventsource-stream = "0.2.0"
openai_dive = { git = "https://github.com/DenisGorbachev/openai-dive", branch = "private", default-features = false, features = ["reqwest", "rustls-tls"] }
secrecy = "0.10.0"
dioxus-primitives = { git = "https://github.com/DioxusLabs/components", rev = "9a758255ea26e2b20c8cecf4c1c946feb9e71da7" }
derive_more = { version = "2.1.0", features = ["deref", "deref_mut"] }
dioxus = { version = "0.7.0", default-features = false, features = ["fullstack", "macro", "html", "hooks", "signals", "logger", "cli-config"] }
axum = "0.8.0"
time = { version = "0.3.0", features = ["serde", "formatting", "parsing"] }
toml = "0.9.0"
tracing = "0.1.0"
url = { version = "2.5.0", features = ["serde"] }
clap = { version = "4.5.11", features = ["derive", "env"] }
errgonomic = { git = "https://github.com/DenisGorbachev/errgonomic" }
strum = { version = "0.28.0", features = ["derive"] }
thiserror = "2.0.21"
tokio = { version = "1.39.2", features = ["macros", "fs", "net", "rt", "rt-multi-thread"] }
futures = { version = "0.3.34" }
git2 = "0.21.0"
timestamp-please = { git = "https://github.com/DenisGorbachev/timestamp-please", features = ["serde", "time"] }
fjall = { version = "3.1.10" }
rkyv = { version = "0.8.16", features = ["unaligned"] }
pulldown-cmark = "0.13.0"
# codex-shell-command requires tree-sitter >= 0.25.10.
tree-sitter = "0.25.0"
tree-sitter-javascript = "0.25.0"
tree-sitter-python = "0.25.0"
tree-sitter-rust = "0.24.0"
uuid = "1.26.0"
codex-protocol = { git = "https://github.com/openai/codex", tag = "rust-v0.169.0", version = "0.169.0" }
# serde_json requires serde >= 1.0.220; retain the compatible lockfile version instead of pinning 1.0.0.
serde = "1.0.0"
serde_json = "1.0.0"
codex-app-server-client = { git = "https://github.com/openai/codex", tag = "rust-v0.169.0", version = "0.169.0" }
codex-utils-absolute-path = { git = "https://github.com/openai/codex", tag = "rust-v0.169.0", version = "0.169.0" }
codex-utils-home-dir = { git = "https://github.com/openai/codex", tag = "rust-v0.169.0", version = "0.169.0" }
codex-tui = { git = "https://github.com/openai/codex", tag = "rust-v0.169.0", version = "0.169.0" }
codex-app-server-protocol = { git = "https://github.com/openai/codex", tag = "rust-v0.169.0", version = "0.169.0" }
interval-zoo = { git = "https://github.com/DenisGorbachev/interval-zoo" }

[patch.crates-io]
# Codex's V8 patch is not required by CRS.
# `codex-tui` requires the buffered-input APIs from the Codex workspace's crossterm fork.
crossterm = { git = "https://github.com/openai-oss-forks/crossterm", rev = "ed1cdab335221515706178d68495bba2aed1924f" }
# Keep Codex's SQLx driver and core on the same source for libsqlite3-sys 0.39 support.
sqlx-core = { git = "https://github.com/transact-rs/sqlx", rev = "10462fa4414c6c7f1ed1d39bb31678e3b726878c" }
sqlx-sqlite = { git = "https://github.com/transact-rs/sqlx", rev = "10462fa4414c6c7f1ed1d39bb31678e3b726878c" }
# `codex-thread-store` relies on the fork-only proxy support used by the Codex workspace.
tokio-tungstenite = { git = "https://github.com/openai-oss-forks/tokio-tungstenite", rev = "7447c427513cfe685f236e1ac0513c4ea3dd9c0b" }
tungstenite = { git = "https://github.com/openai-oss-forks/tungstenite-rs", rev = "bc589d684755a8c02da0fc7e58d0861cbfc306f1" }

[patch."ssh://git@github.com/openai-oss-forks/tungstenite-rs.git"]
tungstenite = { git = "https://github.com/openai-oss-forks/tungstenite-rs", rev = "bc589d684755a8c02da0fc7e58d0861cbfc306f1" }
```

### packages/crs-cli-spec/Cargo.toml

```toml
[package]
name = "crs-cli-spec"
version.workspace = true
edition.workspace = true
rust-version.workspace = true
repository.workspace = true
keywords.workspace = true
categories.workspace = true
exclude.workspace = true

[dependencies]
strum.workspace = true

[lints]
workspace = true
```

### packages/crs-cli/Cargo.toml

```toml
[package]
name = "crs-cli"
version.workspace = true
edition.workspace = true
rust-version.workspace = true
repository.workspace = true
keywords.workspace = true
categories.workspace = true
exclude.workspace = true

[lints]
workspace = true

[[bin]]
name = "crs"
path = "src/main.rs"

[dependencies]
clap.workspace = true
errgonomic.workspace = true
thiserror.workspace = true
tokio.workspace = true
futures.workspace = true
git2.workspace = true
timestamp-please.workspace = true
fjall.workspace = true
rkyv.workspace = true
pulldown-cmark.workspace = true
uuid = { workspace = true, features = ["v4"] }
codex-protocol.workspace = true
serde_json.workspace = true
codex-app-server-protocol.workspace = true
interval-zoo.workspace = true
serde.workspace = true
codex-app-server-client.workspace = true
codex-tui.workspace = true
```

### packages/crs-web-spec/Cargo.toml

```toml
[package]
name = "crs-web-spec"
version.workspace = true
edition.workspace = true
rust-version.workspace = true
repository.workspace = true
keywords.workspace = true
categories.workspace = true
exclude.workspace = true

[lints]
workspace = true
```

### packages/crs-web/Cargo.toml

```toml
[package]
name = "crs-web"
version.workspace = true
edition.workspace = true
rust-version.workspace = true
repository.workspace = true
keywords.workspace = true
categories.workspace = true
exclude.workspace = true

[lints]
workspace = true

[dependencies]
axum.workspace = true
base64.workspace = true
clap.workspace = true
codex-app-server-client.workspace = true
codex-app-server-protocol.workspace = true
codex-utils-absolute-path.workspace = true
codex-utils-home-dir.workspace = true
derive_more.workspace = true
dioxus = { workspace = true, features = ["router", "document", "ssr", "server"] }
dioxus-primitives.workspace = true
errgonomic.workspace = true
eventsource-stream.workspace = true
fjall.workspace = true
futures.workspace = true
openai_dive.workspace = true
pulldown-cmark.workspace = true
secrecy.workspace = true
serde = { workspace = true, features = ["derive"] }
serde_json.workspace = true
thiserror.workspace = true
time.workspace = true
tokio = { workspace = true, features = ["signal", "sync", "time"] }
toml.workspace = true
tracing.workspace = true
tree-sitter.workspace = true
tree-sitter-javascript.workspace = true
tree-sitter-python.workspace = true
tree-sitter-rust.workspace = true
url.workspace = true
uuid = { workspace = true, features = ["v4"] }
```

### packages/crs-cli-spec/src/lib.rs

```rust
mod facts;

pub use facts::*;
mod types;
pub use types::*;
```

### packages/crs-cli/src/lib.rs

```rust
#![allow(async_fn_in_trait)]

mod command;

pub use command::*;

mod traits;

pub use traits::*;
mod types;
pub use types::*;
mod functions;
pub use functions::*;
mod constants;
pub use constants::*;
```

### packages/crs-cli/src/main.rs

```rust
use clap::Parser;
use crs_cli::Command;
use errgonomic::exit_result;
use std::process::ExitCode;

#[tokio::main]
async fn main() -> ExitCode {
    let args = Command::parse();
    let result = args.run().await;
    exit_result(result)
}

#[test]
fn verify_cli() {
    use clap::CommandFactory;
    Command::command().debug_assert();
}
```

### packages/crs-web-spec/src/lib.rs

```rust

```

### packages/crs-web/src/lib.rs

```rust
mod app;
pub use app::*;
mod message_form;
pub use message_form::*;
mod new_thread_page;
pub use new_thread_page::*;
mod message_submission;
pub use message_submission::*;
mod codex_app_server;
pub use codex_app_server::*;
mod codex_connection;
pub use codex_connection::*;
mod codex_sync;
pub use codex_sync::*;
mod command;
pub use command::*;
mod config;
pub use config::*;
mod config_path;
pub use config_path::*;
mod functions;
pub use functions::*;
mod server;
pub use server::*;
mod shared_server;
pub use shared_server::*;
mod thread_history;
pub use thread_history::*;
mod thread_page;
pub use thread_page::*;
mod route;
pub use route::*;
mod file_links;
pub use file_links::*;
mod open_file;
pub use open_file::*;
mod url_segment;
pub use url_segment::*;
mod server_page;
pub use server_page::*;
mod thread_record;
pub use thread_record::*;
mod thread_store;
pub use thread_store::*;
mod thread_summary;
pub use thread_summary::*;
mod thread_updates;
pub use thread_updates::*;
mod thread_events;
pub use thread_events::*;
mod thread_controls;
pub use thread_controls::*;
mod thread_header;
pub use thread_header::*;
mod components;
pub use components::*;
mod queued_message;
pub use queued_message::*;
mod queue_snapshot;
pub use queue_snapshot::*;
mod message_action;
pub use message_action::*;
mod queue_panel;
pub use queue_panel::*;
mod pending_steer;
pub use pending_steer::*;
mod constants;
pub use constants::*;
mod transcribe_params;
pub use transcribe_params::*;
mod transcript;
pub use transcript::*;
mod transcript_event;
pub use transcript_event::*;
mod voice_controls;
pub use voice_controls::*;
```

### packages/crs-web/src/main.rs

```rust
use clap::Parser;
use crs_web::Command;
use dioxus::logger::initialize_default;
use errgonomic::exit_result;
use std::process::ExitCode;

#[tokio::main]
async fn main() -> ExitCode {
    initialize_default();
    exit_result(Command::parse().run().await)
}
```
