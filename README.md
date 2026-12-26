<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/familiar-logo-dark.png">
    <img src="docs/assets/familiar-logo.png" alt="The Wizard's Familiar" width="420">
  </picture>
</h1>

The Wizard's Familiar lets a model server on your own machine make small, reviewable
code changes, from a single Python file with no dependencies.

It runs on Python 3.11+ on Windows, Linux and macOS. It is feature complete and
maintained for fixes only; [AGENTS.md](AGENTS.md#maintenance-only) says what qualifies.

## What it does not do

- Provide a model. It downloads nothing, and you start the server yourself.
- Contact a remote model. Only loopback addresses are accepted.
- Sandbox commands or ask before running them. Read [SECURITY.md](SECURITY.md) first.
- Confine itself to the workspace. That is the starting directory, not a boundary: the
  file tools, including reads in Plan mode, accept any path you can access.
- Commit or push by design. The guard on Git commands catches accidents only.
- Resume old conversations, run several agents, or load plugins or MCP servers.
- Run scripted jobs. It is an interactive terminal session.

For more than this, use [OpenCode](https://opencode.ai/docs/) for a full terminal agent
with local providers, or `llama-server --tools`, the experimental
[built-in tools](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md)
in llama.cpp's browser interface.

## Install

Download the wheel from the [latest release](https://github.com/wizards-ecosystem/wizards-familiar/releases/latest)
and install it in a virtual environment:

```sh
python -m pip install <wheel-path>
```

From a source checkout, use `python -m pip install .`, or skip installation and run
`python familiar.py`. Familiar is not on PyPI.

To uninstall, run `python -m pip uninstall wizards-familiar` and delete
`~/.familiar_history`, the only file Familiar keeps for itself.

## Run

Start an OpenAI-compatible server that supports streaming tool calls, then:

```sh
familiar /path/to/workspace
```

With [llama.cpp](https://github.com/ggml-org/llama.cpp), `llama-server -m <model.gguf> --port 8321`
matches the defaults and reports its context window. For a server that does not report
one, set `FAMILIAR_URL`, `FAMILIAR_MODEL` and `FAMILIAR_CTX_TOKENS`.

Start from a clean Git tree and review with `git status` and `git diff`. Put project
instructions in the workspace's `FAMILIAR.md` (up to 8192 bytes).

On macOS on Apple Silicon, `familiar-serve` (`serve.sh`) optionally launches a separately
provisioned Ornith-1.0-35B Q4_K_M model with a context sized to GPU memory.

## Use

Normal mode edits files and runs commands with your permissions. Plan mode only reads,
lists and searches. The shell is `/bin/sh`, or `COMSPEC` on Windows.

| Command | Effect |
| --- | --- |
| `/plan` | Switch between Normal and Plan |
| `/compact` | Summarize older observations; your messages and recent tool results stay |
| `/new` | Clear the conversation and keep the mode |
| `/tokens` | Show the context estimate and reserves |
| `/draft` | Show a prompt that was too large to send |
| `/help`, `/quit` | List input controls; exit |

Windows and piped input take one line per prompt. Conversations are never saved. Input
history is, by default; `FAMILIAR_HISTORY=0` turns it off.

## When something fails

| Symptom | What to do |
| --- | --- |
| `No context limit from ...` | Start the server, or set `FAMILIAR_CTX_TOKENS` if it is running |
| `Request stopped: ...` | The interrupted reply ran no tools; earlier edits and your message are kept. Fix the server, then type `continue`, or start over with `/new` |
| `reply exceeds the accepted ... bytes` | Ask for a smaller change or raise `FAMILIAR_MAX_TOKENS` |
| `Context paused: ...` | Use `/compact` or `/new` |

Exit status is 0 when the session ends, 1 when startup or the selftest fails, 2 for bad
arguments and 130 when startup is interrupted. Failed requests keep the session open.

## Settings

Set environment variables before starting (`export NAME=value` on POSIX,
`$env:NAME='value'` in PowerShell).

| Variable | Default / meaning |
| --- | --- |
| `FAMILIAR_URL`, `FAMILIAR_MODEL` | `http://127.0.0.1:8321/v1`, `local` |
| `FAMILIAR_CTX_TOKENS` | Working ceiling, clamped to what the server reports; required if it reports nothing. Minimum 8192 |
| `FAMILIAR_MAX_TOKENS` | `window/8`; allowed 256 to `window/4`. Also the largest accepted reply in UTF-8 bytes |
| `FAMILIAR_TOKEN_FIELD` | `max_tokens`; or `max_completion_tokens` |
| `FAMILIAR_STREAM_USAGE` | `1`; use `0` if the server rejects usage requests |
| `FAMILIAR_BASH_TIMEOUT`, `FAMILIAR_SHELL` | 300 seconds; optional compatible shell executable |
| `FAMILIAR_HISTORY`, `FAMILIAR_HISTFILE` | `1`; `~/.familiar_history` |
| `FAMILIAR_MODEL_PATH` | GGUF path for the macOS launcher |

The context estimate counts one token per UTF-8 byte and corrects upward from reported
usage. That usually overestimates, so Familiar pauses well before the server is full.
Each request also reserves the reply, `max(256, window/32)` for safety and `window/16`
for compaction, plus room for the next reply and its tool output.

## Checks

```sh
python familiar.py --selftest
./test_serve.sh
```

The selftest is offline: it drives the real agent loop against stub servers. CI runs it
on Windows, Linux and macOS with Python 3.11 and 3.14, and runs the launcher check on
macOS. No check measures how well a particular model codes.

[Changelog](CHANGELOG.md). [MIT](LICENSE).
