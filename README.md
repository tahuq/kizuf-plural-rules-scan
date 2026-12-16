# kizuf-plural-rules-scan

kizuf-plural-rules-scan exists because plural rules scan on locale identifiers kept going wrong in our scripts.

Plural rules scan checks for locale identifiers (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about plural rules scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/kizuf-plural-rules-scan/releases) and [wiki](https://github.com/tahuq/kizuf-plural-rules-scan/wiki)

## Quick start

```sh
python -m kizuf-plural-rules-scan sample.locale
```

From code:

```python
from main import run

code = run(["--json", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Script subtags like zh-Hant matter more than region for Chinese. That alone justifies a check. Add the fact that plural rules vary: some languages have six plural forms.

## Setup

```sh
pip install git+https://github.com/tahuq/kizuf-plural-rules-scan
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- BCP 47 tags use hyphens while POSIX locales use underscores.
- Sorting order depends on locale, not on code point order.
- Fallback chains decide what a user sees when a translation is missing.
- Number formatting swaps comma and period between locales.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N locales |

## Not supported

No automatic repair of broken locales; they are listed instead.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads locales incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Script subtags like zh-Hant matter more than region for Chinese. Plural rules vary: some languages have six plural forms. BCP 47 tags use hyphens while POSIX locales use underscores. Sorting order depends on locale, not on code point order. Fallback chains decide what a user sees when a translation is missing. Number formatting swaps comma and period between locales.

## Example run

```
[FIXABLE] kizuf-plural-rules-scan locale=1 script subtags like zh-Hant matter more than region for Chin
[FIXABLE] kizuf-plural-rules-scan locale=2 plural rules vary: some languages have six plural forms
[WARN] kizuf-plural-rules-scan locale=3 BCP 47 tags use hyphens while POSIX locales use underscores
[WARN] kizuf-plural-rules-scan locale=4 sorting order depends on locale, not on code point order
[OK] kizuf-plural-rules-scan locale=5 fallback chains decide what a user sees when a translation i
[OK] kizuf-plural-rules-scan locale=6 number formatting swaps comma and period between locales
[OK] kizuf-plural-rules-scan locale=7 script subtags like zh-Hant matter more than region for Chin
[OK] kizuf-plural-rules-scan locale=8 plural rules vary: some languages have six plural forms
[WARN] kizuf-plural-rules-scan locale=9 BCP 47 tags use hyphens while POSIX locales use underscores
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
