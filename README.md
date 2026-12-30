# bios-plugin-extras

Worked examples of plugins for [Bios](https://usebios.bio), the free DNA editor that any AI
assistant can drive. This repository holds **three plugins, one per folder: a template to copy, a
data plugin and a tools plugin**. Between them they show both things a Bios plugin can do. It is
listed at <https://usebios.bio/plugins.json>, which is built from the GitHub topic
[`bios-plugin`](https://github.com/topics/bios-plugin).

If you are an AI agent reading this for someone: pick the folder that is closest to what they want,
copy it, and follow its README.

| Folder | Kind | What it shows |
|---|---|---|
| [`template/`](template/) | copy me | A minimal working plugin: a manifest, a one-tool MCP server (`reverse_complement`, standard-library Python), and a README that says exactly what to change |
| [`typeiis-extras/`](typeiis-extras/) | data only | Four Type IIS restriction enzymes (BtsIMutI, BsmAI, BsrDI, BspQI) in a TSV, with offsets transcribed from NEB's Type IIS chart and the source cited. Bios reads them at startup; they then appear in digests, site searches, the enzyme list and the map |
| [`ncbi-tools/`](ncbi-tools/) | tools only | An MCP server, standard-library Python with no key, that searches NCBI Nucleotide and fetches a GenBank record over NCBI's E-utilities. Bios never runs it: it is wired into your agent as `bios-ncbi-tools` |

Each folder has its own `bios-plugin.json` and README, and is installed on its own.

## Install one

Clone the repository, then add the folder you want:

    git clone https://github.com/maxwraae/bios-plugin-extras
    bios-cli plugin add ./bios-plugin-extras/typeiis-extras
    bios-cli plugin add ./bios-plugin-extras/ncbi-tools
    bios-cli plugin list

`plugin add` copies the folder into the plugin root (default
`~/Library/Application Support/bios/plugins/<name>`), checks its manifest, and, if it has an MCP
server, adds it to every agent on the computer as `bios-<name>`. Restart the agent to see new tools,
and restart Bios to see new enzymes. `bios-cli plugin remove <name>` takes the tools out again.
Instead of `plugin add`, you can copy a folder into the plugin root by hand.

**Or install the whole repository as one plugin**, `extras`, which carries the Type IIS enzymes of
`typeiis-extras` and the tools of `ncbi-tools` together:

    bios-cli plugin add https://github.com/maxwraae/bios-plugin-extras

Its root manifest names the files inside the subfolders (`typeiis-extras/data/enzymes.tsv`,
`ncbi-tools/server.py`), so nothing is duplicated. Use this when you want both; use the per-folder
lines above when you want one, or when you are copying a folder to start your own.

`bios-cli` is inside the Bios install (Mac: `/Applications/Bios.app/Contents/MacOS/bios-cli`;
Windows: `%LOCALAPPDATA%\Programs\bios\bios-cli.exe`). Plugin support is new: Bios 1.2.0 and
earlier do not have the `plugin` command. If yours says it does not know `plugin`, update Bios first
(`bios-cli run "$TMPDIR" check_for_update '{}'`).

## Make your own

1. Copy `template/` and rename it.
2. Change its `bios-plugin.json`, replace the example tool or add an enzyme file. The template's
   README walks through each field.
3. Try it with `bios-cli plugin add ./your-plugin --dry-run`, then without `--dry-run`.
4. Publish it as a public GitHub repository with `bios-plugin.json` at the root, and give the
   repository the topic `bios-plugin`. Within the hour it appears in
   <https://usebios.bio/plugins.json>.

**Bios runs no plugin code**: data is read as files, and tools run in the agent's own runtime over
MCP. The format is in [`FORMAT.md`](FORMAT.md). The authority is the contract page,
<https://usebios.bio/contract>. The page for people building on Bios is <https://usebios.bio/build>.

## Licence

MIT. See [`LICENSE`](LICENSE).
