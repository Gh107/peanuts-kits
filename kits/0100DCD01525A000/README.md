# Persona 3 Portable (`0100DCD01525A000`)
<!-- games table row: sdk=14.3.0 | engine=Atlus in-house (CRI middleware) -->

Version 1.0.2 (`v131072`), SDK 14.3.0, NVN with CRI middleware (CRIWARE). Modules `main`, `subsdk0` (NintendoSDK_movie) and `sdk`; the
`sdk` and `subsdk0` builds are the same as [Persona 4 Golden](../010062B01525C000/README.md)'s 1.0.2.

## Status

Provisional: it runs on one phone with one driver, near the start of the game. On Turnip it goes from boot through the opening movie and
name entry into play at 60 fps, and a quick save writes and loads back.

## Tested on

- vivo iPA2693 (SM8850, Adreno 840, 16 GB), Android 17, Turnip `Turnip_Gen8_patched_V41` (Mesa 27.0.0-devel git-da3f9ea9b1), a wireless
  controller, Peanuts Native `dev` 1cce6793 with this profile built in (not the `.pnk` imported). One session of 24 minutes, menus and
  movies included: 60.1 fps median, 1% low 51.3 fps, frame time p50 16.64 ms / p95 17.26 ms / worst 98.99 ms, 6 of 87,887 frames
  dropped, memory peak 1,294 MiB (GPU 585 MiB). No `[RED]` line and no crash. One short audio underrun (1.0 ms) at the start.
- Quick save: `data0099.bin` and its `.binslot` are written and committed; choosing the quick save on the title screen loads it, and the
  game then deletes both files, as its own message says. An empty save folder after that is not a lost save.

On a Windows PC: the full pack (`scripts/pack_android.py`, Peanuts Native `dev` 1cce6793) finished: the three modules were rewritten, and all 30 shaders translated, every module valid for `spirv-val --target-env vulkan1.3`.

## Builds

1.0.2 (`v131072`), `main` build `4725d4306cfadaf3a3d3fe7c3671dafc`. No other version is registered or was looked at.

## Files

- RomFS: 11 files, 7.09 GB, all CRI CPK archives: `data/umd0.cpk` (the `romfs_marker`), `data/umd1.cpk`, one `umd0.cpk` for each of eight
  language folders (`data_CH` to `data_KR`), and the small `sysdat.cpk` that holds the shaders.

## Shaders

- 30 shaders: 12 vertex, 17 pixel and 1 geometry, all BNSH entries under `sysdat.cpk/shaders` (`P4G/`, `system/`,
  `system/posteffect/hdr/`). None is a compute shader and no variation holds a pair, so `shader_pairs.tsv`, `pso_pairs.tsv` and
  `shader_facts.tsv` have only their headers.
- The full split took 275 s and the targeted split (`DM_SPLIT_TARGETED=1`, `sysdat.cpk` only) 3 s; their `shader_map.tsv`, `shader_facts.tsv`, `shader_pairs.tsv` and `pso_pairs.tsv` match byte for byte.
- `pso_manifest.tsv` is empty. The device run's `vk_pipelines.keys` is kept outside the kit.

## Open

- Qualcomm's own driver, other phones, and anything after the start of the game.
- An ordinary save (slots 1 to 16) and loading it, and suspend and resume.
- The `.pnk` itself, imported and built on a phone.
- `mem_reserve` and `mem_alias` are the survey's guess, and `mem_stack` and `app_pool` are the defaults; the
  session ran with them, but no limit was measured. `sys_resource` and `address_space` are what the NPDM declares.
- `pad_layout full` and the touch layout are not tested.
- No smoke route (`smoke.tsv`): it needs a device run.
