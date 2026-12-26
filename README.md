# weaviate

[中文版本](./README.cn.md)

Weaviate is an open-source vector database that stores both objects and vectors, allowing for the combination of vector search with structured filtering with the fault tolerance and scalability of a cloud-native database​.

[![x-cmd/install — weaviate Code Quality Monitoring Repo Card](https://x-cmd.com/repo-card/weaviate.svg)](https://x-cmd.com/install/weaviate)

## Install

```sh
x install weaviate
```

## Code insight

Total: **1,364,064** lines of code across **6171** files in the top 5 languages.

| Language | Code | Comments | Blanks | Files |
|----------|-----:|---------:|-------:|------:|
| Go | 1,300,850 | 213,603 | 203,882 | 6008 |
| Json | 31,441 | 0 | 0 | 31 |
| Python | 14,054 | 1,006 | 2,129 | 54 |
| AssemblyGAS | 7,113 | 383 | 491 | 37 |
| Sh | 4,277 | 603 | 670 | 41 |

## OpenSSF Scorecard

Overall score: **6.7 / 10**

Lowest-scoring checks:

- **Token-Permissions** (0/10) — detected GitHub workflow tokens with excessive permissions
- **CII-Best-Practices** (0/10) — no effort to earn an OpenSSF best practices badge detected
- **Security-Policy** (0/10) — security policy file not detected

## Source

- **Upstream**: <https://github.com/weaviate/weaviate>
- **Homepage**: <https://weaviate.io/developers/weaviate/>
- **License**: NOASSERTION

## Release

- **Latest**: `v1.41.3` (2026-12-10)
- **Last commit**: 2026-12-22
- **Assets in release**: 9

## Popularity

- **Stars**: 17,018 · **Forks**: 1,459 · **Open issues**: 2,990 · **Contributors**: 169

## Totals (cumulative)

- **Releases**: 630 · **Merged PRs**: 8832 · **Open PRs**: 392 · **Closed issues**: 2442 · **Open issues**: 548 · **Commits**: 34157

## Recent activity

| Window | Since | Releases | Merged PRs | Open PRs | Closed issues | Open issues | Commits |
|---|---|---:|---:|---:|---:|---:|---:|
| 30d | 2026-11-26 | 9 | 212 | 76 | 4 | 35 | 946 |
| last60d | 2026-10-27 | 24 | 483 | 165 | 8 | 56 | 3056 |
| 90d | 2026-09-27 | 41 | 701 | 192 | 13 | 79 | 3993 |
| last180d | 2026-06-29 | 79 | 1612 | 315 | 37 | 174 | 8599 |
| 360d | 2025-12-31 | 100 | 2874 | 373 | 82 | 246 | 12794 |
| last720d | 2025-01-05 | 100 | 5300 | 391 | 183 | 339 | 18235 |

## Release assets

| Asset | Size | Target |
|-------|-----:|--------|
| [weaviate-v1.41.3-darwin-all.zip](https://github.com/weaviate/weaviate/releases/download/v1.41.3/weaviate-v1.41.3-darwin-all.zip) | 163.4 MiB | `native/darwin/x64` |
| [weaviate-v1.41.3-darwin-all.zip.md5](https://github.com/weaviate/weaviate/releases/download/v1.41.3/weaviate-v1.41.3-darwin-all.zip.md5) | 33 B | `native/darwin/x64` |
| [weaviate-v1.41.3-darwin-all.zip.sha256](https://github.com/weaviate/weaviate/releases/download/v1.41.3/weaviate-v1.41.3-darwin-all.zip.sha256) | 65 B | `native/darwin/x64` |
| [weaviate-v1.41.3-linux-amd64.tar.gz](https://github.com/weaviate/weaviate/releases/download/v1.41.3/weaviate-v1.41.3-linux-amd64.tar.gz) | 80.4 MiB | `native/linux/x64` |
| [weaviate-v1.41.3-linux-amd64.tar.gz.md5](https://github.com/weaviate/weaviate/releases/download/v1.41.3/weaviate-v1.41.3-linux-amd64.tar.gz.md5) | 33 B | `native/linux/x64` |
| [weaviate-v1.41.3-linux-amd64.tar.gz.sha256](https://github.com/weaviate/weaviate/releases/download/v1.41.3/weaviate-v1.41.3-linux-amd64.tar.gz.sha256) | 65 B | `native/linux/x64` |
| [weaviate-v1.41.3-linux-arm64.tar.gz](https://github.com/weaviate/weaviate/releases/download/v1.41.3/weaviate-v1.41.3-linux-arm64.tar.gz) | 76.6 MiB | `native/linux/arm64` |
| [weaviate-v1.41.3-linux-arm64.tar.gz.md5](https://github.com/weaviate/weaviate/releases/download/v1.41.3/weaviate-v1.41.3-linux-arm64.tar.gz.md5) | 33 B | `native/linux/arm64` |
| [weaviate-v1.41.3-linux-arm64.tar.gz.sha256](https://github.com/weaviate/weaviate/releases/download/v1.41.3/weaviate-v1.41.3-linux-arm64.tar.gz.sha256) | 65 B | `native/linux/arm64` |

## Distribution status

Reported by **12** distros on [repology.org](https://repology.org/project/weaviate). **5** are ✅ on the latest upstream release, **7** are ⚠️ on an older version.

| Distro | Version | Status |
|--------|---------|--------|
| Homebrew | `1.41.3` | ✅ latest |
| Nix unstable | `1.41.0` | ⚠️ outdated |

## Improve this data

Install metadata for weaviate lives in the [x-cmd/install](https://github.com/x-cmd/install) index — a curated YAML package list that x-cmd consumes at install time. If `weaviate` is missing, out of date, or installs incorrectly, please open an issue or PR there:

- **Open an issue**: <https://github.com/x-cmd/install/issues/new>
- **Edit the package entry**: <https://github.com/x-cmd/install/edit/main/weaviate.yml> (or whichever path the index uses)

The data on this page (card / loc / scorecard / release) is auto-collected by [x-cmd-install-action](https://github.com/x-cmd-install/x-cmd-install-action) and is regenerated daily. Improvements to *install behaviour* (which version gets installed, platform-specific quirks, dependencies) belong upstream in the index.

_Snapshot: `data/card/261226.yml` · 2026-12-26T06:32:48Z._
