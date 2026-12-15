<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LNSD/typecast/main/docs/assets/banner-dark.svg" />
  <img src="https://raw.githubusercontent.com/LNSD/typecast/main/docs/assets/banner-light.svg" alt="typecast" width="360" />
</picture>

# typecast

[Read the Docs](https://github.com/LNSD/typecast/tree/main/docs) · [Report Bug](https://github.com/LNSD/typecast/issues/new?labels=bug) · [Request Feature](https://github.com/LNSD/typecast/issues/new?labels=enhancement)

[![CI](https://img.shields.io/github/actions/workflow/status/LNSD/typecast/ci.yml?branch=main&label=CI)](https://github.com/LNSD/typecast/actions/workflows/ci.yml)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/LNSD/typecast/blob/main/LICENSE-APACHE)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/LNSD/typecast/blob/main/LICENSE-MIT)
[![crates.io](https://img.shields.io/crates/v/typecast)](https://crates.io/crates/typecast)

</div>

Seamless type casting and transformation between data structures, for Rust.

An application keeps one shape of its data for its own logic and other shapes for its edges: a request body,
a database row, a message on a queue. Those other shapes are data transfer objects (DTOs), and each one comes
with code that converts it to and from the domain type. Written by hand, a DTO and its conversions repeat the
domain type field by field, and drift from it the first time a field is added.

Typecast generates both with macros: the DTO types, and the conversions between them and the domain type, are
produced at compile time from one declaration, so a mapping is written in one place.

> [!NOTE]
> Typecast is at the design stage: the macros and their syntax are not settled, and the crate exports nothing
> yet. The requirements and the decisions it is built to are recorded in [`docs/arch/`](docs/arch/) as they
> are made.

## Documentation

The documentation in [`docs/`](docs/) is written for the people and the agents who work on typecast:

| Directory | Holds |
|---|---|
| [`docs/arch/`](docs/arch/) | Product requirements (PRDs) and architecture decision records (ADRs), written before and while a feature is built |
| [`docs/feat/`](docs/feat/) | What each shipped feature does |
| [`docs/code/`](docs/code/) | The code rules a change is held to |
| [`docs/__meta__/`](docs/__meta__/) | The format each of those documents follows, checked by [lorecraft](https://github.com/LNSD/lorecraft) |

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. Pull requests opened by autonomous
agents are closed without review.

## License

<sup>
Licensed under either of <a href="LICENSE-APACHE">Apache License, Version 2.0</a>
or <a href="LICENSE-MIT">MIT License</a>, at your option.
</sup>

<br>

<sub>
Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in this project, as defined in the Apache-2.0 license, shall be
dual-licensed as above, without any additional terms or conditions.
</sub>
