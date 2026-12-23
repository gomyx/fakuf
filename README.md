# fakuf

Small Python command that formats and lints YAML files, catching duplicate keys, tab indentation and accidental booleans.

fakuf - format and lint YAML files, in Python

## Motivation

It is easy to assume this is solved. YAML is used for configuration almost everywhere, and its relaxed syntax hides mistakes. A key written twice is often accepted, with the later value silently replacing the earlier one. Tabs break indentation, words such as no or on can turn into booleans, and trailing spaces and uneven comments clutter diffs. These problems tend to surface only when a service starts or behaves oddly. People check by pasting into an online validator, which may expose private settings, or by scanning long files by eye for the repeated key. A small local check avoids both of those problems.

## Running it

```sh
python3 yamltidy.py lint sample.yml
```

It takes YAML files and either reports problems with line numbers or shows and optionally saves whitespace formatting fixes.

## What it catches

- Reports duplicate keys and tabs used for indentation as errors, giving the line number for each.
- Warns about bare words like yes or off that YAML 1.1 parsers read as booleans.
- The formatter shows a unified diff by default and modifies files only with the write flag.
- Contents of block scalars are left unchanged, and long lines and trailing spaces are reported.

## Getting it

```sh
git clone https://github.com/gomyx/fakuf
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `lint | fmt` | report problems or format |
| `--write` | save formatted files |
| `--max-length N` | line length limit, default 120 |

## Known gaps

- It is not a full validator, and flow mappings are not checked for duplicates.
- Multi-line quoted or plain strings may be reformatted.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Sample output

```
sample.yml:2: warning: trailing whitespace
sample.yml:7: warning: unquoted 'yes' is a boolean to YAML 1.1 parsers
sample.yml:16: error: duplicate key 'port' (first on line 3)
```

## Tests

The sample input is the fixture, with an expected report under tests/; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the output.

## History

- v0.1.0: initial release.

## Scope

fakuf only handles this one job. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
