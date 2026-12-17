# gokot

I wrote gokot after the third time entrypoint fix in Dockerfiles broke a release; it is one Python file.

gokot - entrypoint fix for Dockerfiles, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about entrypoint fix
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/gokot/releases) and [wiki](https://github.com/gomyx/gokot/wiki)

## Motivation

It is easy to assume this is solved. It is not: ADD auto-extracts local tar archives while COPY does not, while build arguments declared before FROM are only visible to FROM lines.

## Running it

```sh
python -m gokot sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- A .dockerignore file controls what reaches the build context.
- The latest tag is mutable and breaks reproducible builds.

## Getting it

```sh
pip install git+https://github.com/gomyx/gokot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |
| `-` | read from stdin |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Sample output

```
gokot [repair] instruction #1: ADD auto-extracts local tar archives while COPY does not
gokot [pass] instruction #2: build arguments declared before FROM are only visible to FRO
gokot [note] instruction #3: each RUN line creates a layer, so cleanup in a later line do
gokot [pass] instruction #4: a .dockerignore file controls what reaches the build context
gokot [pass] instruction #5: the latest tag is mutable and breaks reproducible builds
gokot [repair] instruction #6: shell-form CMD runs under /bin/sh -c and does not receive si
gokot [pass] instruction #7: ADD auto-extracts local tar archives while COPY does not
gokot [repair] instruction #8: build arguments declared before FROM are only visible to FRO
gokot [pass] instruction #9: each RUN line creates a layer, so cleanup in a later line do
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
