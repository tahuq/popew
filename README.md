# popew

popew validates locale identifiers for unit scan and reports problems in a stable, sortable format.

Unit scan checks for locale identifiers (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about unit scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/popew/releases) and [wiki](https://github.com/tahuq/popew/wiki)

## The problem

Edge cases drive this project. Example one: plural rules vary: some languages have six plural forms. Example two: BCP 47 tags use hyphens while POSIX locales use underscores.

## Quick start

```sh
python -m popew sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Fallback chains decide what a user sees when a translation is missing.
- Script subtags like zh-Hant matter more than region for Chinese.
- Sorting order depends on locale, not on code point order.
- Number formatting swaps comma and period between locales.

## Setup

```sh
pip install git+https://github.com/tahuq/popew
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N locales |
| `--json` | emit a JSON array of findings |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

Plural rules vary: some languages have six plural forms. BCP 47 tags use hyphens while POSIX locales use underscores. Fallback chains decide what a user sees when a translation is missing. Script subtags like zh-Hant matter more than region for Chinese. Sorting order depends on locale, not on code point order. Number formatting swaps comma and period between locales.

## Example run

```
[FIXABLE] popew locale=1 plural rules vary: some languages have six plural forms
[FIXABLE] popew locale=2 BCP 47 tags use hyphens while POSIX locales use underscores
[WARN] popew locale=3 fallback chains decide what a user sees when a translation i
[WARN] popew locale=4 script subtags like zh-Hant matter more than region for Chin
[WARN] popew locale=5 sorting order depends on locale, not on code point order
[OK] popew locale=6 number formatting swaps comma and period between locales
[FIXABLE] popew locale=7 plural rules vary: some languages have six plural forms
[FIXABLE] popew locale=8 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] popew locale=9 fallback chains decide what a user sees when a translation i
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
