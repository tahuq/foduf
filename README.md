# foduf

Use foduf when you want gps map on image metadata to fail loudly in CI instead of quietly in production.

Gps map checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/foduf/releases) and [wiki](https://github.com/tahuq/foduf/wiki)

## The problem

What goes wrong in practice: GPS coordinates in EXIF are rationals in degrees, minutes and seconds; and separately, EXIF date-times have no time zone unless the offset tags are present.

## Setup

```sh
pip install git+https://github.com/tahuq/foduf
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m foduf sample.exif
```

From code:

```python
from main import run

code = run(["--json", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N tags |

## Checks

- XMP and IPTC can hold conflicting values for the same field.
- EXIF orientation means stored pixels may be rotated relative to display.
- Resizing tools often drop metadata silently.
- Metadata can leak location and device details when images are shared.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads tags incrementally, so memory use stays low.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF date-times have no time zone unless the offset tags are present. XMP and IPTC can hold conflicting values for the same field. EXIF orientation means stored pixels may be rotated relative to display. Resizing tools often drop metadata silently. Metadata can leak location and device details when images are shared.

## Example run

```
[WARN] foduf tag=1 GPS coordinates in EXIF are rationals in degrees, minutes an
[WARN] foduf tag=2 EXIF date-times have no time zone unless the offset tags are
[FIXABLE] foduf tag=3 XMP and IPTC can hold conflicting values for the same field
[WARN] foduf tag=4 EXIF orientation means stored pixels may be rotated relative
[FIXABLE] foduf tag=5 resizing tools often drop metadata silently
[FIXABLE] foduf tag=6 metadata can leak location and device details when images ar
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
