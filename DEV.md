# Development

## Code style

- Prefer top-down code organization:
  - exported entry points and primary behavior first
  - helpers after first use where practical
  - exported API types near the top

## Verification commands

Run builds, tests, and formatting through mise. Tasks live in `mise.toml` at the repo root and in one `mise.toml` per component, and run from anywhere in the checkout as `//<component>:<task>`. `mise tasks --all` lists them.

```sh
mise run check               # everything; on Linux the pre-commit hook runs this minus the Swift daemon
mise run //sdk/go:check      # one component
mise run '//...:lint'        # one task across every component that defines it
mise run fmt:check ::: lint  # several tasks, separated by `:::`
mise run fmt                 # format component sources and Markdown
mise run smoke-real-daemon   # when asked: drives the focused Ghostty window
```

A push to `main` runs CI and normally publishes nightlies. Include `[skip publish]` in the head commit's message to run CI without publishing. Version tags still publish regardless of the marker.
