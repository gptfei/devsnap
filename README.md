# devsnap

[![PyPI](https://img.shields.io/pypi/v/devsnap)](https://pypi.org/project/devsnap/)
[![CI](https://github.com/gptfei/devsnap/actions/workflows/ci.yml/badge.svg)](https://github.com/gptfei/devsnap/actions/workflows/ci.yml)
[![Python](https://img.shields.io/pypi/pyversions/devsnap)](https://pypi.org/project/devsnap/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**Snapshot and diff your development environment — end "works on my machine" debugging.**

`devsnap` is a zero-dependency Python CLI that captures your OS, Python,
tool versions (git, node, docker, go, rust, ...), installed packages and
selected environment variables into one shareable JSON snapshot. Secrets
are masked automatically, so a snapshot is safe to paste into a bug report.
Diff two snapshots and see exactly what differs between two machines.

## Install

```bash
pip install devsnap
# or from source:
pip install git+https://github.com/gptfei/devsnap
```

Requires Python 3.9+. No third-party dependencies.

## Usage

```bash
# Take a snapshot on machine A
devsnap snap -o machine-a.json

# Take one on machine B, then compare
devsnap snap -o machine-b.json
devsnap diff machine-a.json machine-b.json
```

Example diff output:

```text
[python]
  ~ version: 3.11.4 -> 3.12.3

[tools]
  ~ git: git version 2.40.1 -> git version 2.43.0
  + docker = Docker version 25.0.3
```

`devsnap diff` exits with code 1 when environments differ, so CI can gate
on environment drift. Run `devsnap snap` without `-o` to print a readable
report instead of JSON.

### Gate CI on drift

`devsnap diff` exits 1 when the snapshots differ and 0 when they match,
so a workflow can fail the build on environment drift instead of letting
it become a mystery:

```yaml
- run: devsnap snap -o snapshot.json
- run: devsnap diff golden.json snapshot.json
```

Keep `golden.json` in the repo; CI diffs every run against it.

As a library:

```python
from devsnap import collect_snapshot, diff_snapshots

mine = collect_snapshot()
print(mine.to_json())
```

## Why

"It works on my machine" bugs burn hours because the difference between
two environments is invisible. Existing answers are heavy (full system
inventory tools) or manual (copying `pip freeze` output around). devsnap
is the small middle ground: one command, one file, one diff.

### A typical story: the new laptop

You get a new laptop. The project README says "just clone and run the
tests" — and three tests fail in ways nobody can explain. Instead of an
afternoon of guessing, you run `devsnap snap` on the old machine and on
the new one, then diff: Python 3.11.4 → 3.12.3, git 2.40.1 → 2.43.0,
docker present on one machine and missing on the other. Ten minutes,
three fixes, green tests. The snapshots are plain JSON, so the old one
can live in the repo as the golden reference — and CI diffs against it
on every run (see "Gate CI on drift" above).

### Why not pip freeze — or envdiff?

- **`pip freeze`** answers one question: which Python packages are
  installed. It says nothing about the OS, the Python version itself,
  git/node/docker versions, or environment variables — and it has no
  diff. Use it when packages are all you care about.
- **[envdiff](https://github.com/GBerghoff/envdiff)** is the closest
  alternative: a Go binary with categorized diffs, YAML declarative
  checks, JSON/CLI/Markdown output, and prebuilt releases. If you want
  declarative requirement checks or a compiled binary, use envdiff.
- **devsnap** is the lightest Python-native option: zero dependencies,
  one JSON snapshot file, usable as a library (`collect_snapshot`,
  `diff_snapshots`) as well as a CLI, and the `diff` exit code makes
  it a CI gate with no extra setup.

## Contributing

Contributions are welcome — and designed to be easy:

- **Add a tool** to `collectors/tools.py` (one line, alphabetical).
- **Add a collector** for a stack we miss (Java, .NET, PHP, databases...).
  Copy any collector in `src/devsnap/collectors/`, see `base.py`.
- **Report** a machine where a snapshot comes out wrong.

Read [CONTRIBUTING.md](CONTRIBUTING.md), and look for issues labelled
`good first issue`.

## 中文简介

`devsnap` 是一个零依赖的 Python 命令行工具：一键把操作系统、Python、
常用工具版本、已装包和（自动打码后的）环境变量拍成一份 JSON 快照，
可以安全地贴进 issue 里。两份快照一 diff，“在我机器上能跑”的差异
立刻现形。

## See also

- **[llmparse](https://github.com/gptfei/llmparse)** — parse the JSON
  your LLM meant to send: extraction and repair for raw LLM output.

## License

MIT — see [LICENSE](LICENSE).
