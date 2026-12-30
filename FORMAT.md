# The Bios plugin format

A copy for reference. The authority is the Bios contract page,
<https://usebios.bio/contract> (markdown: <https://usebios.bio/contract.md>); where the two differ,
the contract page wins.

A plugin is a folder with `bios-plugin.json`:

```json
{
  "name": "extras",
  "version": "1.0.0",
  "description": "What it adds, one line.",
  "homepage": "https://github.com/owner/repo",
  "license": "MIT",
  "data": { "enzymes": ["data/enzymes.tsv"] },
  "mcp": { "command": "python3", "args": ["server.py"], "env": {} }
}
```

- `name`, `version`, `description` are required; `name` matches `[a-z0-9][a-z0-9._-]*`, lowercase,
  and may not be `bios` (that name is Bios's own).
- Every path inside the manifest is **relative to the plugin folder**. No absolute paths, no `..`.
- `data.enzymes`: files, each a list of restriction enzymes, in one of three shapes:
  - a JSON array of `{"name","aliases","site","top_cut","bottom_cut","type2s"}` objects;
  - TSV with a `name,site,top_cut,bottom_cut` header row (extra columns ignored);
  - a REBASE-style text block: `Name <site> cut: top bottom` / `Name <site> blunt`, or the practical
    form `Name <site> ^ <offset> [blunt]`.

  Offsets are plus-strand gap coordinates from the leftmost base of the recognition match. An
  enzyme with no offsets is recognition-only and **never** a blunt cut. A plugin entry replaces a
  built-in entry with the same name (that is how a wrong built-in is corrected); its aliases are
  indexed like any other.
- `mcp`: a command Bios writes into the agents it can already see, under the server name
  `bios-<name>`.
- **Bios runs no plugin code.** Data is read; tools run in the agent's own runtime over MCP.

Where plugins live: `$BIOS_CONFIG_DIR/plugins/<name>/` (default
`~/Library/Application Support/bios/plugins`), one folder per plugin. `BIOS_PLUGINS_DIR` overrides
the root. A plugin folder with no valid manifest is skipped and reported by `list_plugins`.

Commands: `list_plugins`, `plugin_add {source, dry_run?}`, `plugin_remove {name}`; on the command
line `bios-cli plugin add <folder-or-url> [--dry-run]`, `bios-cli plugin list`,
`bios-cli plugin remove <name>`.

To be listed at <https://usebios.bio/plugins.json>, publish the folder as a public GitHub
repository with `bios-plugin.json` at its root and the topic `bios-plugin`.
