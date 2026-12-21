# mcp.viai

[![Test](https://github.com/viai-editor/mcp.viai/actions/workflows/test.yml/badge.svg)](https://github.com/viai-editor/mcp.viai/actions/workflows/test.yml)
[![Update doc/tags](https://github.com/viai-editor/mcp.viai/actions/workflows/update-doc-tags.yml/badge.svg)](https://github.com/viai-editor/mcp.viai/actions/workflows/update-doc-tags.yml)
[![ViAI 1.0.0050+](https://img.shields.io/badge/ViAI-1.0.0050%2B-06281A?logo=data:image/svg%2bxml;base64,PHN2ZyByb2xlPSJpbWciIHZpZXdCb3g9IjAgMCAyNCAyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48dGl0bGU+VmlBSTwvdGl0bGU+PHBhdGggZmlsbD0iI0ZGRkZGRiIgZD0iTTUuNzAyIDMuNDg5TDE4Ljk3OSAzLjQ4OUwxOC45NzkgNy41NzRMMjQgNy41NzRMMjQgMjRMNS43MDIgMjRBNS43MDIgNS43MDIgMCAwIDEgMCAxOC4yOThMMCA5LjE5MUE1LjcwMiA1LjcwMiAwIDAgMSA1LjcwMiAzLjQ4OVpNOC45MzYgMjEuMTA2TDEyLjM0IDIxLjEwNkwxOC4yMTMgNy4wNjRMMTQuNTUzIDcuMDY0TDEwLjYzOCAxNy4xOTFMNi43MjMgNy4wNjRMMy4wNjQgNy4wNjRaTTE4Ljk3OSAyMS4xMDZMMjIuMDQzIDIxLjEwNkwyMi4wNDMgMTIuMjU1TDE4Ljk3OSAxMi4yNTVaTTE4Ljk3OSAwTDIyLjA0MyAwTDIyLjA0MyAzLjA2NEwxOC45NzkgMy4wNjRaTTIyLjcyMyAwTDI0IDBMMjQgMy4wNjRMMjIuNzIzIDMuMDY0WiIvPjwvc3ZnPgo=)](#requirements)

A [Model Context Protocol](https://modelcontextprotocol.io) server for ViAI
help and Vim script, run by [ViAI](https://github.com/viai-editor/viai)
itself.

It is written in Vim9 script and runs in a ViAI of its own, which talks MCP
on its stdin and stdout with the "mcp" channel mode.  The answers come from
that ViAI: its help files, the help files of the plugins on the
`'runtimepath'` it is given, and what it reports when it reads a script.

## Tools

- `viai_help_search {pattern}`: the help tags that match a Vim regular
  expression, with the help file each is in, at most 50.
- `viai_help_read {tag}`: the help text of a tag, from the tag to the next
  one, at most 300 lines.
- `viai_vimscript_check {path}` or `viai_vimscript_check {source}`: the
  errors that ViAI reports when it reads the script with `:source ++dryrun`,
  which runs nothing in it.

## Requirements

ViAI 1.0.0050 or later, which has the "mcp" channel mode.

## Setup

ViAI comes with mcp.viai, in `$VIMRUNTIME/pack/dist/opt/mcp.viai`.

### Registering the server

The MCP client, such as Claude Code, starts the server: registering it with
the client is the only step that is needed.  The command is `bin/mcpviai`
(`bin\mcpviai.cmd` on MS-Windows).  It runs `viai` from `$PATH`;
`$MCPVIAI_VIM` names another ViAI.

For Claude Code on Unix, with the mcp.viai that comes with ViAI:

```sh
claude mcp add -s user mcpviai -- \
    {runtime}/pack/dist/opt/mcp.viai/bin/mcpviai
```

`{runtime}` is the value of `$VIMRUNTIME`, which `:echo $VIMRUNTIME` shows
in ViAI.  With `-s user` Claude Code uses the server in every directory,
without it only in the current one.

### Checking it

`claude mcp list` shows whether Claude Code can connect to the server, and
so does `/mcp` in Claude Code.

### Using it

Ask the AI tool about the ViAI help or a Vim script, and it uses the tools of
the server when it needs them.

### Help of your plugins

The server is started with `--clean`, so the plugins of the user are not on
`'runtimepath'`.  `$MCPVIAI_RUNTIMEPATH` gives the `'runtimepath'` to use,
for the help files of the plugins and the scripts imported by name; nothing
on it is run.  `mcpviai#Command()` returns the command that sets it to the
`'runtimepath'` of the ViAI it is called in.  To register it for Claude Code,
run in your ViAI:

```vim
:packadd mcp.viai
:let cmd = mcpviai#Command()->map('shellescape(v:val, 1)')->join()
:exe '!claude mcp add -s user mcpviai --' cmd
```

Run `claude mcp remove -s user mcpviai` first when the server is registered,
and do it again after changing the plugins.

### Reading the help

To have `:help mcpviai` in ViAI, add `packadd! mcp.viai` to your vimrc, or
install mcp.viai with a plugin manager, vim-plug for instance:

```vim
Plug 'viai-editor/mcp.viai'
```

There is no `plugin/` directory in it, so ViAI runs none of it at startup.

See `:help mcpviai` for the details.

## Tests

```sh
test/run
VIMPROG=/path/to/viai test/run
```

## Contributing

Issue reports are welcome; pull requests from others generally are not,
see [CONTRIBUTING](.github/CONTRIBUTING.md).

## License

The Vim license, see `LICENSE`.
