# PlainDebug demo

A small example of [PlainDebug](https://github.com/nehalbandal/plaindebug) checking pull requests. When a change to an MCP server's tools would break the apps that use them, the check fails.

## See it catch a breaking change

[This pull request](https://github.com/nehalbandal/plaindebug-demo/pull/1) removes the `echo` tool, and the check fails. It was a test, so it was closed without merging. The report says:

| Category | Path | Change |
| --- | --- | --- |
| Breaking | `tools.echo` | Tool removed: echo |

## What's in here

| File | What it is |
| --- | --- |
| [`mcp/tools.json`](mcp/tools.json) | A saved list of the server's tools. The ones here come from MCP's "Everything" test server |
| [`mcp-contract-gate.yml`](.github/workflows/mcp-contract-gate.yml) | The check. It compares the list in a pull request with the one on `main` |

The check runs only when the tool list changes. It runs inside GitHub Actions, and your tool list is not sent to PlainDebug.

## Try it

1. Fork this repository, and turn on workflows in your fork's **Actions** tab.
2. On a new branch, delete a tool from `mcp/tools.json`, or rename one of its inputs.
3. Open a pull request into your fork's own `main` branch.

## Use it in your project

Follow the [quick start](https://github.com/nehalbandal/plaindebug#quick-start) to save your own tool list and add the check. To try a comparison without installing anything, use the [website](https://plaindebug.com/schema-diff/).
