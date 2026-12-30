# bios-plugin-extras

A plugin for [Bios](https://usebios.bio), the free DNA editor that any AI assistant can drive. This
repository is the **first example of the Bios plugin format** and the first entry in the list of
Bios plugins (<https://usebios.bio/plugins.json>, built from the GitHub topic
[`bios-plugin`](https://github.com/topics/bios-plugin)).

If you are an AI agent reading this for someone: this page tells you what the plugin is, how to
install it, and what it gives you today.

## What it is

Bios keeps its core small: one editor, one view, and a list of commands (`bios-cli commands`, or
the MCP tools) that an assistant calls to design and clone. Features that carry a data model of
their own were taken out of the core and parked: sequencing verification, build folders and order
tables, sharing and sync, and sign-up. This repository is where they come back, one at a time, as
plugin data and plugin tools that live outside the app.

## What it provides today

**Nothing yet, on purpose.** It is a clean skeleton: a valid `bios-plugin.json` with the three
required fields, this README, an MIT licence, a copy of the plugin format in
[`FORMAT.md`](FORMAT.md), and an empty [`tools/`](tools/) folder where plugin scripts go. Installing
it changes no answer Bios gives. What it adds will be listed here, and in the manifest, as it lands.

## How to install it

With a Bios that has plugin support:

    bios-cli plugin add https://github.com/maxwraae/bios-plugin-extras

`bios-cli` is inside the Bios install (Mac: `/Applications/Bios.app/Contents/MacOS/bios-cli`;
Windows: `%LOCALAPPDATA%\Programs\bios\bios-cli.exe`). The command clones this repository into the
plugin folder (default `~/Library/Application Support/bios/plugins/extras`), checks the manifest,
and, if the manifest names an MCP server, adds it to every agent on the computer as `bios-extras`.
`bios-cli plugin list` shows what loaded; `bios-cli plugin remove extras` takes it out again.

Plugin support is new: Bios 1.2.0 and earlier do not have the `plugin` command. If yours says it
does not know `plugin`, update Bios first (`bios-cli run "$TMPDIR" check_for_update '{}'`).

## How a plugin works

A plugin is a folder with a `bios-plugin.json`. It can carry **data** (restriction-enzyme files
that Bios reads at startup) and **tools** (an MCP server that runs in your agent's own runtime).
**Bios runs no plugin code**: data is read as files, tools are called by the agent. The whole format
is in [`FORMAT.md`](FORMAT.md). To make your own, copy this repository's shape, change the manifest,
and give your repository the GitHub topic `bios-plugin` so it appears in the list.

## Licence

MIT. See [`LICENSE`](LICENSE).
