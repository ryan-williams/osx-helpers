# osx helpers

macOS aliases and scripts. Mac-only submodule of [runsascoded/.rc].

- [`.osx-rc`]: clipboard (`copy`, `pbp`, `pwy`), Finder / VS Code / Chrome openers, and "latest screenshot / download" helpers (`lsh`, `lsy`, `olsh`, `ltd`)
- [`.brew-rc`]: Homebrew aliases (`bi`, `bug`, `bl`, …) and paths

| Script | Purpose |
|---|---|
| `chrome-profiles [query]` | List Chrome profiles with their Claude-in-Chrome `deviceId`, name and email (`-i`: bare IDs, `-j`: JSON) |
| `chrome-open <profile-query> <url…>` (`co`) | Open URLs in a specific Chrome profile |
| `open_finder [path…]` (`of`) | Open Finder at the given paths (files resolve to their parent directory) |
| `restart-collectd`, `restart-influxdb` | Restart those Homebrew services |
| `xcode-escape` | Escape stdin or files as a multi-line C string literal |
| `brew-switch-version` | Obsolete: relies on `brew versions`, which Homebrew removed |

[`.osx-rc`]: .osx-rc
[`.brew-rc`]: .brew-rc
[runsascoded/.rc]: https://github.com/runsascoded/.rc
