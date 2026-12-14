# NWN GFF ⇄ JSON

A browser-based tool for **Neverwinter Nights (NWN1 / NWN:EE)** resources:

- convert **GFF** files (`.are`, `.git`, `.gic`, `.utc`, `.uti`, `.dlg`, `.ifo`, …) to readable **JSON** and back
- **unpack and pack** `.mod` / `.erf` / `.hak` / `.nwm` containers — GFF resources become JSON, everything else is kept as-is

It is a single, self-contained `index.html`. No server, no build step, nothing is uploaded — all processing happens locally in your browser (JSZip is bundled, so it also works offline). It only uses standard File/Blob APIs and is meant to work in mobile browsers as well.

**Live:** https://dunahan.github.io/nwn_gff_json/

## Usage

**Single files** — drop GFF binaries to get `name.ext.json`; drop `.json` files to get the GFF binary back. Download files individually or as a ZIP. The optional *sort into folders by type* checkbox puts e.g. `nw_wizard001.uti.json` into `uti/`.

**Unpack module** — drop a `.mod` / `.erf` / `.hak` / `.nwm`. GFF resources are converted to JSON, other resources (`.ncs`, `.tga`, `.mdl`, `.nss`, …) are kept unchanged. Download as a ZIP, by default sorted into one folder per resource type.

**Pack module** — drop the unpacked files back in, either loose or as the ZIP from the unpack step (type subfolders are flattened). `.json` files are converted back to GFF, everything else is taken over unchanged. Pick the container type (MOD / ERF / HAK / NWM), a file name, and build.

The resource name and type are derived from the file name: `area.are.json` → resref `area`, type `are`.

## JSON format

The schema follows [nwn.py](https://github.com/niv/nwn.py):

```json
{
  "__struct_id": 4294967295,
  "Tag": { "type": "cexostring", "value": "start" },
  "LocName": { "type": "cexolocstring", "value": { "0": "Start", "id": 5800 } },
  "Creature List": { "type": "list", "value": [ { "__struct_id": 4 } ] },
  "__data_type": "ARE "
}
```

Field types: `byte`, `char`, `word`, `short`, `dword`, `int`, `dword64` / `int64` (as strings), `float`, `double`, `cexostring`, `resref`, `cexolocstring`, `void` (base64), `struct`, `list`. Fields keep the order of the binary file.

**Compared with nasher's JSON** (neverwinter.nim): the data is identical, only the conventions differ — nasher sorts fields alphabetically, omits the root `__struct_id`, duplicates `__struct_id` on struct fields and places a CExoLocString's StrRef (`id`) next to `type`/`value` instead of inside `value`. This tool's JSON → GFF direction accepts both StrRef placements. Within one repository, stick to one tool to keep diffs stable.

## Limitations

- GFF **V3.2** (NWN1 / NWN:EE) and ERF **V1.0** only. The Orientation/Vector field types used by other Aurora games are not supported.
- The rebuilt GFF is semantically identical to the original but not necessarily byte-identical (internal field ordering differs). All references are absolute offsets, so this does not matter to the engine.
- Text is read/written as Windows-1252 (the NWN default code page); the JSON itself is UTF-8. Characters outside CP1252 are written as `?`.
- Resource names are limited to 16 characters; unknown file extensions are skipped with an error message.
- ERF header metadata is not round-tripped: localized description strings are dropped and the build date is set to the day of packing.
- Files are loaded fully into memory, so very large HAKs can exceed browser memory limits (especially on mobile).

## Verification

During development the converter was checked against nwn.py: GFF → JSON → GFF round trips of area files (`.are`, `.gic`, `.git`) are semantically identical, ERF containers written here are read correctly by nwn.py and vice versa, and the JSON of a module's `_start_` area matched nasher's output apart from the conventions listed above.

## Hosting on GitHub Pages

1. Put `index.html` (and `.nojekyll`) in the repository root.
2. *Settings → Pages → Build and deployment*: **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. After a minute the tool is live at `https://<your-user>.github.io/<repo>/`.

## Credits

- [nwn.py](https://github.com/niv/nwn.py) by niv — JSON schema and format reference
- [JSZip](https://stuk.github.io/jszip/) v3.10.1 (MIT OR GPL-3.0-or-later), bundled in `index.html`
