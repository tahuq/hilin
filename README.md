# hilin

Lint-style gps lint checks for image metadata, implemented in Python with zero dependencies.

Gps lint checks for image metadata (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about gps lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/hilin/releases) and [wiki](https://github.com/tahuq/hilin/wiki)

## Quick start

```sh
python -m hilin sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: metadata can leak location and device details when images are shared. Example two: resizing tools often drop metadata silently.

## Setup

```sh
pip install git+https://github.com/tahuq/hilin
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- EXIF orientation means stored pixels may be rotated relative to display.
- EXIF date-times have no time zone unless the offset tags are present.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads tags incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

Metadata can leak location and device details when images are shared. Resizing tools often drop metadata silently. EXIF orientation means stored pixels may be rotated relative to display. EXIF date-times have no time zone unless the offset tags are present. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. XMP and IPTC can hold conflicting values for the same field.

## Example run

```
[WARN] hilin tag=1 metadata can leak location and device details when images ar
[FIXABLE] hilin tag=2 resizing tools often drop metadata silently
[OK] hilin tag=3 EXIF orientation means stored pixels may be rotated relative
[FIXABLE] hilin tag=4 EXIF date-times have no time zone unless the offset tags are
[WARN] hilin tag=5 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] hilin tag=6 XMP and IPTC can hold conflicting values for the same field
[OK] hilin tag=7 metadata can leak location and device details when images ar
[WARN] hilin tag=8 resizing tools often drop metadata silently
[WARN] hilin tag=9 EXIF orientation means stored pixels may be rotated relative
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
