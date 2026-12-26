# Changelog

## Unreleased

- Add `--help`. Unknown options and extra arguments now exit with status 2 instead of
  being ignored.
- Accept longer replies by default. A reply over 2048 bytes used to fail at any context
  size; the default is now one eighth of the context window, and the error names the
  setting. Compaction gets one sixteenth and tells the model its length limit.
- Say why no context limit was found, including when the server is not running.
- Keep the session open when a server sends a malformed HTTP response.
- Read piped input as UTF-8 on every platform. Undecodable bytes are replaced
  instead of ending the session or failing the request.
- Search skips files over 8 MiB and reports how many instead of stopping at the first.
- Create the input history file readable only by its owner on Linux and macOS. An
  existing file keeps its permissions.

## 0.2.0

- Add manual in-memory compaction and pause before context loss.
- Enforce Plan read/search-only dispatch and loopback-only model transport.
- Validate complete streams, settle interrupted tool groups, preserve atomic edits,
  and bound file/search/shell output.
- Support Windows, Linux and macOS in the single-file core, with optional input
  history and the existing macOS launcher.

## 0.1.0

First release under The Wizard's Ecosystem. The agent itself is unchanged from the
work that preceded this release; what changed is the name, the packaging, and the
documentation.

### Renamed

This project was previously `orinth-sidekick`, published from a personal account. The
old name was a misspelling of Ornith, the third-party model it launches, which is one
of the reasons it went. It is now **The Wizard's Familiar**, repository
`wizards-ecosystem/wizards-familiar`. GitHub redirects the old URL.

Nothing is kept for backward compatibility. If you used the previous version:

| Was | Is |
| --- | --- |
| `sidekick.py` | `familiar.py` |
| `sidekick <dir>` | `familiar <dir>` |
| `SIDEKICK.md` in your repo | `FAMILIAR.md` |
| `~/.sidekick_history` | `~/.familiar_history` |
| `SIDEKICK_URL`, `SIDEKICK_MODEL`, `SIDEKICK_MODEL_PATH`, `SIDEKICK_CTX_TOKENS`, `SIDEKICK_BASH_TIMEOUT`, `SIDEKICK_HISTFILE` | the same names with a `FAMILIAR_` prefix |

Rename your `SIDEKICK.md` and re-export any environment variables you had set. The old
history file is not read; move it if you want it back.

### Added

- `pip install` support. The quickstart previously said to run `sidekick`, but nothing
  in the repository put that command on `PATH`. Installing now provides `familiar` and
  `familiar-serve`, and the agent still has no runtime dependencies.
- `familiar --version`.
- Continuous integration on macOS, running both existing test suites, building the
  wheel, and failing if a runtime dependency is ever added.
- `SECURITY.md`, stating the trust model. The agent runs model-chosen shell commands
  unsandboxed, which until now was disclosed only in a source comment.
- This changelog.

### Fixed

- `LICENSE` had an empty copyright line. It now reads `Copyright (c) 2026 Isaac Limb`.
