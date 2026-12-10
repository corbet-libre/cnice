# cnice

**Formulaic correspondence phrases: salutations and valedictions for every covered locale.**

[![crates.io](https://img.shields.io/crates/v/cnice.svg)](https://crates.io/crates/cnice) [![npm](https://img.shields.io/npm/v/@corbet-labs/cnice.svg)](https://www.npmjs.com/package/@corbet-labs/cnice) [![PyPI](https://img.shields.io/pypi/v/cnice.svg)](https://pypi.org/project/cnice/) [![Rust API](https://docs.rs/cnice/badge.svg)](https://docs.rs/cnice)

`cnice` is a facade over two deterministic correspondence libraries:
salutations (`cnice.greet`, previously the German-only `cgreet` repo) and
locale-specific valedictions (`cnice.farewell`, previously `cfarewell`).
One matcher renders every language from table rows — a new language is a
new row, never new code. Same input always yields the same output:
no models, no I/O.

```js
import { farewell, greet } from '@corbet-labs/cnice';

greet.salutation('de-ch', 'Frau Dr. Müller');
// Sehr geehrte Frau Dr. Müller
greet.salutation('fr', 'Madame Dupont');
// Madame Dupont,
farewell.closing('de-ch');
// Freundliche Grüsse
```

## Install

Version 0.1.3 is published to registries.

| Environment | Command |
| --- | --- |
| Rust / Cargo | `cargo add cnice` |
| Python / pip | `python -m pip install cnice` |
| Python / uv | `uv add cnice` |
| Node.js / npm | `npm install @corbet-labs/cnice` |
| pnpm | `pnpm add @corbet-labs/cnice` |
| Yarn | `yarn add @corbet-labs/cnice` |
| Bun | `bun add @corbet-labs/cnice` |
| Deno | `deno add npm:@corbet-labs/cnice` |
| Typst | `#import "@preview/cnice:0.1.3": *` |

The JavaScript distribution includes compiled ESM, CommonJS,
TypeScript declarations, and a standalone browser module. Node.js 20+ is
supported; no TypeScript loader is required.

```js
// CommonJS
const { greet, farewell } = require('@corbet-labs/cnice');
```

```html
<script type="module">
  import { greet } from 'https://cdn.jsdelivr.net/npm/@corbet-labs/cnice@0.1.3/dist/browser.js';
  console.log(greet.salutation('de-ch', 'Frau Dr. Müller'));
</script>
```

See the [installation guide](https://git.corbet.ch/corbet-libre/cnice/src/branch/main/docs/installation.md)
for CLI commands and other distribution options.
JSR installation is documented there too.

## Rust

```rust
use cnice::{farewell, greet};

assert_eq!(greet::salutation("de-ch", "Frau Dr. Müller"), "Sehr geehrte Frau Dr. Müller");
assert_eq!(greet::salutation("fr", "Madame Dupont"), "Madame Dupont,");
assert_eq!(farewell::closing("de-ch", None), "Freundliche Grüsse");
```

### Typst in Rust hosts

The crate also ships the Typst package. Applications that embed the Typst
compiler can register it from `cnice::typst` instead of downloading or
vendoring a copy, so Rust and Typst always come from the same release.
`FILES` holds package-relative paths (`typst.toml`, `typst/lib.typ`, and the `tables/` the Typst sources read)
with their bytes; `spec()` is the import specification.

```rust
use cnice::typst::{FILES, NAME, NAMESPACE, VERSION, spec};

assert_eq!((NAMESPACE, NAME), ("preview", "cnice"));
assert_eq!(spec(), format!("@preview/cnice:{VERSION}"));
for (path, bytes) in FILES {
    // Serve `bytes` for `path` inside the package `spec()` in your Typst world.
    let _ = (path, bytes.len());
}
```

Documents then import the package as usual, for example
`#import "@preview/cnice:0.1.3": greet, farewell`.

## Python

```python
from cnice import farewell, greet

assert greet.salutation("de-ch", "Frau Dr. Müller") == 'Sehr geehrte Frau Dr. Müller'
assert greet.salutation("fr", "Madame Dupont") == 'Madame Dupont,'
assert farewell.closing("de-ch") == 'Freundliche Grüsse'
```

The Python CLI accepts bare and namespaced function names and writes JSON
to stdout:

```sh
cnice greet.salutation '["de-ch", "Frau Dr. Müller"]'
cnice closing '["de-ch"]'
python -m cnice --help
```

## API

| Function | Purpose |
| --- | --- |
| `greet.salutation` | Complete salutation for any covered locale |
| `greet.salutationHonorific`, `greet.salutationTitles`, `greet.salutationSurname` | Parse explicitly supplied recipient details (locale-keyed) |
| `greet.isSupported` / `greet.is_supported` / `greet.is-supported` | Whether a locale has a salutation row |
| `greet.recipientSalutationWarning`, `greet.honorificWarning` | Report incomplete input |
| `farewell.closing(locale, override?)` | Resolve a valediction; even an empty override wins |
| `farewell.availableLocales()` / `farewell.available_locales()` / `farewell.available-locales()` | List the canonical locale codes |

Covered salutation locales: `de`, `de-ch`, `de-at`, `de-li`, `fr`, `fr-ch`,
`it`, `it-ch`, `rm`, `en`, `en-gb`, `en-us`. Comma behavior, title precedence and formal
fallbacks are row data, identical on every port. A recognized Professor
title takes precedence over Dr. Missing honorifics or surnames produce the
formal fallback. The library does not infer a person’s gender from their
name. Valediction lookups are case-insensitive and resolve the exact
locale, then its base language, then English; an explicit override always
wins.

## Correspondence family

| Library | Responsibility |
| --- | --- |
| [cletter](https://git.corbet.ch/corbet-libre/cletter) | Compose the correspondence helpers |
| [cnice](https://git.corbet.ch/corbet-libre/cnice) | Formulaic salutations and valedictions for every covered locale (`cnice.greet` + `cnice.farewell`) |
| [cgreet](https://git.corbet.ch/corbet-libre/cgreet) | German salutations and titles. Superseded by cnice; new development continues as `cnice.greet` |
| [cfarewell](https://git.corbet.ch/corbet-libre/cfarewell) | Locale-specific closings. Superseded by cnice; new development continues as `cnice.farewell` |
| [cdate](https://git.corbet.ch/corbet-libre/cdate) | Calendar-date formatting |
| [cink](https://git.corbet.ch/corbet-libre/cink) | Handwritten signature images |
| [cgrade](https://git.corbet.ch/corbet-libre/cgrade) | School grades and the Bavarian formula |
| [cnumber](https://git.corbet.ch/corbet-libre/cnumber) | Number and money formatting |
| [cbcp](https://git.corbet.ch/corbet-libre/cbcp) | BCP 47 locale IDs and vendor code mapping |

## Development

Behavior is defined by [the locale tables](https://git.corbet.ch/corbet-libre/cnice/src/branch/main/tables)
and [shared conformance vectors](https://git.corbet.ch/corbet-libre/cnice/src/branch/main/tests/vectors).
Rust, JavaScript, Python, and Typst run the same 189 vectors. Selected CI checks exercise
installed JavaScript tarballs, Python wheels and command-line entrypoints, and
Typst packages. Release validation records the actual runtime and platform;
Linux results do not establish native Windows or macOS coverage.
All crates forbid unsafe code in their own source.

See [the release guide](https://git.corbet.ch/corbet-libre/cnice/src/branch/main/docs/releasing.md)
for generation, verification, and publication commands.

## License

Copyright 2026 Julian Y. Richard Corbet. The 0.1.3 release line is licensed
under [LGPL-3.0-only](https://git.corbet.ch/corbet-libre/cnice/src/branch/main/LICENSES/LGPL-3.0-only.txt)
[WITH LGPL-3.0-linking-exception](https://git.corbet.ch/corbet-libre/cnice/src/branch/main/LICENSES/LGPL-3.0-linking-exception.txt),
with the incorporated [GPL version 3](https://git.corbet.ch/corbet-libre/cnice/src/branch/main/LICENSES/GPL-3.0-only.txt).
Combined works may link statically or dynamically without relinking duties;
library modifications stay LGPL. Applications can use a different license
subject to the LGPL's conditions.
The `cgreet` and `cfarewell` repositories keep their own release grants
untouched; this facade does not relicense them.

See the [licensing notes](https://git.corbet.ch/corbet-libre/cnice/src/branch/main/LICENSE.md) for distribution conditions and retained notices.
Contributions are accepted under the [Contributor License Agreement](CLA.md).
